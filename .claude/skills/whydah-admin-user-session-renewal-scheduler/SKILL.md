---
name: whydah-admin-user-session-renewal-scheduler
description: Explains the per-instance background ScheduledExecutorService that WhydahAdminUserSession starts in its constructor to renew the user token every 60s, why that thread is never shut down, and a real infinite-loop bug in its retry/backoff logic that can silently freeze renewals forever. Use this when constructing WhydahAdminUserSession (especially more than once, or per-request), when debugging why a long-lived client's user token stopped refreshing with no further log output, or when touching renewWhydahUserSession's retry logic.
---

# WhydahAdminUserSession's background renewal thread

`src/main/java/net/whydah/sso/session/WhydahAdminUserSession.java` starts a
background thread in its **constructor** (lines 27-44) that keeps running for
the life of the JVM, independent of whether the `WhydahAdminUserSession`
object itself is still referenced anywhere.

## 1. The scheduler is created, used, and immediately discarded — there is no shutdown path

```java
// lines 36-43
ScheduledExecutorService scheduler = Executors.newScheduledThreadPool(1);
ScheduledFuture<?> sf = scheduler.scheduleAtFixedRate(
        new Runnable() {
            public void run() {
                renewWhydahUserSession();
            }
        },
        1, SESSION_CHECK_INTERVAL, TimeUnit.SECONDS);
```

- `scheduler` and `sf` are **local variables** — neither is stored as a field.
  There is no `close()`, `shutdown()`, `stop()`, or `cancel()` method anywhere
  in this class (check the whole file — it isn't there). Once constructed,
  you have no handle to ever stop this thread from outside the object, and
  the object itself never stops it either.
- `Executors.newScheduledThreadPool(1)` uses the default thread factory,
  which creates **non-daemon** threads. Each `WhydahAdminUserSession` you
  construct adds one live, non-daemon thread that will keep the JVM alive on
  its own (e.g. blocks a clean `System.exit`-free shutdown) and is never
  reclaimed by GC even if the `WhydahAdminUserSession` instance becomes
  unreachable.
- Consequence: constructing `WhydahAdminUserSession` per-request, per-login,
  or in a retry/reconnect path (instead of once per application lifetime)
  leaks one scheduled-executor thread per construction, unboundedly. There is
  no pooling or reuse across instances — `SESSION_CHECK_INTERVAL = 60` (line
  21) is a `static final int`, but the executor itself is per-instance.

**Guidance:** treat `WhydahAdminUserSession` as a singleton-per-user-session
object you construct once and hold for the application's lifetime, never as
something you re-create on every request or every failed call. If your
framework can recreate the owning object (e.g. on every HTTP request, after a
DI container refresh, after a test `@Before`), you will accumulate threads
without any way to clean them up short of killing the JVM.

## 2. `renewWhydahUserSession()`'s retry loop can run forever, not "up to 7 attempts"

The method (lines 97-125) looks like it caps retries at 7 attempts with a
forced application-session reset after attempt 3:

```java
// lines 100-114
if (!hasActiveSession()) {
    log.error("Error, unable to initialize new user session, userTokenXML:" + userTokenXML);
    for (int n = 0; n < 7 || hasActiveSession(); n++) {
        userTokenXML = WhydahAdminUtil.logOnUser(was, userCredential);
        log.warn("Retrying renewing user session");
        try {
            Thread.sleep(1000 * n);
        } catch (InterruptedException ie) {
        }
        // If we keep failing, let us force renew of application session too
        if (n > 3) {
            was.resetApplicationSession();
            n = 0;
        }
    }
}
```

Trace it: `n` goes 0→1→2→3→4; at `n==4` the `n > 3` branch fires,
`resetApplicationSession()` is called, and **`n` is reset to `0` inside the
body** — but the `for` loop's own `n++` still runs right after, so the next
value entering the body is `1`, not `0`. So after the first pass `n` cycles
`1,2,3,4,1,2,3,4,...` forever — it can never reach `7`. The loop's exit
condition is `n < 7 || hasActiveSession()`, which only becomes `false` when
**both** `n >= 7` **and** `hasActiveSession()` is `false` at the same check —
and `n` never reaches 7. As written, this is an **unconditional infinite
loop** once the first `logOnUser` after the initial failure also fails to
produce an active session; it is not bounded at "7 attempts" the way the
comment and variable choice suggest.

Each pass sleeps `1000 * n` ms (0s,1s,2s,3s,4s, repeating), and every fifth
pass calls `was.resetApplicationSession()` — so a sustained outage doesn't
just retry, it keeps forcing a full application-session reset on `was` every
~10 seconds, indefinitely, from a background thread nothing is watching.

## 3. Why this fails silently instead of loudly

This loop runs inside the `Runnable` passed to `scheduleAtFixedRate` (point
1 above). Two separate Java/JDK behaviors compound the damage:

- **`scheduleAtFixedRate` cancels all future executions of a periodic task
  the first time it throws an uncaught exception**, and does so without
  logging anything itself. The only way to observe that is to inspect the
  `ScheduledFuture` returned by `scheduleAtFixedRate` (e.g. call `.get()` or
  check `.isDone()`/`isCancelled()`) — but `sf` here (line 37) is a local
  variable that is never read again anywhere in the class. If
  `WhydahAdminUtil.logOnUser`, `hasActiveSession()`, or
  `was.resetApplicationSession()` ever throws an unchecked exception while
  inside this loop, the renewal task silently stops firing forever, with no
  log line marking that it stopped.
- If nothing throws, point 2's infinite loop just occupies the single thread
  in the pool (`newScheduledThreadPool(1)`) forever, so the *next* scheduled
  60s tick never runs either — same end state (renewals permanently stopped),
  reached a different way.

**Debugging tip:** if a long-running process using `WhydahAdminUserSession`
shows user-token renewals happening for a while and then simply stop (no
further `"Renew user session"` / `"Retrying renewing user session"` log
lines at all, not even error-level ones), suspect this loop — either it's
spinning forever on one pool thread, or it threw once and
`scheduleAtFixedRate` quietly dropped all future runs. Don't expect to find a
"final failure" log message; by design, nothing logs when the schedule
itself dies.

## 4. `resetApplicationSession()` is not scoped to this user session

`was` is the `WhydahApplicationSession` passed into the constructor
(line 27). If your code follows the common pattern elsewhere in this SDK
(e.g. `BaseAdminWhydahServiceClient`, which caches `was` in a `static`
field shared across all instances via `WhydahApplicationSession.getInstance(...)`),
the same `was` object is likely shared process-wide. A `WhydahAdminUserSession`
stuck in the retry loop above will call `was.resetApplicationSession()`
repeatedly from its own background thread — resetting application-level
session state that every other client sharing that `was` instance also
depends on, not just this one user session. This is a separate concern from
the application-session singleton/bootstrap pattern itself (covered
elsewhere) — the point here is specifically that *this* class's background
retry loop can trigger that reset repeatedly and unattended.

## 5. Minor: interrupt status is swallowed

```java
try {
    Thread.sleep(1000 * n);
} catch (InterruptedException ie) {
}
```

(lines 105-108) — the empty catch block discards `InterruptedException`
without calling `Thread.currentThread().interrupt()`. If something ever did
try to interrupt this thread (e.g. `ExecutorService.shutdownNow()` — which
nothing in this class calls, per point 1, but a future fix might add one),
the interrupt signal is lost here and the loop would keep running instead of
noticing the interrupt and exiting.
