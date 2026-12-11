---
name: whydah-admin-sdk-sms-target365-integration
description: Covers CommandSendSMSToUserTarget365 (src/main/java/net/whydah/sso/commands/adminapi/user/CommandSendSMSToUserTarget365.java), the one Command class in this repo that talks to a third-party vendor (Target365/Strex) instead of Whydah's own UAS/STS — it carries no app token, authenticates with a vendor API-key header, fully re-implements doPostCommand() to accept HTTP 201, and normalizes phone numbers with a Norway-biased heuristic. Use this when touching that file, adding another non-Whydah vendor integration command, or debugging an SMS that silently failed to normalize or send.
---

# CommandSendSMSToUserTarget365: the non-Whydah command

`src/main/java/net/whydah/sso/commands/adminapi/user/CommandSendSMSToUserTarget365.java`

This is the only command in `adminapi/user` (and, by the grep used to write this skill,
the only command in the whole repo) that does not talk to Whydah's own STS/UAS. It calls
Target365's SMS gateway (`https://github.com/Target365/REST`) directly. The sibling skill
`whydah-admin-sdk-command-authoring-pattern` documents the shared shape every other
`CommandXxx` class follows; this file breaks three of those conventions at once, which is
exactly why it needs its own notes rather than being treated as "just another Command."

## 1. No app token — vendor API key instead

Every other command in this package passes a real `myAppTokenId` as the base class's third
constructor argument (`super(uri, "", myAppTokenId, "UASUserAdminGroup", timeout)`). This one
passes empty strings for *both* the token-XML and token-id slots, and uses its own class name
as the Hystrix group key instead of the usual `"UASUserAdminGroup"`:

```java
super(URI.create(serviceURL), "", "", "CommandSendSMSToUserTarget365", DEFAULT_TIMEOUT);
```

Auth instead happens in `dealWithRequestBeforeSend()`, via a vendor header:

```java
request.header("X-ApiKey", apiKey);
```

`apiKey` is a plain constructor argument (second parameter, right after `serviceURL`) — there
is no `ApplicationTokenID.isValid(...)` check on it the way `myAppTokenId` gets checked
elsewhere. The constructor's null-guard (lines ~64-68) only logs if `apiKey` is null; it never
validates the key is well-formed, and a bad/expired key surfaces only as a Target365 HTTP
failure at `.execute()` time, not at construction.

## 2. Full `doPostCommand()` override — not just `dealWithRequestBeforeSend`

The authoring-pattern skill is explicit that commands override `dealWithRequestBeforeSend()`
(and occasionally `dealWithFailedResponse()`), never the base class's HTTP-send loop. This
command is the exception: it re-implements `doPostCommand()` from scratch (lines ~171-219),
duplicating the base class's own request-building logic (building the URI from
`whydahServiceUri` + `getTargetPath()`, `request.trustAllCerts()` /
`request.trustAllHosts()`, form-parameter handling, byte-array response reading) for one
reason — the base implementation apparently only treats HTTP 200 as success, and Target365's
`POST /api/out-messages` returns **201 Created** on acceptance:

```java
switch (statusCode) {
    case java.net.HttpURLConnection.HTTP_OK:
    case java.net.HttpURLConnection.HTTP_CREATED:
        onCompleted(responseAsText);
        return dealWithResponse(responseAsText);
    default:
        onFailed(responseAsText, statusCode);
        return dealWithFailedResponse(responseAsText, statusCode);
}
```

If you need the same "non-200 2xx is still success" fix for a *Whydah*-side command, prefer
overriding `dealWithFailedResponse(String, int)` the way `CommandDeleteUser` does for its 204
(see the authoring-pattern skill) — that's a few lines, not a parallel re-implementation of
the HTTP transport. This file's approach means any future fix/behavior change in the base
class's `doPostCommand()` (timeouts, cert handling, logging) has to be manually re-applied
here too, since this override shadows it entirely.

There is no `CommandSendSMSToUserTarget365Test` in `src/test/java` — this path is untested in
this repo, and nothing in the repo (`BaseAdminWhydahServiceClient` or elsewhere) constructs or
calls this class. `BaseAdminWhydahServiceClient.sendSMSMessage(...)` instead uses
`CommandSendSms` (from the `net.whydah.sso.commands.extras` package, in the Whydah-SDK
dependency, not this repo) and `CommandGenerateAndSendSmsPin` — the Target365 path is wired up
nowhere in this codebase. Treat it as an integration point a consuming application wires up
itself, not as something exercised by this repo's own tests or facade.

## 3. `normalizePhoneNumber()` — a Norway-shaped heuristic, not E.164 parsing

Private method, lines ~97-118. No library (no libphonenumber) — just string surgery:

```java
phoneNumber = phoneNumber.replaceAll("[\\s\\-\\.]", "");   // strip spaces/dashes/dots
if (!phoneNumber.startsWith("+")) {
    if (phoneNumber.length() == 8) {
        phoneNumber = "+47" + phoneNumber;                  // 8 digits -> assumed Norwegian
    } else if (phoneNumber.startsWith("47") && phoneNumber.length() == 10) {
        phoneNumber = "+" + phoneNumber;                     // "47xxxxxxxx" -> "+47xxxxxxxx"
    } else if (!phoneNumber.startsWith("00")) {
        phoneNumber = "+" + phoneNumber;                     // anything else, blind "+" prefix
    }
}
```

Two concrete traps if you touch this or debug a failed send:

- **Any bare 8-digit number is assumed Norwegian**, regardless of actual origin. There's no
  signal in the input that says "this is a Norwegian mobile" other than its length — a non-NO
  8-digit number would get silently mis-prefixed with `+47`.
- **Numbers already in `00`-international format are left untouched.** The third branch only
  fires `if (!phoneNumber.startsWith("00"))`, so an input like `"0047..."` falls through all
  three branches and is sent to Target365 exactly as `"0047..."` — no `+`, no stripping of the
  `00` prefix. Target365's API expects E.164 (`+<countrycode>...`); a `00`-prefixed number is
  the one input shape this method silently fails to normalize into that format.

`messageContent`, `recipientPhoneNumber` (post-normalization), `serviceURL` and `apiKey` are
all checked in the null-guard, but `recipientPhoneNumber` is checked *after* normalization —
so a pre-normalization `null` is caught, but a string that normalized "successfully" into
something Target365 will reject (like the `00`-prefixed case above) is not.

## Other notable deviations (for completeness, not separate topics)

- `tag` defaults to `"sso"` when the constructor is passed `null`, and is sent to Target365 as
  a single-element JSON array (`payload.put("tags", tags)`), not a bare string.
- `deliveryReportUrl` and `correlationId` are optional (two extra constructor overloads exist
  for callers that want them); when `correlationId` is set it's nested under a `properties`
  JSON object, not a top-level field — match Target365's schema, not this SDK's usual flat
  JSON bodies (compare `CommandAddUser`'s `userIdentityJson`, which is passed through verbatim
  rather than assembled field-by-field).
- Response body is read into a `byte[]`, cloned, then decoded via
  `net.whydah.sso.util.StringConv.UTF8(...)` used fully-qualified inline rather than imported
  — harmless, but inconsistent with this file's own import block.

## Not covered here

The generic Command class shape, the two-constructor/`DEFAULT_TIMEOUT` convention, and
`getTargetPath()`/`dealWithRequestBeforeSend()` basics are `whydah-admin-sdk-command-authoring-pattern`'s
job, not this skill's — read that one first if the Hystrix-command shape itself is unfamiliar.
Whydah's own token/session model (`whydah-sdk-development`, `whydah-sts-development`), UAS
server-side behavior (`whydah-core-backend`), and general Whydah architecture
(`cantara-whydah`) are unrelated to this file: this command bypasses that whole token model
entirely in favor of the vendor's own API key.
