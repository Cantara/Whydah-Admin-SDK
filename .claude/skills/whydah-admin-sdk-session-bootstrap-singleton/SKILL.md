---
name: whydah-admin-sdk-session-bootstrap-singleton
description: Explains how BaseAdminWhydahServiceClient's three constructors (explicit URLs, ConstrettoConfiguration, Properties) all funnel into one classloader-wide static `was` field, so whichever credentials build it first silently win for every later instance in the JVM. Use this when constructing more than one BaseAdminWhydahServiceClient (or subclass) with different credentials/environments in the same JVM, when a second client appears to talk to the wrong STS/UAS endpoint, or when adding a new constructor overload to this class.
---

# BaseAdminWhydahServiceClient's shared static session

`src/main/java/net/whydah/sso/session/baseclasses/BaseAdminWhydahServiceClient.java`

## The field

```java
static WhydahApplicationSession was = null;   // line 34 — package-visible, not private, not volatile
```

This is a plain static field on the class itself (not on `WhydahApplicationSession`, which has its
own separate singleton semantics documented in `whydah-sdk-development`). Every instance of
`BaseAdminWhydahServiceClient` — and every subclass — in the same classloader shares this one field.

## The three constructors all guard it the same way

| Constructor | Lines | Source of credentials/URLs |
|---|---|---|
| `(String securitytokenserviceurl, String useradminserviceurl, ApplicationCredential)` | 44-59 | explicit args |
| `(ConstrettoConfiguration configuration)` | 61-103 | `configuration.evaluateToString("applicationid"/"applicationname"/"applicationsecret")`, `"securitytokenservice"`, `"useradminservice"` |
| `(Properties properties)` | 106-144 | same property keys via `properties.getProperty(...)` |

Each one ends with the identical pattern:

```java
if (was == null) {
    was = WhydahApplicationSession.getInstance(stsUrl, uasUrl, applicationCredential);
}
```

(lines 48, 91, 138). There is **no synchronization** around this check-then-act — it is a textbook
unguarded double-checked-locking shape. More importantly for correctness (not just thread-safety):
**whichever constructor call happens to run first in the JVM wins, permanently.** A second
construction — even via a different constructor overload, with different URLs or a different
`ApplicationCredential` — sees `was != null`, skips initialization entirely, and silently reuses
the first session. No exception, no log line, no signal that the new instance's URLs/credentials
were ignored.

## It's not just `getWAS()` — the bare field is used everywhere

`getWAS()` (line 148-150) just returns the static field, but most of the class's own methods read
the bare `was` field directly rather than going through any instance-scoped accessor:
`ensureActiveAppToken()` (170-201), `isApplicationTokenIdValid()` (166), `getMyAppTokenID()` /
`getMyAppTokenXml()` (216, 220), `getUserTokenByUserTicket()` (236), `getUserTokenByPin()` (253),
`getApplicationList()` (368), `updateOrCreateUserApplicationRoleEntry()` (393), etc. So the bug
surface isn't "don't call `getWAS()` carelessly" — practically every operational method on a second
instance is quietly operating against the *first* instance's application identity and token.

## A concrete inconsistency that makes this harder to debug

Per-instance URI fields (`uri_securitytoken_service`, `uri_useradmin_service`, ...) **are** set
correctly from each constructor's own arguments, and most methods do use them
(`getUserTokenFromUserTokenId` line 227, `getUserTokenByUserTicket` line 236,
`getUserTokenByPin` line 253, etc. all use the instance's own `uri_securitytoken_service`).

But `getUserTokenXml()` (lines 203-212) is the one method that instead resolves the STS endpoint
from the shared session:

```java
return new CommandGetUserTokenByUserTokenId(new URI(was.getSTS()),   // line 207 — NOT uri_securitytoken_service
        was.getActiveApplicationTokenId(),
        was.getActiveApplicationTokenXML(),
        userTokenId).execute();
```

So on a second-constructed instance, `instance.uri_securitytoken_service` can correctly hold the
*new* STS URL you passed in, while `getUserTokenXml()` still calls out to the *old* (first) STS —
even though every other sibling method on the same object uses the field you'd expect. Don't trust
the instance's own URI fields as proof of which backend a given call will actually hit; check
whether that specific method reads `was.getSTS()` / `was.getActiveApplicationTokenId()` or the
instance field.

## When this actually bites

- Any process that needs two independent admin sessions in one JVM — e.g. talking to two
  environments (staging + prod), two tenants, or two separate `ApplicationCredential`s — by
  constructing two `BaseAdminWhydahServiceClient`s. The second one looks fully configured
  (its own URI fields are set) but silently operates as the first.
- Test suites that build a `static BaseAdminWhydahServiceClient client` once per class
  (the pattern used in `src/test/java/net/whydah/sso/usecases/AddUserRoleTest.java`,
  `@BeforeClass`) never hit this, because only one set of credentials is ever constructed per
  JVM run — which is exactly why the bug doesn't show up in this repo's existing tests.
- Any new constructor overload added to this class must also check `was == null` to stay
  consistent with the other three — but doing so just perpetuates the "first wins" trap rather
  than fixing it. If you need genuinely independent sessions, you need a non-static holder, not
  another constructor following this pattern.

## Not covered here

`WhydahApplicationSession.getInstance()`'s own singleton behavior lives in `Whydah-Java-SDK`
(outside this repo) and is covered by the `whydah-sdk-development` skill. The scheduled user-session
renewal loop (`WhydahAdminUserSession`, a separate class that takes a `WhydahApplicationSession` as
a constructor argument rather than reading the static field) is its own topic, not this one.
