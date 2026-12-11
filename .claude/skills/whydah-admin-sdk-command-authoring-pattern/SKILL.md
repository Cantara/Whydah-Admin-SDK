---
name: whydah-admin-sdk-command-authoring-pattern
description: Describes the shared authoring template for this repo's ~30 Command classes under src/main/java/net/whydah/sso/commands/ — the two-constructor (default-timeout + explicit-timeout) convention, the getTargetPath() URL-building override, dealWithRequestBeforeSend() for request bodies, and the construction-time validation that only LOGS on a bad token (ApplicationTokenID.isValid / UserTokenId.isValid) instead of throwing. Use this when adding a new CommandXxx class, reviewing one in a PR, or debugging a call that silently no-ops instead of failing.
---

# Whydah-Admin-SDK Command authoring pattern

Every admin-API wrapper in this repo (`src/main/java/net/whydah/sso/commands/adminapi/**`
plus the internal ones under `src/main/java/net/whydah/sso/internal/commands/uib/**`) is a
small Hystrix command that follows the exact same shape. ~30 classes do this
(`CommandAddUser`, `CommandGetUser`, `CommandDeleteUser`, `CommandUpdateUser`,
`CommandListUsers`, `CommandAddApplication`, `CommandAddUserRole`, etc.). This skill is the
authoring template for *any* of them — not the business meaning of a specific one.

## The four moving parts

1. **Base class picked by HTTP verb**, from
   `net.whydah.sso.commands.baseclasses` (defined in the Whydah-Java-SDK dependency, not
   this repo): `BaseHttpPostHystrixCommand<R>`, `BaseHttpGetHystrixCommand<R>`,
   `BaseHttpPutHystrixCommand<R>`, `BaseHttpDeleteHystrixCommand` /
   `BaseHttpDeleteHystrixCommandForBooleanType`. Constructor signature is always
   `(URI serviceUri, String myAppTokenXml, String myAppTokenId, String hystrixGroupKey, int timeoutMs)`.
   Pass `""` for `myAppTokenXml` (every command here does — the XML variant is unused in
   this SDK) and a group key like `"UASUserAdminGroup"`.

2. **Two constructors, always** — one with a `DEFAULT_TIMEOUT` and one that takes an
   explicit `int timeout` as the last parameter, both otherwise identical:

   ```java
   public static int DEFAULT_TIMEOUT = 6000;

   public CommandGetUser(URI userAdminServiceUri, String myAppTokenId, String adminUserTokenId, String userID) {
       super(userAdminServiceUri, "", myAppTokenId, "UASUserAdminGroup", DEFAULT_TIMEOUT);
       ...
   }
   public CommandGetUser(URI userAdminServiceUri, String myAppTokenId, String adminUserTokenId, String userID, int timeout) {
       super(userAdminServiceUri, "", myAppTokenId, "UASUserAdminGroup", timeout);
       ...
   }
   ```

   `DEFAULT_TIMEOUT` is a **public, non-final `static int`** on every one of these classes
   (e.g. `CommandGetUser.DEFAULT_TIMEOUT`, `CommandAddUser.DEFAULT_TIMEOUT` — each class has
   its own field, they don't share one). It's mutable, so in theory a caller can reassign
   it and silently change the default for every future no-timeout construction of that
   class in the JVM. New commands should declare their own `DEFAULT_TIMEOUT` the same way
   for consistency, but be aware it's not actually a constant.

3. **`getTargetPath()`** — the only required override, builds the path segment appended
   to the service base URI (concatenation happens in the base class's `doPostCommand()` /
   equivalent: `uriString += getTargetPath()`). Convention is
   `{myAppTokenId}/{adminUserTokenId}/<resource>[/<id>]`, built with plain string
   concatenation (no `UriBuilder`, no encoding):
   ```java
   // CommandGetUser
   protected String getTargetPath() {
       return myAppTokenId + "/" + adminUserTokenId + "/user/" + userId;
   }
   // CommandListUsers — path-segment query, not a query string
   protected String getTargetPath() {
       return myAppTokenId + "/" + adminUserTokenId + "/users/find/" + userQuery;
   }
   ```
   A few commands break the `{appToken}/{adminToken}/...` prefix convention — e.g.
   `CommandCreatePinVerifiedUser` builds `"user/" + myAppTokenId + "/" + userTicket + ...`
   instead. Check the existing sibling command for the exact resource path rather than
   assuming the prefix order.

4. **`dealWithRequestBeforeSend(HttpRequest request)`** — override this (not `run()`) to
   attach a body on POST/PUT. The base implementation is a no-op that just returns
   `request` unchanged, so GET/DELETE commands typically don't override it at all:
   ```java
   // CommandAddUser / CommandUpdateUser
   protected HttpRequest dealWithRequestBeforeSend(HttpRequest request) {
       return request.contentType("application/json").send(userIdentityJson);
   }
   ```
   Form-encoded bodies and query params go through `getFormParameters()` /
   `getQueryParameters()` instead (see `CommandSendSMSToUserTarget365`,
   `CommandCreatePinVerifiedUser`) — the base class wires those into the request for you
   before `dealWithRequestBeforeSend` runs, so only override them, don't also build the
   query string by hand inside `getTargetPath()`.

   For non-2xx-shaped "success" semantics, override `dealWithFailedResponse(String body, int statusCode)`
   instead of fighting `dealWithResponse`. Example, `CommandDeleteUser` treats UAS's 204 as
   success:
   ```java
   protected Boolean dealWithFailedResponse(String responseBody, int statusCode) {
       if (statusCode == 204) return true;
       return super.dealWithFailedResponse(responseBody, statusCode);
   }
   ```

## The silent-failure trap: construction-time validation only logs

Every constructor runs this validation pattern, and it is **log-only, never throws**:

```java
if (userAdminServiceUri == null || !ApplicationTokenID.isValid(myAppTokenId)
        || !UserTokenId.isValid(adminUserTokenId) || userIdentityJson == null) {
    log.error(TAG + " initialized with null-values - will fail - ...", ...);
}
```

`ApplicationTokenID.isValid(String)` and `UserTokenId.isValid(String)` (both in
Whydah-TypeLib, `net.whydah.sso.ddd.model.{application,user}`) just try to construct an
`ApplicationTokenID` / `UserTokenId` (which extend `AbstractBaseId`, enforcing length
20–36 plus a character-pattern check) and catch any exception to return `false`. So:

- A `null`, too-short, too-long, or pattern-invalid token makes `isValid()` return `false`
  — the constructor logs an `error` line and **returns normally**. The `Command` object is
  constructed successfully, with the bad token stored in its field.
- Nothing throws until `.execute()` (or `.queue()`) is actually called, and even then the
  failure shows up as an HTTP error from the Whydah service (because the bad token lands
  directly in the URL via `getTargetPath()`), not as a validation exception pointing at
  the real cause.
- If you only grep logs at `warn`/`error` level and don't correlate by `TAG`
  (`this.getClass().getName() + ", pool :" + hystrixGroupKey`, set in the base class), the
  one line of evidence is easy to miss amid Hystrix's own circuit-breaker logging.

**When adding a new Command**, keep this validation line for consistency with its
siblings, but don't assume it protects callers — it's defensive logging, not a guard. If
the new command's failure mode matters (e.g. it's on a hot path or scripted/batch caller),
consider throwing `IllegalArgumentException` in the constructor instead, or validating
before construction, rather than copying the log-only pattern verbatim.

## Where this sits relative to other Whydah skills

This skill is the generic class-shape template — "how do I write/extend a `CommandXxx`
class correctly." It deliberately does not cover: SDK-level session/auth concepts
(`whydah-sdk-development`), STS-side token issuance (`whydah-sts-development`), what UAS
actually does with each endpoint server-side (`whydah-core-backend`), overall Whydah
architecture (`cantara-whydah`), or the specific multi-command business workflow in
`BaseAdminWhydahServiceClient.updateOrCreateUserApplicationRoleEntry` (covered by the
sibling skill `whydah-admin-sdk-user-role-upsert-workflow` in this same repo).
