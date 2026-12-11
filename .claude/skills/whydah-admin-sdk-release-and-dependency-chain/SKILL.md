---
name: whydah-admin-sdk-release-and-dependency-chain
description: Explains how this repo gets released (maven-release-plugin, driven by an external Jenkins job — there is no GitHub Actions release workflow in-repo) and how a Whydah-Java-SDK release cascades into this repo's `whydah.sdk.version` property through TWO independent, uncoordinated automations (a direct "chain-release"/"sentinel" bot push, and ordinary Renovate PRs), plus the one Renovate rule this repo disables for maven-surefire-plugin. Use this when cutting or debugging a release, when a `pom.xml` diff shows `whydah.sdk.version` changing, when a Renovate PR for Whydah-Java-SDK looks stale/duplicate/conflicting, or when deciding whether to let Renovate touch maven-surefire-plugin.
---

# Release flow and the Whydah-Java-SDK dependency chain

## The release mechanism is NOT in this repo's CI config

`.github/workflows/` only has two workflows: `sign-kcp.yml` (re-signs `knowledge.yaml` on
push to `knowledge.yaml`, delegating to `Cantara/.github/.github/workflows/sign-kcp.yml@main`)
and `codeql-analysis.yml` (security scanning on push/PR/weekly cron). **Neither builds,
tests, nor releases the jar.** Actual releases are cut by `maven-release-plugin` driven from
an external Jenkins box — every release commit pair in `git log` is authored by
`Jenkins <jenkins@ip-172-31-26-66.eu-central-1.compute.internal>`, e.g.:

```
4f5b2b2 [maven-release-plugin] prepare release Whydah-Admin-SDK-3.1.12
24c38c4 [maven-release-plugin] prepare for next development iteration
```

The pair is the standard two-commit dance on `pom.xml`:
1. **prepare release**: `<version>3.1.12-SNAPSHOT</version>` → `<version>3.1.12</version>`,
   and `<scm><tag>HEAD</tag>` → `<tag>Whydah-Admin-SDK-3.1.12</tag>` (this repo's `<tag>`
   element lives inside `<scm>`, around line 28 of `pom.xml`).
2. **prepare for next development iteration**: version → `3.1.13-SNAPSHOT`, tag back to `HEAD`.

If you're trying to reproduce or debug a release locally, don't look for a `release.yml`
workflow — there isn't one. You either need access to the Jenkins job or you run
`mvn release:prepare release:perform` by hand against the same `<scm>` block (uses
`ssh://git@github.com/cantara/Whydah-Admin-SDK.git` per the `developerConnection`, line 25).

The currently-checked-out `pom.xml` is mid-cycle: `<version>3.1.13-SNAPSHOT</version>`
(line 5), i.e. released as `3.1.12`, not yet re-released.

## `whydah.sdk.version` is bumped by TWO separate, uncoordinated bots

The `<whydah.sdk.version>` property (line 17 of `pom.xml`, currently `3.1.14`) controls the
`net.whydah.sso:Whydah-Java-SDK` dependency version (declared right below it, lines 76-86).
Whydah-Java-SDK is a *different* repo, and its own releases cascade into this one. There are
two independent mechanisms doing that cascade, and they are not aware of each other:

**1. A direct bot push to master** (no PR), author `huy <misterhuydo@gmail.com>` (git shows
the display name as either `huy` or `misterhuydo`). Message format has changed over time —
you'll see all of these in history:

```
a913fb8 chore(deps): chain-release bump Whydah-Java-SDK (${whydah.sdk.version})->3.1.13
2a23a12 chore(deps): update Whydah-Java-SDK to 3.1.9 [sentinel]
c5d24d8 chore(deps): update Whydah-Java-SDK to 3.1.5 [sentinel-chain]
```

(the `[sentinel-chain]` commit body adds "Part of release chain: Whydah-Java-SDK ->
Whydah-Admin-SDK"). Each of these is a single-line diff bumping only the
`<whydah.sdk.version>` property value, pushed directly — no PR number, no review. It fires
right after Whydah-Java-SDK itself releases.

**2. Ordinary Renovate PRs**, e.g.:

```
7290274 Update dependency net.whydah.sso:Whydah-Java-SDK to v3.1.14 (#210)
1966594 Update dependency net.whydah.sso:Whydah-Java-SDK to v3.1.12 (#202)
```

also touching the same single `<whydah.sdk.version>` line, opened and merged as normal
Renovate PRs through `renovate.json`'s `local>cantara/Cantara-Renovate-Config` preset.

**Why this matters:** both automations target the exact same property line. In the history
they've landed sequentially without conflict (e.g. the direct bump `3.1.12→3.1.13` landed,
*then* Renovate later opened `3.1.13→3.1.14`), but there's no coordination preventing a race:
if Renovate opens a PR for a version the direct-push bot is about to supersede (or vice
versa), expect a stale/conflicting Renovate PR rather than a real problem with the dependency
itself. If you see a Renovate PR for `Whydah-Java-SDK` that seems to duplicate or conflict
with a recent direct commit, check `git log -- pom.xml` for a `chain-release`/`sentinel`
commit first before debugging it as a Renovate config issue.

## The one Renovate rule this repo disables

`renovate.json` extends the org preset but adds one repo-local override:

```json
"packageRules": [
  {
    "matchManagers": ["maven"],
    "matchPackageNames": ["org.apache.maven.plugins:maven-surefire-plugin"],
    "enabled": false
  }
]
```

So Renovate will never open a PR to bump `maven-surefire-plugin`'s version. It stays pinned
at the explicit `<version>3.2.5</version>` set in the `<build><plugins>` block (`pom.xml`
lines 111-120), alongside its non-default config:

```xml
<configuration>
    <forkCount>1</forkCount>
    <reuseForks>false</reuseForks>
    <argLine>--add-opens java.base/java.lang=ALL-UNNAMED</argLine>
</configuration>
```

The repo doesn't document *why* (no commit message or comment ties the `enabled: false` rule
to a specific surefire regression), so treat "surefire version is frozen, don't let anything
auto-bump it" as the intent, but don't assume the exact failure mode without checking — if you
need to bump it deliberately, do it by hand in a dedicated change and re-verify
`forkCount`/`reuseForks`/`argLine` still behave, rather than assuming Renovate would have
caught a regression.

## The parent POM is a private Cantara artifact, not on Maven Central

```xml
<parent>
    <groupId>no.cantara.emi</groupId>
    <artifactId>parent</artifactId>
    <version>8</version>
</parent>
```

(`pom.xml` lines 9-13). It resolves from the `<repositories>` block at the bottom of the file
— `cantara-releases` / `cantara-snapshots` at `mvnrepo.cantara.no` (lines 136-149), the same
two repos needed to resolve Whydah-Java-SDK snapshots. A clean-room `mvn clean install` will
fail to resolve the parent (and the SDK dependency, if it's ever on a `-SNAPSHOT`) without
network access to `mvnrepo.cantara.no` — this isn't a public-Maven-Central-only build.

## A loose thread worth knowing about: `knowledge.yaml`'s `version` field drifts

`knowledge.yaml` (the KCP manifest, re-signed by `sign-kcp.yml` on every push that touches it)
declares `version: 2.30.7-SNAPSHOT` at the top level — unrelated to and far behind the actual
`pom.xml` version (`3.1.13-SNAPSHOT`). Nothing in this repo keeps the two in sync; the
`maven-release-plugin` commits only ever touch `pom.xml`. Don't read `knowledge.yaml`'s
`version:` field as the project's real release version.
