---
name: whydah-admin-sdk-user-role-upsert-workflow
description: Explains the find-app → find-role → create-or-update sequencing inside BaseAdminWhydahServiceClient.updateOrCreateUserApplicationRoleEntry, its empty-application-list refresh fallback, and why the method deliberately skips re-fetching the user token afterward. Use this when adding or debugging role upsert logic in this SDK, when a role update "doesn't stick" on first call after startup, or when someone proposes re-adding a user-token refresh after the role commands run.
---

# updateOrCreateUserApplicationRoleEntry upsert workflow

`BaseAdminWhydahServiceClient.updateOrCreateUserApplicationRoleEntry(...)` in
`src/main/java/net/whydah/sso/session/baseclasses/BaseAdminWhydahServiceClient.java`
(method starts at line 375) is the single entry point for "give this user role X with
value Y on application Z, creating the role entry if it doesn't exist yet." It is a
four-step sequence, and each step has a specific failure mode worth knowing before you
touch it.

## The sequence

1. **`ensureActiveAppToken()`** — called first, unconditionally. This blocks (polling
   every 500ms, up to ~30s) until `was.getActiveApplicationTokenId()` is non-empty, or
   throws `RuntimeException("Failed to get an active app token from STS")`. Every
   downstream UAS call in this method needs this app token, so if you're debugging a
   hang here, it's STS, not UAS.

2. **Find the application** (step a in the inline comments) — linear scan of
   `getApplicationList()` matching `app.getId().equalsIgnoreCase(applicationId)`.
   `getApplicationList()` itself lazily calls `was.updateApplinks()` if the cached list
   is `null` — but note the method does its *own* extra check on top of that (see
   "empty-list fallback" below). If no app matches, the method returns `false`
   immediately — **it does not throw**, so a wrong `applicationId` silently no-ops.

3. **Find the existing role entry** (step b) — calls
   `CommandGetUserRoles(uri_useradmin_service, getMyAppTokenID(), adminUserToken.getUserTokenId(), userToken.getUid())`,
   whose `getTargetPath()` builds
   `{myAppTokenId}/{adminUserTokenId}/user/{userID}/roles` (see
   `CommandGetUserRoles.java`). If this returns `null`, the method logs
   `"Cannot retrieve the user role data"` and returns `false` — it does NOT treat
   "no roles yet" as "create a new one" at this stage. The JSON is parsed with
   `UserRoleMapper.fromJsonAsList(rolesJson)`, then matched by **both**
   `appFound.getId().equals(appRoleEntry.getApplicationId())` AND
   `appRoleEntry.getRoleName().equalsIgnoreCase(roleName)` — role name match is
   case-insensitive, application id match is not.

4. **Create or update** (step c) — this is the actual upsert branch:
   - No match found → build a new `UserApplicationRoleEntry(userToken.getUid(),
     appFound.getId(), appFound.getName(), organization, roleName, roleValue)` and
     call `CommandAddUserRole(...).execute()`.
   - Match found → mutate the existing entry in place with
     `selectApplicationEntry.setRoleValue(roleValue)`, then call
     `CommandUpdateUserRole(uri_useradmin_service, getMyAppTokenID(),
     adminUserToken.getUserTokenId(), userToken.getUid(),
     selectApplicationEntry.getId(), selectApplicationEntry.toJson()).execute()`.

   Both branches return `true` iff the command's `result` is non-null; any thrown
   exception anywhere in the method is caught by the outer `try/catch`, logged via
   `log.error("updateOrCreateUserApplicationRoleEntry failed: " + ex.getMessage())`
   (plus `ex.printStackTrace()`), and converted to `return false`. Callers never see
   an exception from this method — they only see a boolean.

## The empty-application-list fallback (the part easy to miss)

```java
List<Application> apps = getApplicationList();
if (apps == null || apps.size() == 0) {
    log.warn("No APPS initialized - trying to refrest application list");
    was.updateApplinks(true);
    apps = getApplicationList();
}
```

`getApplicationList()` already does a lazy refresh (`was.updateApplinks()` with no
args) when the cache is `null` — but that's a `null` check only. If `updateApplinks()`
ran once already and genuinely came back with a zero-length list (UAS returned no
applications, a transient failure, startup race, etc.), the cache is non-null-but-empty
and the lazy refresh inside `getApplicationList()` never fires again. This method's own
check (`apps.size() == 0`, not just `apps == null`) is what forces a **second, forced**
refresh via `was.updateApplinks(true)` — note the `true` argument, which is the signal
to bypass the "already have a cache" short-circuit. If you see the warning
`"No APPS initialized - trying to refrest application list"` (yes, that's a real typo
in the log message — grep for `refrest` if you're searching logs) in production, the
first `updateApplinks()` call came back empty and this is the retry path kicking in,
not a bug in this method.

## Why there is no post-update user-token refresh (and don't add one back)

Below the `return true/false` in the update/create branch there is commented-out dead
code:

```java
//refresh is already called from UAS
//No need to call from here, CommandUpdateUserRole/CommandAddUserRole will trigger the refresh_usertoken from UAS after updating
//                Thread.sleep(1000);
//                String updatedUserTokenXML = (new CommandRefreshUserToken(...)).execute();
```

This is left in deliberately as documentation, not leftover cruft to clean up. The
reasoning: `CommandAddUserRole` / `CommandUpdateUserRole` hit UAS endpoints, and **UAS
itself** triggers the `refresh_usertoken` flow against STS as a side effect of a
successful role write — the client doesn't need to (and previously did, with a
`Thread.sleep(1000)` before polling for the refreshed token, which this comment block
shows was the old approach). If you're chasing a bug where a caller reads a stale
`UserToken` immediately after `updateOrCreateUserApplicationRoleEntry` returns `true`,
look at whether UAS's refresh actually completed / propagated — do not "fix" it by
uncommenting this block or adding a new `CommandRefreshUserToken` call here; that
reintroduces a redundant round-trip and a fixed 1-second sleep that was intentionally
removed.

## Practical gotchas for callers

- Both `userTokenXml` and `adminUserTokenXml` are parsed via
  `UserTokenMapper.fromUserTokenXml(...)` at the top of the method, before the app
  lookup. A malformed token XML fails here and is swallowed by the outer catch —
  you'll see `updateOrCreateUserApplicationRoleEntry failed: <mapper exception
  message>` in logs, not a stack trace at the call site.
- The method returns `boolean`, never throws out of the public API (`throws Exception`
  is declared but the method's own body catches everything) — a caller relying on
  exceptions for error handling will never get one from a bad `applicationId`, a UAS
  outage during `CommandGetUserRoles`, or a parse failure. Check the return value, not
  just "did it throw."
- `organization` is only used when *creating* a new `UserApplicationRoleEntry`; on the
  update path the existing entry's organization is left untouched — only `roleValue`
  is mutated via `setRoleValue`.
