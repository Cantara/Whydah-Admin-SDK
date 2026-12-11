---
name: whydah-admin-sdk-kcp-self-manifest-drift
description: Explains why this repo's two machine-readable self-descriptions disagree — llms.txt points agents at a wiki-hosted KCP v0.14 manifest while knowledge.yaml is a separately CI-signed v0.26 manifest that is itself stale (version/date fields untouched since 2026-06-20 even through a 2026-07-14 manifest-format fix) — and which one to trust. Use this when an agent or tool is deciding which KCP manifest/endpoint is authoritative for Whydah-Admin-SDK, when editing knowledge.yaml or llms.txt, when sign-kcp.yml fails or knowledge.yaml.sig looks wrong, or when reconciling knowledge.yaml's `version`/`updated` fields against pom.xml or recent commits.
---

# Whydah-Admin-SDK's two KCP manifests disagree, and the "newer" one is stale too

This repo exposes **two different** machine-readable self-descriptions for AI agents, and they
point at two different manifests with two different KCP protocol versions:

| Source | Points at | KCP version | Signing |
|---|---|---|---|
| `llms.txt` (repo root, lines 10-11) | `https://wiki.cantara.no/knowledge/repos/Whydah-Admin-SDK.yaml` (wiki-hosted) | **v0.14** | unknown / wiki-managed |
| `knowledge.yaml` (repo root) | itself (`serving.manifest` → the raw GitHub URL of this same file) | **v0.26** | ed25519, repo-local, CI-signed |

An agent that reads `llms.txt` first (it's the conventional entry point) gets routed to a v0.14
wiki manifest and never sees the newer, self-signed, in-repo one at all. Nothing in either file
tells the reader the other one exists.

## Which one is authoritative

`knowledge.yaml` is the one actually maintained by this repo's own CI (see below), so treat it as
authoritative over the wiki copy. But don't trust its content blindly — see the next section.

## `knowledge.yaml` is itself stale, even after its last edit

Current fields (repo root `knowledge.yaml`):

```yaml
updated: "2026-06-20"
version: 2.30.7-SNAPSHOT
```

Compare `pom.xml`: `<version>3.1.13-SNAPSHOT</version>` — a different **major** version line
(2.x vs 3.x). Release history (`git log --oneline | grep 'prepare release'`) shows
`Whydah-Admin-SDK-3.1.7` through `3.1.12` all shipped after 2026-06-20, so `knowledge.yaml`'s
`version` field has been wrong since before the last time anyone touched the file.

That last edit is commit `33559a2` ("chore: KCP 0.26 — repair manifest YAML, add serving endpoint
binding", 2026-07-14) — it bumped `kcp_version` 0.21 → 0.26 and added the `serving:` block, but
**left `updated` and `version` untouched**. So the one commit whose whole purpose was fixing this
manifest didn't catch that the manifest's own version/date fields were already wrong. Don't assume
"the manifest was recently touched" means "the manifest's content is current" — check `updated`
and `version` against `pom.xml` and release tags independently every time.

If you're asked to refresh `knowledge.yaml`, update `version`/`updated` to match `pom.xml`'s
current version and today's date, not just whatever structural field prompted the edit.

## The signing pipeline (why `knowledge.yaml.sig` exists and how it's produced)

`.github/workflows/sign-kcp.yml` triggers on push to `main`/`master` touching `knowledge.yaml`,
and delegates to the org-wide reusable workflow `Cantara/.github/.github/workflows/sign-kcp.yml@main`
(`secrets: inherit`). This repo has **no local signing logic** — the actual ed25519 signing
happens in the central `Cantara/.github` repo, not here.

This replaced a broken in-repo workflow (`sign-manifests.yml`, deleted same day in `b17ac92`):
it wrote `KCP_SIGNING_KEY` raw, but the secret became a base64-encoded PEM after a 2026-05-07
rotation, so every run failed with `DECODER routines::unsupported`. If you ever see that error
mentioned in history or logs elsewhere, it's this same class of bug — check whether the workflow
decodes the key before use.

The `.sig` **format itself changed** in the same cutover (`a642fa2`, "update knowledge.yaml.sig
[skip-sign]"): it used to be a JSON object —
```json
{"key_id": "cantara-repos-2026", "algorithm": "EdDSA", "public_key": "...", "signature": "..."}
```
— and is now a bare base64 signature string (what's committed today in `knowledge.yaml.sig`).
If you find docs, tooling, or other repos' skills describing the JSON `.sig` shape, that's the
pre-2026-07-14 format; it no longer applies here. Commit messages with `[skip-sign]` in the
subject are how the org workflow avoids re-signing loops when it itself commits the updated
`.sig` — don't "fix" a `[skip-sign]` commit by stripping that tag.

Practical implication: editing `knowledge.yaml` locally and computing/trusting a local `.sig` is
pointless — the real signature only exists after a push to `main`/`master` runs the org workflow.
`signing.signature` in `knowledge.yaml` even points at the raw GitHub URL of `knowledge.yaml.sig`
on `master`, i.e. the manifest declares its own signature is whatever CI last published, not
whatever is sitting in your working tree.

## Not covered here

Whydah domain logic (admin client, user/role/application administration) is covered by
`whydah-admin-sdk-session-bootstrap-singleton`, `whydah-admin-sdk-user-role-upsert-workflow`,
`whydah-admin-sdk-command-authoring-pattern`, `whydah-admin-sdk-systest-harness`, and the
cross-repo `whydah-sdk-development` / `whydah-sts-development` / `whydah-core-backend` /
`whydah-support-services` skills. This skill is only about the meta-question of which KCP
manifest to trust and why the two in this repo disagree.
