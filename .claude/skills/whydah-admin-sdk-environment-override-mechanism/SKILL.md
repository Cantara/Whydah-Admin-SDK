---
name: whydah-admin-sdk-environment-override-mechanism
description: Explains why net.whydah.sso.util.EnvironmentService (setTestVariables/getVariable) silently fails to override real process environment variables in-JVM, and what to use instead. Use this when writing or debugging a test/bootstrap that needs IAM_MODE, ApplicationMode, or any other env-derived setting to take a specific value, especially if values set via EnvironmentService or System.setProperty don't seem to reach code that reads System.getenv(...) directly.
---

# EnvironmentService does not actually override the environment

`src/main/java/net/whydah/sso/util/EnvironmentService.java` looks like it lets you
inject fake environment variables at runtime. It doesn't. It's a thin, local-only
cache that most of the codebase never reads from.

## What the code actually does

```java
public static void setTestVariables(Map<String, String> variables) {
    testEnvironment.putAll(variables);
    try {
        Class<?> processEnvironmentClass = Class.forName("java.lang.ProcessEnvironment");
        Method getenv = System.class.getMethod("getenv");
        Map<String, String> env = (Map<String, String>) getenv.invoke(null);
        testEnvironment.forEach((key, value) ->
            System.out.println("Setting environment test value: " + key + "=" + value));
        // The environment will still be accessed through System.getenv, but at least we've logged
        // our test values for debugging
    } catch (Exception e) {
        System.err.println("Note: Could not set environment variables directly due to Java security restrictions. ...");
    }
}

public static String getVariable(String key) {
    if (testEnvironment.containsKey(key)) {
        return testEnvironment.get(key);        // only reachable via this method
    }
    String value = System.getenv(key);
    if (value == null && "IAM_MODE".equals(key)) {
        return "TEST";                          // hardcoded default, IAM_MODE only
    }
    return value;
}
```

Key points, verified by reading the class (not inferred):

- `setTestVariables` never mutates the real environment. The reflective calls it
  makes (`Class.forName`, `System.class.getMethod("getenv")`, `invoke(null)`) are
  all plain public API and succeed fine on JDK 21 (this repo's `pom.xml` targets
  `maven.compiler.release` 21) — so the `catch` block that blames "Java security
  restrictions" is normally never even entered. The method just logs the values
  and stores them in the static `testEnvironment` map. Nothing touches the actual
  process environment, on any JVM version.
- `getVariable(key)` checks `testEnvironment` **first**. So a value set via
  `setTestVariables` is visible *only* to code that calls
  `EnvironmentService.getVariable(...)`. Any code — including code elsewhere in
  Whydah that reads `System.getenv("IAM_MODE")` directly — never sees it.
- The only hardcoded fallback is `IAM_MODE` defaulting to `"TEST"` when both the
  test map and the real env are empty. `ApplicationMode` and every other key get
  no fallback at all and will return `null` if nobody has set them one of these
  ways.

## The one real caller, and the workaround it already uses

`src/test/java/net/whydah/sso/util/AdminSystemTestBaseConfig.java` (constructor,
around line 62) is the only place in the repo that calls this class:

```java
addToEnv.put("IAM_MODE", "TEST");
addToEnv.put("ApplicationMode", "TEST");
EnvironmentService.setTestVariables(addToEnv);          // no-op on the real env

System.setProperty("IAM_MODE", "TEST");                  // the part that actually does something
System.setProperty("ApplicationMode", "TEST");

System.out.println("IAM_MODE is set to: " + EnvironmentService.getVariable("IAM_MODE"));
```

Note it calls `System.setProperty` right next to the broken call — whoever wrote
this already worked around the no-op by also setting a JVM **system property**.
But a system property is not an environment variable: it only helps code that
reads `System.getProperty("IAM_MODE")`, not `System.getenv("IAM_MODE")`. If the
code you're trying to influence reads the real env, neither `EnvironmentService`
nor `System.setProperty` will reach it.

## There's a second, dead attempt at the real thing

The same test file defines `AdminSystemTestBaseConfig.setEnv(Map<String,String>)`
(around line 240) — the classic pre-Java-9 trick of reflectively reaching into
`java.lang.ProcessEnvironment`'s `theEnvironment` / `theCaseInsensitiveEnvironment`
fields via `setAccessible(true)`. Unlike `EnvironmentService`, this one *would*
actually try to mutate the real environment map — but it is never called from
anywhere in the repo (verified: `grep -rn "setEnv(" --include=*.java` finds only
the definition). If someone wires it up expecting it to work on this repo's
target JDK (21), it will throw `InaccessibleObjectException` at the
`setAccessible(true)` call, because those `java.base` internals aren't opened
unless the JVM is started with
`--add-opens java.base/java.lang=ALL-UNNAMED`.

## What to actually do

If you need `IAM_MODE` / `ApplicationMode` / any other env-derived value set for
a test or local run, in order of reliability:

1. **Set a real OS environment variable** before the JVM starts (shell export,
   Docker `-e`, CI job env, IDE run-config env vars). This is the only option
   that `System.getenv(...)` call sites anywhere (in this repo or in whatever
   downstream Whydah service you're exercising) will actually see.
2. **Pass a `-D` system property** at JVM startup (or call `System.setProperty`
   early enough) *and* make sure the reading code calls `System.getProperty`,
   not `System.getenv`. Check which one the target call site uses — this repo
   mixes both.
3. Do **not** rely on `EnvironmentService.setTestVariables` to make a value
   visible anywhere except through `EnvironmentService.getVariable` itself.

If you're about to add a new caller of `EnvironmentService.getVariable`,
remember it silently defaults unknown/unset `IAM_MODE` to `"TEST"` — a typo'd
key or a forgotten `setTestVariables` call for any *other* variable won't fail
loudly, it just returns `null` (or, only for `IAM_MODE`, a silent `"TEST"`).
