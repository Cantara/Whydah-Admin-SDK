# Whydah-Admin-SDK

## Purpose
Client library for Whydah administrative operations. Provides XML/JSON parsing of Whydah data structures, session management for application and user sessions, and client logic for the UserAdminService (UAS) administrative API.

## Tech Stack
- Language: Java 21
- Framework: None (pure library)
- Build: Maven
- Key dependencies: Whydah-Java-SDK, Hystrix, SLF4J

## Architecture
SDK library extending Whydah-Java-SDK with administrative capabilities. Provides session handlers for both application and user sessions, utility methods for common admin API calls, and data structure serialization. Used by applications with admin privileges to manage users, roles, and applications through the UAS API.

## Key Entry Points
- `BaseAdminWhydahServiceClient` (`src/main/java/net/whydah/sso/session/baseclasses/`) — session bootstrap/facade; the class apps construct to talk to UAS (user/role/application admin calls)
- `WhydahAdminUserSession` (`src/main/java/net/whydah/sso/session/`) — user-session lifecycle, including its background renewal scheduler
- `pom.xml` — Maven coordinates `net.whydah.sso:Whydah-Admin-SDK`; read `pom.xml` for the current version rather than hardcoding one here, it drifts

## Packaging
Pure library — no `main`, no server, no deploy target. Built as a jar (`mvn clean install`) and consumed by UAS-capable client apps that need admin-API access on top of Whydah-Java-SDK.

## Development
```bash
# Build
mvn clean install

# Test
mvn test
```

## Domain Context
Whydah IAM administration. Provides the client-side SDK for applications that need to perform user management, role assignment, and other administrative operations through the Whydah system.

## Skills
Topic-specific depth lives in `.claude/skills/` (9 repo-specific skills covering command authoring, session bootstrap, the user-session renewal scheduler, the role upsert workflow, the systest harness, SMS/Target365 integration, the environment-override gotcha, the release/dependency chain, and the KCP self-manifest drift below) plus the broader grouped skills `cantara-whydah`, `whydah-core-backend`, and `whydah-sdk-development`. Load the relevant one rather than expecting this file to carry that depth.

## Known Self-Manifest Drift
`knowledge.yaml` and `llms.txt` disagree on which KCP manifest/version is authoritative for this repo (see `.claude/skills/whydah-admin-sdk-kcp-self-manifest-drift/`), and `knowledge.yaml`'s own `version`/`updated` fields are stale relative to `pom.xml`. **Whoever bumps the version in `pom.xml` should also run the KCP re-sign path** (`knowledge.yaml` → `sign-kcp.yml`) — this is the single highest-value trap for a future editor to walk into otherwise.
