---
name: whydah-admin-sdk-systest-harness
description: Explains AdminSystemTestBaseConfig (src/test/java/net/whydah/sso/util/AdminSystemTestBaseConfig.java) — its hardcoded TEMPORARY_APPLICATION_ID/SECRET and systest/systest42 user credentials, its default of calling setRemoteTest() against whydahdev.cantara.no in the constructor, the untouched setLocalTest() alternative, and its constructor-time SSLTool.disableCertificateValidation() call. Use this when writing or debugging a test under src/test/java that instantiates AdminSystemTestBaseConfig, when a systest fails to connect or fails TLS verification, or before reusing its credentials/URIs outside this repo's dev-environment test suite.
---

# AdminSystemTestBaseConfig systest harness

`src/test/java/net/whydah/sso/util/AdminSystemTestBaseConfig.java` is the shared fixture
nearly every integration-style test in this repo uses. It's plain Java, not a JUnit
`TestCase`/`@Rule` — tests hold it as a static field and build it in `@BeforeClass`, e.g.
`CommandAddUserTest`:

```java
static AdminSystemTestBaseConfig config;

@BeforeClass
public static void setup() {
    config = new AdminSystemTestBaseConfig();
}
```

20+ test classes under `src/test/java/net/whydah/sso/{usecases,commands/adminapi/...}`
follow this exact pattern (`AddUserRoleTest`, `CommandGetUserTest`,
`CommandSearchForApplicationsTest`, `WhydahAdminUserSessionTest`, …).

## It targets the real dev environment by default

The constructor calls `setRemoteTest()` unconditionally (line 82), which points every
service URI at `whydahdev.cantara.no` over HTTPS:

```java
public void setRemoteTest() {
    tokenServiceUri = URI.create("https://whydahdev.cantara.no/tokenservice/");
    userAdminServiceUri = URI.create("https://whydahdev.cantara.no/useradminservice/");
    crmServiceUri = URI.create("https://whydahdev.cantara.no/crmservice/");
    statisticsServiceUri = URI.create("https://whydahdev.cantara.no/reporter/");
}
```

`setLocalTest()` exists as the alternative (localhost:9998 tokenservice, :9992
useradminservice, :12121 crmservice, :4901 reporter) but it is **never actually called** —
the only two call sites are commented out:

```java
// CommandGetApplicationTest.java:28, CommandAddApplicationTest.java:30
config = new AdminSystemTestBaseConfig();
//config.setLocalTest();
```

So running these tests as-is always hits the shared `whydahdev.cantara.no` instance, not a
local stack. If you need a local run, call `config.setLocalTest()` yourself right after
construction (it's a public instance method you can invoke from any test's `@BeforeClass`)
and make sure a local tokenservice/useradminservice/crmservice/reporter stack is actually up
on those ports — nothing in the harness checks that for you.

## TLS verification is disabled, not configured

The constructor (and every `logOnSystemTest*` helper method) calls
`SSLTool.disableCertificateValidation()` before making any call. `SSLTool` isn't defined in
this repo — it comes from the `Whydah-Java-SDK` dependency (same `net.whydah.sso.util`
package, so no import line is needed). This is a global, JVM-wide
"accept any certificate" switch, not a per-client trust-store override — it has no scope
or restore step, so it affects anything else running in the same test JVM/fork too. If
you're debugging a TLS-related systest failure, this is why `whydahdev.cantara.no`'s cert
chain never gets checked; it also means a real cert problem on that host would be silently
masked here.

## The credentials baked into the harness

```java
public static String TEMPORARY_APPLICATION_ID = "9999";
public static String TEMPORARY_APPLICATION_NAME = "Whydah-Jenkins";
public String TEMPORARY_APPLICATION_SECRET = "9ju592A4t8dzz8mz788QQJ7Px";
public String userName = "systest";
public String password = "systest42";
// second, less-used identity:
public String userName2 = "acsmanager";
public String password2 = "acs987";
```

These are real, working application and user credentials against the `whydahdev.cantara.no`
tenant — committed in plaintext in test source, used by every test that calls
`logOnSystemTestApplication()`, `logOnSystemTestApplicationAndSystemTestUser()`, etc. They
log on to `TEMPORARY_APPLICATION_ID`/`TEMPORARY_APPLICATION_NAME`/`TEMPORARY_APPLICATION_SECRET`
via `CommandLogonApplication`, then (for the `*AndSystemTestUser` variants) log on
`userName`/`password` via `CommandLogonUserByUserCredential`.

**Flag before reusing these against anything but the dev environment.** They are
dev-tenant-scoped test fixtures (note `SYSTEMTEST_USER_EMAIL = "totto@totto.org"` nearby as
another sign of "disposable personal dev data", not a real credential boundary) — do not
point `setRemoteTest()`'s URIs at a staging/prod host while still using these values, and
do not lift them into other repos' tests as if they were generic throwaway creds.

## Gotchas when adding a new systest

- Guard the test body with `if (config.isSystemTestEnabled())` — this is the repo's
  convention for making systests skippable (flip the instance's `systemTest` field, not an
  environment variable, to disable them) and it also sleeps
  `TIME_WAIT_BETWEEN_SYSTEMTEST` (15ms) to throttle hits on the shared dev server.
- Each `logOnSystemTest*` helper re-calls `SSLTool.disableCertificateValidation()` and
  re-logs-on the application from scratch — they don't reuse `myApplicationToken` across
  calls, so calling more than one in the same test re-authenticates against
  `whydahdev.cantara.no` each time.
- `EnvironmentService.setTestVariables(...)` is called in the constructor alongside the
  URI setup, but its actual env-override mechanism is non-functional (see the
  `EnvironmentService`-focused skill for that) — don't rely on it to make
  `System.getenv("IAM_MODE")` return `"TEST"` inside command code; only
  `EnvironmentService.getVariable(...)` callers see the override.
