# Cold Windows setup verification — 2026-11-30

Related: #124. Source revision `2e4b10ee618d1656317a490bb117bd459e23f35d`,
package 0.1.0. Environment: Windows build 26300, PowerShell 7.6.9,
Node 24.18.0, npm 11.16.0; official MCP SDK 1.32.2.

## Isolation and procedure

Export tracked source from Git into a new temporary folder with spaces and a
Cyrillic character. Verify that neither `.env` nor `node_modules` exists.
Create separate empty npm and Playwright browser caches, and pass their locations
through process-local environment overrides. Run the actual `npm run setup`,
without preinstalling dependencies or borrowing an existing browser installation.
Credentials are blank; existing faculty configuration and client settings are
not copied or changed. This is a fresh source export, not a fresh OS installation.

## Results

| Check | Observed result |
| --- | --- |
| Cold setup | Exit 0 in 173.4 seconds wall-clock. The script reported 172 seconds for its own setup body. |
| Dependency stage | Browser-install stage reached at 35.1 seconds. |
| Browser download/install | Local verification stage reached at 169.1 seconds, after downloading into the initially empty browser cache. |
| Launch and tool verification | Chromium launched successfully; all 29 tool schemas/annotations and installed server identity/version verified. |
| Configuration | Blank `.env` created byte-identical to `.env.example`; generated JSON parsed and entry-point path matched the fresh copy. |
| Warm rerun | Exit 0 in 18.2 seconds. A synthetic existing `.env` remained byte-identical and its sentinel password was absent from captured output. |
| Process restart/client discovery | Two separate real stdio processes, started with official SDK clients from an unrelated working directory, each discovered 29 tools and server version 0.1.0. Explicit blank credential overrides prevented faculty login. |
| Focused offline checks in fresh installation | `node --test test/setup.test.js test/protocol.test.js`: 12 passed, zero failures/skips. |

Only aggregate stage/timing/count results are published. No configuration JSON,
local paths, credentials or private course material are included. Temporary
browser/dependency downloads remain outside the repository; no cleanup of user
browser caches or settings is needed.

## Interpretation and outstanding acceptance

This completes the previously unsuccessful cold-download observation for this
revision and connection. It does not prove the cause of earlier stalls, guarantee
installation speed, test all proxies or establish behavior on a clean Windows OS.
The older November 25 record remains historical evidence, not the latest result.

The SDK client exercises real stdio initialization/discovery, not a desktop GUI
configuration import or an agent chat. Supported desktop client onboarding and
revalidation on the exact approved final v1 candidate remain outstanding.
Keep #124 open. No runtime change or release publication is part of this check.
