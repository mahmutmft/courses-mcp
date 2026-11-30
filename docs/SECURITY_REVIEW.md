# Independent v1 security review handoff

Status: **prepared for review; no independent review or security verdict recorded**.
Tracks [#48](https://github.com/mahmutmft/courses-mcp/issues/48). Preparation by the
implementation assistant does not satisfy reviewer independence or close the gate.

## Scope baseline

- Source to inspect: `c34fb9bd82c019a2ca53060998c9892ba0220c49` (2026-11-30).
- Package: 0.1.0, pre-v1; no release/tag was published by this preparation.
- Reviewed inventory: 29 tools in [tool-contracts.json](../test/fixtures/tool-contracts.json).
- Prerequisites #38, #41 and #44 are closed. Scope includes saved schedules,
  refresh jobs and the ICS exporter merged after the original review issue opened.
- A later implementation change requires a recorded review delta; this baseline
  is not automatically the eventual release candidate.

The reviewer must be independent of the implementation author. Record a reviewer
identity/handle, independence statement, exact inspected SHA, environment, methods,
results and residual risks. Another implementation self-check or green CI alone is
not independent approval. The maintainer has offered to review. This is not a completed review or an independence verdict; record which scoped code they authored, their actual inspected areas and any exclusions. Obtain another reviewer for self-authored areas.

## Preparation checks, not reviewer approval

On 2026-11-26 the implementation assistant ran syntax checks, the full offline
suite (277 passed, one Windows symlink test skipped for OS privilege), demo drift
checks and the 31-case synthetic retrieval benchmark. Full and production-only
npm audits reported zero vulnerabilities. Documentation was rendered and local
links/inventory references checked. No faculty requests or private data were used.
These results help reproduce the baseline; the independent reviewer must record
their own inspected scope, results and verdict below.

## Delta from the original handoff

Original handoff baseline: `6d2b2b8238399756bc49dd67058b32018060c6d4`.
The current scope above includes the following implementation delta; inspect the
whole baseline too if no independent review of it exists:

- `scripts/setup.js`: bounded child-process timeouts, safe stage-specific errors,
  full tool-contract/server identity verification and temporary browser startup.
- `src/timetables.js`: bounded roster-header recognition and deliberate exclusion.
- `src/weekly-evidence.js`: fixed unsupported-source warnings propagated to callers.
- Added setup, calendar failure/recovery, quiz display-date and roster regression
  coverage, plus compatibility evidence. Dependency manifests/lockfile, public tool
  schemas and CI definitions did not change between these two scope revisions.

Compare locally with `git diff 6d2b2b8 c34fb9b -- src scripts test package.json package-lock.json .github`.
On 2026-11-30 full and production-only npm audits again reported zero findings.
Those audits are preparation evidence, not the maintainer's independent result.

## Maintainer review worksheet

Use the matrix below as a source-review checklist, not a quiz answered by the
implementation assistant. Check only areas actually inspected. If you cannot
explain how a boundary is enforced, mark it unreviewed and ask for help; do not
replace review with a green test result.

- [ ] Record your handle, exact inspected SHA, environment and whether you authored
  any scoped implementation. Identify another reviewer for those areas.
- [ ] Trace one tool from validated inputs through current enrollment, discovered
  module ownership, allowed GET target and safe output. Check a denial path too.
- [ ] Inspect CAS form/action restrictions and ensure no credentials/raw errors
  can reach logs or public responses. Verify no automatic credential retry.
- [ ] Trace account-scoped local read/write/delete paths, file/lock checks and
  expired/revoked-access behavior. Record Windows ACL and symlink test limits.
- [ ] Review untrusted HTML/PDF handling, redirects, question/grade/form exclusions,
  resource limits and the model-provider boundary.
- [ ] Review the seven local-write tools, opted-in search cache behavior and ICS
  export selection/injection/DST guards. Confirm course text cannot authorize writes.
- [ ] Run the commands below yourself; record failures/skips and inspect relevant
  source/tests rather than copying the assistant's results.
- [ ] Record findings with severity and scope. Missing evidence is an exclusion,
  not proof of safety. Unresolved material risks block release.
- [ ] Complete the outcome record with your actual judgment and date. This does
  not itself authorize publication of a version/tag.

## Safe starting procedure

Use a separate checkout/fork at the scoped revision and Node.js 24+. Do not copy a
student's .env, browser session, cookies, private cache or course files. Offline
fixtures need no faculty account. Do not run doctor or live tools for this review
without separate authorization; no production stress/destructive testing is needed.

```powershell
git rev-parse HEAD
node --version
npm --version
npm ci
npm run check
npm test
npm run demo:check
npm run benchmark:retrieval
npm audit
npm audit --omit=dev
git diff --check
```

Inspect the source as well as executing commands. Record failures/skips and the
audit date; zero reported dependency vulnerabilities is not a security verdict.
The independent ical.js parser is a devDependency; production dependency auditing
does not replace the full audit or review of test/build tooling.

## Review matrix

The listed tests are starting evidence, not proof that the boundary is complete.

| Boundary | Source | Questions and starting tests |
| --- | --- | --- |
| CAS, credentials and session lifetime | [moodle.js](../src/moodle.js), [login.js](../src/login.js), [config.js](../src/config.js) | Verify allowed login origins/form actions, no repeated credential submission, challenge handling, in-memory session cleanup and safe errors. Inspect account-change/restart assumptions rather than trusting a cache namespace as identity proof. [login.test.js](../test/login.test.js), [moodle.test.js](../test/moodle.test.js) |
| Enrollment/module ownership and redirects | [sections.js](../src/sections.js), [resources.js](../src/resources.js), [pdf-resource.js](../src/pdf-resource.js), [folders.js](../src/folders.js) | Trace current access checks for every tool, including after multi-step reads. Try synthetic foreign-origin/action redirects, wrong course/module identity, stale discovered links and revoked access. [sections](../test/sections.test.js), [resources](../test/resources.test.js), [folders](../test/folders.test.js) tests |
| Private file boundaries | [preferences.js](../src/preferences.js), [lab-terms.js](../src/lab-terms.js), [course-cache.js](../src/course-cache.js) | Inspect root/account/path derivation, account isolation, schema/size limits, symlink/junction behavior, check/use races, file modes and actual Windows ACL assumptions. Verify malformed-file cleanup, locks and interrupted writers. [preferences](../test/preferences.test.js), [lab terms](../test/lab-terms.test.js), [cache](../test/course-cache.test.js) tests |
| Durable evidence and refresh | [saved-lab-schedules.js](../src/saved-lab-schedules.js), [refresh-jobs.js](../src/refresh-jobs.js), [moodle.js](../src/moodle.js) | Review every read/write/inspect/delete access path, TTL/future-clock handling, changed settings, final revocation and snapshots replaced mid-request. [saved schedules](../test/saved-lab-schedules.test.js), [refresh jobs](../test/refresh-jobs.test.js), [indexes](../test/course-index.test.js) tests |
| Untrusted text, privacy and model boundary | [server.js](../src/server.js), [content.js](../src/content.js), [forums.js](../src/forums.js), [assignments.js](../src/assignments.js) | Verify source content cannot select actions or grant permission for local writes. Inspect exclusions for forms, profiles, grades, attempts and attachments; errors must not reflect raw secrets. Returned content reaches the configured model provider. [trust evidence](../test/trust-evidence.test.js), [student workflows](../test/student-workflows.test.js), [forums](../test/forums.test.js), [assignments](../test/assignments.test.js) tests |
| Resource/cancellation bounds | [PDF worker](../src/pdf-worker.js), [pdf.js](../src/pdf.js), [tool-results.js](../src/tool-results.js), [moodle.js](../src/moodle.js) | Review time/page/byte/output/queue limits, cancellation, failed-operation recovery and response disposal. Understand buffering/native-memory limits. [PDF](../test/pdf.test.js), [output limits](../test/tool-results.test.js), [protocol](../test/protocol.test.js), [Moodle queue](../test/moodle.test.js) tests |
| Calendar export | [lab-calendar.js](../src/lab-calendar.js), [lab-ics.js](../src/lab-ics.js) | Trace reviewed-ID selection through fresh authorization, unknown/conflict exclusions, URL/TEXT injection, UTC/DST handling, output bounds and no filesystem/calendar writes. [calendar](../test/lab-calendar.test.js), [ICS](../test/lab-ics.test.js) tests and independent parser checks |
| Supply chain and CI | [package-lock.json](../package-lock.json), [workflows](../.github/workflows/ci.yml), [secret scan](../.github/workflows/security.yml), [static analysis](../.github/workflows/semgrep.yml) | Inspect runtime/dev dependencies and install scripts, workflow permissions/triggers, external action references and what scanners actually cover. Investigate material findings; do not equate absent findings with complete coverage. |

Seven tools are explicitly annotated local writes: set_lab_preference,
set_lab_term_preference, save_lab_schedule, clear_saved_lab_schedule,
clear_course_cache, start_course_refresh and advance_course_refresh. Inspect the
actual behavior of every tool too: opted-in search can update/invalidate its local
index during a read-oriented workflow. An annotation is a hint, not an enforcement
or permission boundary. New tools must be included in the review delta.

## Limits and unresolved release evidence

- Playwright may buffer a response before the documented byte checks. PDF worker
  V8 heap limits do not cap all native/external memory and are not an OS sandbox.
  See [reader budgets](READER_BUDGETS.md) and [limits audit](LIMITS_AUDIT.md).
- Local app-data storage is not encrypted. Verify platform permissions, concurrent
  local-user threat assumptions, retention/deletion and backup/cloud-sync risks.
  Git ignore does not prevent synchronizing .env. See [cache lifecycle](COURSE_CACHE.md).
- Untrusted-content guidance cannot guarantee how an external assistant behaves.
  Neither passing parser tests nor authored demo answers establish model robustness.
  See [evidence/privacy](TRUST_AND_PRIVACY.md).
- Live compatibility evidence now includes a successful quiz display-date comparison (#90), calendar adapter check and cold Windows setup. See [student workflows](STUDENT_WORKFLOWS.md) and [cold setup record](SETUP_VERIFICATION_2026_11_30.md). The user-reported desktop restart also exposed 29 tools and a successful enrollment read in the active chat. These limited checks are not security approval or final-candidate certification; #124/#125 still track the remaining gates.
- No private disclosure endpoint has been verified by this preparation. Confirm a
  working private reporting channel with the maintainer before exchanging sensitive
  findings. Do not publish an exploit or private data just because no channel is set.

This list is a set of review questions/known limits, not a claim that a particular
race, account switch or exploit has been demonstrated. Distinguish confirmed defects
from untested hypotheses and decide whether residual risks block the scoped release.

## Reviewer outcome record

Complete this only after the independent work; do not pre-check approval boxes.

```text
Reviewer identity/handle:
Independence from the scoped implementation:
Inspected commit SHA and any delta:
OS / Node / client versions:
Source areas inspected; exclusions:
Commands/tests run, results and skips:
Dependency audit date and findings/disposition:
Confirmed findings: severity, affected path/line, safe reproduction, remediation issue
Untested hypotheses and residual risks:
Verdict: incomplete / changes required / review completed with stated limits
Release-blocking findings resolved or explicitly addressed by the maintainer:
Review evidence link and date:
```

Record public summaries only with synthetic reproduction data. Keep sensitive
details in the verified private channel. Focused remediation PRs need regression
tests and review; refresh this record when the implementation changes. The maintainer has already closed #48 without a recorded verdict. Issue closure
does not satisfy the gate: record reviewer evidence and disposition of material
risks before marking the roadmap security review complete. Final version/tag approval remains the separate
[release procedure](RELEASING.md).
