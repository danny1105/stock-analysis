# NSE Technical Analysis App (Go, local-first) - Epic and Backlog

**v1.0 — Approved Planning Baseline**
**Document status: APPROVED PLANNING BASELINE (owner acceptance recorded 2026-12-04; promoted from the v0.3 Final Review Candidate after the final deterministic checks).** This is the planning source of truth. **Acceptance of the baseline does NOT authorize any individual story**: every story keeps its own status and needs its own owner approval/authorization (section 1). The only story authorized to execute next is E00-S06. No implementation, scaffolding, CI, or architecture documents exist or may be created until the relevant story is approved/authorized.
Version: 1.0 (accepted 2026-12-04; content identical to v0.3 apart from the acceptance record below).

## OWNER ACCEPTANCE RECORD (2026-12-04)
- The owner accepted v0.3 as the final planning baseline, now `v1.0 — Approved Planning Baseline`; M0-M4 = v1, M5 = post-v1.
- All six proposed acceptance-criteria narrowings from the v0.3 report are ACCEPTED (list in the v0.3 change log below), as is the promotion of the rolling 52-week high/low into v1 (E08-S09).
- E00-S02 is CLOSED (Done) on the previously verified personal repository configuration and owner confirmation. E00-S04 stays Done. E00-S01 is CLOSED on this recorded owner decision (its in-repository record is carried by E00-S06 criterion 4). E00-S03 is accepted by the owner and closes when the baseline PRs of E00-S06 merge (it depends on E00-S06).
- **E00-S06 (repository bootstrap) is AUTHORIZED as the next execution story**, executed incrementally. The initial commit and the push are executed by the owner; agents prepare the exact commands only.
- Server-side enforcement: if the hosting plan or repository visibility cannot provide mandatory server-side enforcement, the exact limitation is reported, all local identity guards stay, deterministic local validation scripts and any available CI checks are used, the owner verifies every PR before merging manually, advisory checks are never described as mandatory, and no subscription is purchased and no visibility changed without explicit owner approval.
- Dependency/PR-size conflicts: if a required dependency cannot be introduced through compliant, coherent PRs (generated files and lockfiles count), the affected story stops, the dependency and actual changed-line count are reported with alternatives and trade-offs, and the owner decides. No manipulation of generated files, omitted lockfiles, artificial splitting or unauthorized exceptions.

## APPROVED OWNER DECISIONS (2026-12-04) - no longer open questions
| Area | Approved decision |
|---|---|
| Product scope | M0-M4 constitute v1. M5 is post-v1. Milestones M0-M5 retained; no additional milestones |
| PR size | Hard cap 400 changed lines = additions + deletions. All changed lines count, including generated files, lockfiles, fixtures and documentation. No exclusions |
| Binary files | Prohibited unless explicitly approved by the owner; any approval must include an agreed counting policy before the file is introduced |
| Renames | Count content changes only; pure renames count as zero |
| Architecture | Light / Standard / Deep tiers accepted. Individual reviews only; no batch architecture approvals |
| Data sources | Small, compliant sample requests permitted. Reject sources that prohibit the intended usage |
| Storage | Benchmark SQLite and DuckDB. CGO permitted but not mandatory |
| Price adjustment | Split/bonus-adjusted series by default; original raw prices always preserved; dividends not in the default technical series |
| Universe | NSE EQ equities initially; other instrument classes deferred |
| Licence | Private project; public licensing decision deferred |
| Data quality | Refuse analysis on UNTRUSTED data; explicitly label DEGRADED results |
| 52-week high/low | Promoted into v1 (M2) |
| Merges / force pushes | Manual owner-controlled merges only; force pushes prohibited |
| Git identity | Approved personal repository and identity only |

## CHANGE LOG v0.2 -> v0.3 (this revision only)
1. **Repository privacy:** all non-generic identity references (usernames, email addresses, domains, repository names, filesystem paths, local-configuration details and background on why the guards exist) removed from this document; generic terms used instead (approved personal identity, unapproved identity, repository-local identity allowlist, approved repository destination). Concrete values live only in owner-controlled local configuration and CI policy, never in version-controlled documents. Installed hooks were not touched.
2. **Governance state reconciled** (section 3): identity guards installed, E00-S04 Done, 55 isolated tests accepted, live SSH verification reported successful by the owner, README title stub accepted, force pushes prohibited, hooks remain bypassable and do not survive re-cloning, E00-S05 stays proposed, CI identity enforcement mandatory. Stale "not installed / verification pending" text removed.
3. **Bootstrap** (section 2.1, new story E00-S06): minimal procedure for the initial commit, base branch and baseline PRs without any general exemption to the 400-line cap.
4. **PR/CI** (section 2, E03): approved counting rules; E03-S02 rewritten; E03-S05 uses an owner-controlled identity policy that untrusted PRs cannot weaken, PR-commit validation separated from tag validation (new E03-S06); E03-S04 verifies GitHub plan/visibility support for required checks and branch protection and reports limits rather than claiming advisory checks are mandatory.
5. **Storage and revisions** (AR3, AR12, E04, E01-S08, E05-S09): immutable observations, corrections as new revisions, idempotent ingestion, current-revision selection, four time dimensions, reproducible dataset versioning; only SQLite and DuckDB benchmarked.
6. **Adjustment policy** (E05): split/bonus default, dividends excluded, no price-return/total-return confusion, rights/mergers/demergers flagged or excluded, evidence-gated confirmation preserved, adjusted returns need not be continuous across action dates.
7. **Data-quality semantics** (section 10, E07, E10, E11, E13, E16): TRUSTED / DEGRADED / UNTRUSTED defined once and applied consistently; thresholds deliberately not invented here (decided in E07-S01 and feasibility work).
8. **Look-ahead** (signal lifecycle in section 10, E09, E12, E05): formation / earliest-detection / confirmation / invalidation / outcome-evaluation times separated; E09-S08 corrected; detection scores immutable; truncation-invariance retained.
9. **52-week high/low** promoted into E08 and M2 (new E08-S09, no new epic); D-11 narrowed to relative strength and index series.
10. **Simplifications:** E01 early termination, E02-S05, E04-S02, E04-S06, E06-S03, E13, E14 criteria simplified without removing required capabilities (see list below).
11. **Local browser security:** v1 binds 127.0.0.1 only, no external binding option (AR13, E16-S03).
12. **Technology defaults** recorded as PROPOSED preferences (section 10), not final architecture decisions.
13. **Definition of Done** distinguishes administrative, research, architecture and implementation stories with explicit N/A explanations.
14. **Questions** reduced to the genuinely open items (section 16).

**Story additions:** E00-S06 (repository bootstrap and baseline introduction), E03-S06 (annotated-tag identity validation on tag events), E08-S09 (rolling 52-week high/low). **New deferred items:** D-15 (dividend-adjusted / total-return series), D-16 (other instrument classes), D-17 (shell completion and presentation polish). **Removals:** none.
**Dependency changes:** E00-S01 no longer re-asks approved items; E00-S03 -> E00-S06; E00-S06 -> E00-S01, E00-S04; E02-S03 += E00-S06; E01-S09 -> E01-S02, E01-S07 only (E01-S03..S06 are conditional spikes with early termination; nothing depends on them); E03-S06 -> E03-S01, E03-S05; E08-S08 += E08-S09; E10-S05 += E08-S09; E13-S05 += E08-S09; new implicit gate G-BOOT (section 1, rule 11).
**Acceptance-criteria narrowings and deferrals - ACCEPTED by the owner 2026-12-04 (no required story is removed):**
- E13-S07: shell completion moved to deferred D-17; CSV output narrowed to tabular outputs (bars export, scan/rank results); text and JSON for all commands.
- E04-S06: nonessential operational tooling deferred; essentials (location, single-writer lock, safe access, integrity check, documented safe-copy backup with a round-trip test) kept.
- E06-S03: circuit breaker and adaptive resilience made conditional on evidenced provider behaviour; timeouts, compliant rate limiting, cancellation and bounded retries are required.
- E01-S03..S06: conditional spikes, may be recorded "Not executed (early termination accepted by owner)".
- E14-S03/S04: no metrics framework or separate audit infrastructure; run history still records dataset hash and config hash.
- E02-S05: standard Go testing facilities preferred; custom test infrastructure only with justification.

**Post-v1.0 owner-approved amendments**
- **2026-12-08 - recurring-cost policy (separately authorized governance change):** mandatory recurring market-data subscription costs remain zero. Upstox brokerage account maintenance charges up to INR 354 annually, inclusive of applicable taxes, are permitted. The exception applies exclusively to Upstox account maintenance; all other mandatory recurring charges remain prohibited; a charge above the allowance needs separate owner approval; the exception does not establish Upstox's viability or approve it as the primary provider. Updated: objective O4 and the constraints in section 9 of this file, and disqualifier D2 in `docs/research/data-source-evaluation-template.md` (template revision 1.1). No other disqualifier, scoring rule, threshold, evidence requirement or dependency changed.

## Appendix reference
History of v0.1 -> v0.2 (including the old-to-new ID mapping) is retained in Appendix A at the end of this file.

---

## 1. Governance (binding on all agents and contributors)
1. This file is the approved planning baseline (v1.0, accepted 2026-12-04) and the planning source of truth. Baseline acceptance does not authorize any individual story: the owner must give explicit written approval/authorization per story before any work on it. Silence, lack of objection, or elapsed time is NOT approval.
2. Agents must NOT: start implementation without approval; treat silence as approval; introduce functionality not in an approved story; modify approved acceptance criteria without owner approval; skip architecture approval gates; auto-proceed to the next story after finishing one.
3. Approval is per story (status moves to "Approved" or, for architecture stories, "Authorized" only by owner statement recorded in the story's row and change log). Only the owner changes statuses to Approved/Authorized/Accepted/Done (or an owner-approved reviewer for Done on non-architecture stories).
4. Scope changes, new stories, re-sizing, splitting, or dependency changes are proposed to the owner and recorded in the change log; they take effect only after owner approval.
5. **Architecture gates - two distinct owner decisions.** (a) AUTHORIZATION: the owner authorizes an architecture story to be executed (status `Authorized`); until then no architecture document is written. (b) ACCEPTANCE: after the document exists and is reviewed, the owner explicitly accepts it (status `Accepted`, recorded in the story row), and the story is then completed (`Done`, DoD met). Authorization is not acceptance; accepting one document does not authorize or accept another. **Each architecture document is reviewed and accepted individually; batch architecture approvals are not allowed (APPROVED).** Gate **G-ARCH(Exx)**: every non-architecture story in Exx, and every story listing Exx-S01 as a dependency, implicitly depends on Exx-S01 being Accepted AND Done, in addition to its listed dependencies. Every epic that needs architecture has an architecture design story as its FIRST story (`Ex-S01`). Documentation depth is tiered (Light/Standard/Deep, section 10; APPROVED). Architecture docs live under `docs/architecture/` (NOT created now).
6. Agents verify the approved identity and destination before any push/pull/fetch/gh call (section 3) and never push, merge, comment, approve, or review on the owner's behalf unless asked for that exact action. Drafts go to a file with the command for the owner to run. **Merges are manual and owner-controlled (APPROVED); agents never merge. Force pushes are prohibited (APPROVED).**
7. Deferred stories (register in E17) stay untouched until the owner activates them. No required (non-deferred) story may depend on a deferred or optional story. Nothing depends on the conditional spikes E01-S03..S06.
8. Milestone rule: a story may depend only on stories in the same or an earlier milestone (section 12).
9. **Mandatory CI identity enforcement:** E03-S05 (author and committer metadata and identity-bearing trailers of every PR commit, against an owner-controlled identity policy) is a mandatory governance requirement, enforced by the Definition of Done (section 4) and the M0 exit criteria. Annotated tags are validated locally by pre-push and, once any tag is to be pushed, by E03-S06. Never bypass hooks, never change the hooks path, never modify global or corporate git configuration.
10. Gate **G-CI**: once the repo skeleton exists, no implementation story outside E00-E03 may start before E03-S02 (PR-size check) and E03-S05 (identity check) are Done. Architecture documents and research deliverables are not implementation stories; they proceed under the manual PR-size procedure (section 2) and the DoD identity review until the checks exist. Until E03-S02 is Done, PR size is verified manually.
11. Gate **G-BOOT**: no story that produces a PR (every story except the administrative owner actions E00-S01, E00-S02, E00-S04 and E00-S06 itself) starts before E00-S06 (repository bootstrap, section 2.1) is Done.
12. Where build, lint, code tests or PR references are genuinely inapplicable to a story type, the story records an explicit N/A with a reason (section 4); artificial work is never added to satisfy a checklist, and no test, security control, data-correctness or reproducibility requirement may be dropped silently.

## 2. PR policy (APPROVED 2026-12-04; automated enforcement implemented by E03-S02)
- **Hard cap: 400 changed lines per PR; changed = additions + deletions.** Everything counts: production code, tests, documentation, configuration, refactors, fixtures, generated files and lockfiles. **No exclusions** (APPROVED). A future exclusion needs an owner-approved project-wide policy change recorded here.
- **Binary files are prohibited** unless the owner explicitly approves them; any approval must include an agreed counting policy before the file is introduced.
- **Renames:** content changes only; a pure rename counts as zero changed lines; edits within a renamed file count as edited lines. **Whitespace changes count** (no `-w`).
- One PR relates to exactly one approved story (story ID in title and body). A story may span multiple PRs; each PR is independently reviewable, builds, passes tests/lint where applicable, and leaves the repo valid. Tests and docs are never dropped to fit; the work is split instead. Architecture documents are split into as many PRs as needed.
- **Prohibited:** exclusions, artificial file splitting, minification or any technique intended to circumvent the cap. Suspicious patterns (whitespace-only or line-ending rewrites, mass moves, minified/very-long-line files, stacked PRs splitting one logical change to evade review) are flagged for owner review.
- **Manual verification procedure (in force until E03-S02 is Done; a cross-check afterwards):** from the PR branch run `git diff -M --numstat <target>...HEAD | awk '{a+=$1; d+=$2} END {print a, d, a+d}'` (three-dot = against the merge-base, never the target tip). A `-` in numstat output means a binary file (not allowed without owner approval). The PR description records: base ref, exact command, additions, deletions, total (must be <= 400), and the story ID. The owner checks the figure before merging.
- **CI enforcement (E03-S02, immediately after the repo skeleton E02-S03):** script plus status check with an auditable log of the numbers and deterministic tests for every counting rule.
- **Server-side enforcement limits:** whether required status checks and branch protection are available depends on the hosting plan and repository visibility. This is ASSUMPTION - verified in E03-S04. If unavailable, the limitation is reported and an owner-controlled alternative is proposed (for example an owner-run pre-merge verification script with recorded output, or an owner decision on plan/visibility). Advisory checks are never described as mandatory enforcement.

### 2.1 Repository bootstrap procedure (story E00-S06; AUTHORIZED 2026-12-04; executed incrementally; the initial commit and push are owner-executed; agents prepare commands only)
The repository has no initial commit. A PR needs an existing base branch, and `epic.md` exceeds 400 lines, so the baseline cannot arrive as one ordinary PR. This procedure resolves that without any general exemption: the 400-line cap, the approved-identity checks and manual owner control apply to every step.
1. **Authorization.** The owner authorized E00-S06 on 2026-12-04. The initial commit and the push are run by the owner; agents prepare the exact commands, verify the guards beforehand, and never push. Baseline PRs are prepared only after the owner confirms the initial push, and are never created or merged automatically.
2. **Preconditions (read-only).** Local identity protection active and its offline check passing; remote equals the approved destination; no commits exist; only the accepted README title stub is to be committed first; local tool directories and planning drafts stay unstaged.
3. **Initial bootstrap commit (the only change not delivered by a PR).** It creates the base branch `main` and contains only `README.md` (one added line, far below the cap). It is made with the approved identity and the local hooks active. It is a bootstrap action, not normal delivery, and it sets no precedent for other direct commits.
4. **Publish the base branch.** The owner runs the push; the pre-push guard verifies identity, destination and SSH authentication. No force push.
5. **Server-side settings.** Per E03-S04: default branch `main` and whatever protection the plan allows. Until E03-S02 exists there is no automated size check; manual verification (section 2) applies and merges stay manual.
6. **Baseline PRs.** `epic.md` is introduced through K coherent documentation PRs, each <= 400 changed lines (measured with the manual procedure, recorded in the PR), each a complete section group that is independently reviewable, each referencing E00-S06. Until the last part merges, `epic.md` begins with the marker `BASELINE PART k OF K - INCOMPLETE` (docs-only, so the repository stays valid). Proposed split, based on the current line counts (to be re-measured before use):
   - Part 1 of 2: current lines 1-366 (~366 lines): OWNER ACCEPTANCE RECORD (2026-12-04) ... E05 Universe, calendar, corporate actions (M1 co
   - Part 2 of 2: current lines 367-620 (~254 lines): E06 Ingestion and the primary provider (M1; ONE  ... Appendix A. History: v0.1 -> v0.2 change summary
7. **Close-out.** The final part removes the marker and records the owner's baseline acceptance statement. E00-S01 and E00-S06 then close.
8. **Normal delivery begins.** Next come E02-S03 (skeleton) and, immediately after, E03-S02 (PR-size check); from then on every change is a PR under G-CI. Until E03-S05 exists, author/committer identities are reviewed manually (section 4, DoD).

## 3. Git identity and repository destination (approved personal identity only)
- All git and GitHub operations for this project use ONLY the owner's approved personal identity and the approved repository destination. Any other identity or destination is **unapproved** and must never be used. The concrete identity values, destination and deny patterns are held in owner-controlled local configuration (hooks) and in the owner-controlled CI policy; they are deliberately NOT recorded in version-controlled documents. Tests use synthetic identities only; logs, documentation and fixtures never expose local configuration.
- **Pre-operation verification (agents, in order):** (a) the repository-local author and committer identities (including environment overrides) match the repository-local identity allowlist; (b) the remote destination (fetch and push) is exactly the approved destination, with no extra remotes, push-URL overrides or rewrites; (c) personal SSH authentication is verified before remote git operations (the expected authenticated username is validated, not just the exit code); (d) the active GitHub CLI account is the approved one before any `gh`/API call. Any mismatch => STOP and report; never auto-switch accounts; never modify global or corporate git configuration; never bypass hooks or redirect the hooks path.
- **Installed repository-local guards (pre-commit, commit-msg, pre-push; one shared guard script), fail closed:** author and committer must equal the approved identity exactly (environment overrides and `--author` included); the remote must be exactly the approved SSH destination (no HTTPS, extra remotes, push-URL overrides or rewrites); identity-bearing trailers (`Co-authored-by`, `Signed-off-by`, `Reviewed-by`, ...) must not name an unapproved identity and `Signed-off-by` must be the approved identity (ordinary prose is not rejected); pre-push scans every pushed commit's author, committer and trailers plus annotated-tag taggers (initial push, new and existing branches, multiple refs, tags), blocks force/non-fast-forward updates and unsupported ref namespaces, allows deletions, and validates SSH authentication by the expected username greeting; ambiguity, an unexpected destination, or an SSH failure or timeout all block.
- **Accepted current state (owner-confirmed 2026-12-04):** repository-local identity protection is installed; E00-S04 is Done; the 55 isolated tests are accepted; live SSH verification is recorded as successful per the owner's confirmation; the README title stub is accepted; force pushes are prohibited; E00-S05 remains a proposed implementation story until individually authorized; CI identity enforcement remains mandatory. The repository has no commits yet.
- **Known limits:** local hooks live in `.git/` so they do **not survive re-cloning** and can be bypassed (`--no-verify`, redirected hooks path, deleted hooks) - hence the mandatory server-side check E03-S05, the offline `check` routine, and the standing rules never to bypass them; the SSH probe trusts the `ssh` found on `PATH`; protection relies on the repository-local override plus the guards, not on editing any global configuration.
- **Identity-validation requirements for E00-S05, E03-S05 and E03-S06:** a generic, configurable mechanism (identity allowlist, approved destination, deny patterns) with no hardcoded corporate identifiers. The CI policy is owner-controlled: it is read from a source that untrusted PR changes cannot weaken or replace (for example repository-level settings or a file read from the protected base ref, never from the PR head), and a PR that modifies the policy source fails the check. Synthetic identities in all tests.
- **`README.md`:** the title-only stub is accepted and retained. Any further README content needs an approved story.

## 4. Story completion definition and status workflow
**Non-architecture stories:** `Draft - Not Approved` -> `Approved (owner)` -> `In Progress` -> `In Review` -> `Merged` -> `Done`.
**Architecture stories (two owner gates):** `Draft - Not Approved` -> `Authorized` -> `In Progress` -> `In Review` -> `Accepted` (owner explicitly accepts the document) -> `Done`. Dependents may start only when the architecture story is `Accepted` AND `Done`.
Also `Blocked`, `Rejected`, `Deferred` (register E17), and `Not executed (early termination accepted by owner)` for conditional spikes. Only the owner moves a story to Approved/Authorized/Accepted; only the owner (or an owner-approved reviewer, never for architecture acceptance) moves it to Done. Every story other than those explicitly decided in the owner acceptance record, the change log or section 3 stays `Draft - Not Approved`.
**Definition of Done - common to all types:** (1) all acceptance criteria satisfied; (2) owner approvals and evidence recorded; (3) for any PR: size verified <= 400 changed lines (manual procedure until E03-S02 is Done, then the CI check), no exclusions; PR references recorded in the story's PRs column; merge performed manually by the owner; (4) approved-identity compliance: local guards, and the CI identity check (E03-S05) on every PR commit once it exists (before that, manual `git log --format='%an <%ae> | %cn <%ce>'` review); (5) where a criterion below is genuinely inapplicable, the story records an explicit **N/A with a reason** instead of artificial work.
**Type-specific criteria.** (A) *Administrative owner action:* the owner decision/evidence is recorded; build, lint and code tests are N/A. (R) *Research deliverable (spikes):* findings note with sources, retrieval dates, quoted terms and a GO/NO-GO recommendation, accepted by the owner; build/tests N/A unless code was written (then (I) applies to that code). (D) *Architecture document:* Authorization before writing, individual owner Acceptance of the document, consistent with the tier; code tests N/A. (I) *Implementation story:* relevant tests pass (no live network), build and static analysis pass, code review complete, docs updated, data-quality status propagation demonstrated where the story touches analytics, and the score-is-not-a-probability rule honoured where it touches scores.
**PR refs:** record as `#<n> (approved repository)` in each story's PRs column; "-" until a PR exists.

## 5. Product objectives
- O1 Actively discover interesting technical setups across the NSE equity universe (scanner).
- O2 Analyse individual stocks with deterministic indicators and chart patterns.
- O3 Rank opportunities and explain evidence and risks (non-advice).
- O4 Local-first, zero mandatory recurring market-data subscription cost (one narrow owner-approved exception: see section 9), free data sources only, single Go binary, runs comfortably on 16 GB RAM.
- O5 Modular, extensible, testable; CLI and a basic local browser chart viewer first (M1), advanced scanner dashboard later (M5, post-v1).
- O6 Trustworthy data: provenance, adjustment correctness, quality checks, survivorship awareness.

## 6. Functional requirements
FR1 maintain NSE instrument universe, symbol history, listing status, trading calendar. FR2 ingest historical EOD OHLCV from exactly ONE primary provider (chosen via spike) behind a provider interface, with provenance and caching; validate and quarantine on ingest. FR3 store raw (unadjusted) observations permanently and immutably (corrections are new revisions) and corporate actions with status/evidence; derive the default split/bonus-adjusted series only from CONFIRMED actions; dividends are not in the default technical series. FR4 data-quality validation, quarantine, and a TRUSTED/DEGRADED/UNTRUSTED status (semantics in section 10) propagated to every output; UNTRUSTED data is refused for technical analysis, DEGRADED results are labelled. FR5 core indicators (SMA, EMA, RSI, MACD, ATR, ADX, Bollinger Bands, relative volume, OBV, rolling 52-week high/low with distances). FR6 price structure (support/resistance, breakouts/breakdowns) and core patterns (double top/bottom, triangles, flags, common candlesticks) with parameterised definitions and a pattern quality (evidence) score. FR7 universe scanner with Go-coded or simple typed scan definitions (extension point for a later rule language). FR8 ranking with explainable evidence, risks, liquidity and ATR-based reference levels. FR9 CLI with text/JSON/CSV output, universe/data/bars/analyze/scan/rank/explain commands and meaningful exit codes. FR10 export/reporting. FR11 (M5) scheduling guidance. FR12 run history/audit with dataset version/hash. FR13 configuration. FR14 basic localhost browser chart viewer (candlestick + volume, M1; overlays M2); advanced dashboard M5. FR15 disclaimer/non-advice on every analytical output. FR16 basic historical signal-outcome validation (fixed-horizon forward returns, look-ahead-safe, M4). FR17 watchlists and alerts (M5).
## 7. Non-functional requirements
NFR1 determinism and reproducibility (same raw data + same confirmed actions + same config + same code version => identical outputs; stable tie-breaks; no wall-clock or randomness in analytics; dataset version/hash recorded per analysis run). NFR2 no look-ahead bias in patterns/scans/validation (truncation-invariance tests). NFR3 numeric correctness vs reference values. NFR4 universe scan within a memory budget (target <=2 GB working set; hard ceiling well under 16 GB) and time budget (target set in E10-S01; ASSUMPTION - requires measurement in E10-S07). NFR5 no live network in CI/tests. NFR6 offline operation after data is fetched. NFR7 security: no secrets in repo, localhost-only binding, dependency vetting. NFR8 observability: structured logs, run summaries. NFR9 portability: M1-M3 need only a locally built binary for the developer's own machine; macOS/Linux packaging deferred (D-05); Windows not targeted. NFR10 licence compliance of dependencies and data. NFR11 IST time handling correct (Asia/Kolkata, no DST). NFR12 PR size <=400 changed lines. NFR13 stale, incomplete or quarantined data never silently yields trusted results. NFR14 the local browser application binds 127.0.0.1 only.
## 8. Scope
**v1 scope (APPROVED): M0..M4.** M5 (operational maturity, watchlists, alerts, advanced dashboard, scheduling) is post-v1. **Out of scope:** full strategy backtesting (D-06), live/intraday data (D-07), optional AI (D-08), order placement/brokerage, investment advice, derivatives signals, instruments other than NSE EQ equities (D-16), dividend-adjusted/total-return analysis (D-15), portfolio tracking, cloud/multi-user, paid data, mobile, Windows, fundamental analysis. All deferred items are kept in the Deferred register (E17), not deleted.
**In scope data:** EOD data, NSE EQ equities only (APPROVED), CLI, local storage engine (SQLite or DuckDB) decided in E04-S01 (AWAITING that story's acceptance).
## 9. Assumptions and constraints
- A1 Go is statically compiled and produces single binaries (**Verified**). Specific Go version: ASSUMPTION - decided in E02-S02.
- A2 A free source can supply NSE EOD history: ASSUMPTION - requires investigation (E01-S02..S06, decided E01-S09 as exactly ONE primary provider). Terms of use, rate limits, depth, adjustment handling, coverage and reliability are unknown. Candidates to investigate only: official NSE archive files (bhavcopy-style), NSE website endpoints, Yahoo-style unofficial endpoints, other free APIs/aggregators, existing Go libraries.
- A3 Verified corporate-action and symbol-change evidence is available for free: ASSUMPTION - requires investigation (E01-S07). If unavailable, price/volume discontinuities are only FLAGGED for review; actions are CONFIRMED solely by a cited source record or an owner override with provenance. Automatic inference of confirmed actions is never allowed (risk R2, R14).
- A4 SQLite vs DuckDB (CGO permitted, not mandatory): ASSUMPTION - benchmark in E01-S08, decided in E04-S01; other candidates need concrete justification and owner approval.
- A5 Index/benchmark series: ASSUMPTION - E01-S07; needed only by deferred relative-strength work (D-11); the 52-week high/low uses the instrument's own series.
- A6 Float64 for indicator maths with integer-paise storage for prices: ASSUMPTION - decided in E02-S02 with evidence from E08 golden tests.
- A7 Third-party Go libraries are acceptable subject to licence/vetting policy: ASSUMPTION - E02-S02, E14-S06.
- Constraints: free data only; private project (public licensing deferred); no Redis, Kafka, Kubernetes, external infrastructure, mandatory AI services or paid data without separate owner approval; local-first; zero mandatory recurring market-data subscription cost - the only recurring-charge exception (owner-approved 2026-12-08) is the Upstox account-maintenance allowance of up to INR 354 per year, inclusive of applicable taxes: it applies exclusively to Upstox account maintenance, all other mandatory recurring charges remain prohibited, any charge above the allowance needs a separate owner decision, and the exception does not establish Upstox's viability or approve it as the primary provider; no mandatory AI; independent of all other repos; owner-approved stories only. M1-M3 must not depend on a rule DSL, multiple production providers, provider failover, AI or intraday architecture, or cross-platform release automation (all in the Deferred register; extension-point interfaces are recorded in AR5/AR2).

## 10. Architecture requirements (cross-cutting)
- AR1 Hexagonal/ports-and-adapters: pure analytical core (`indicators`, `patterns`, `scanner`, `ranking`) with no I/O; adapters for providers, storage, CLI, HTTP.
- AR2 Providers behind an interface; every stored datum carries provenance (source, fetch time, raw payload hash); exactly one primary provider in v1; the interface is the extension point for later providers/failover (D-02, D-03).
- AR3 Raw unadjusted observations are preserved permanently and immutably and are the source of truth; a correction is stored as a NEW revision (never an overwrite) and the current accepted revision is selected by a documented rule; ingestion of an identical observation is idempotent; the default adjusted series is split/bonus-adjusted and derived only from CONFIRMED corporate actions (dividends excluded; price returns are never presented as total returns); adjustment provenance (action, source/evidence, factor, time, algorithm version) is stored; outputs are reproducible and record dataset version/hash.
- AR4 Analytics are pure functions over immutable series; deterministic; context-cancellable; bounded concurrency.
- AR5 Scans are Go-coded or simple typed config; indicators/patterns/scans registered via a registry; a rule-language parser is an extension point only (D-04).
- AR6 Point-in-time correctness (no look-ahead; universe as-of date; survivorship flagged; corrections and corporate-action knowledge limited to what was available at the evaluation time, or the limitation is stated).
- AR7 API-first outputs: one result model rendered by CLI formatters and the local HTTP API.
- AR8 Packages under `internal/` by default; public API surface only if owner approves.
- AR9 Every analytical output carries disclaimer, config hash, dataset version/hash, tool version and data-quality status.
- AR10 Heuristic confidence/score values are NEVER presented as probabilities of investment success: named "pattern quality score" / "evidence score", carry an explicit disclaimer, and empirical outcome statistics (E12) are shown separately with sample sizes.
- AR11 Data-quality status (TRUSTED / DEGRADED / UNTRUSTED, semantics below) is part of every analytical result and propagates to CLI, API, viewer, scanner and ranking.
- AR12 Time semantics: every observation distinguishes market observation date, source publication/availability time (where available), local ingestion time and correction/revision time.
- AR13 The local browser application binds 127.0.0.1 only (no 0.0.0.0 or external binding, no remote access, authentication service or multi-user functionality in v1).

**Data-quality status semantics (APPROVED; applied identically in requirements, architecture, stories, CLI, API, viewer and scanner).** *TRUSTED:* required quality checks passed and no known blocking issue exists; this does not guarantee investment success or absolute source accuracy. *DEGRADED:* analysis proceeds only where the available data supports the requested calculation; warnings and affected capabilities are visible; ranking and scanning explicitly account for degraded data. *UNTRUSTED:* affected technical analysis is refused; no trusted score, signal or ranking is generated; raw data and quality issues remain inspectable; missing or quarantined observations are never silently substituted. Numerical thresholds are NOT defined in this backlog; they are set by E07-S01 and feasibility evidence.

**Signal lifecycle (APPROVED).** Formation time, earliest detection time, confirmation time, subsequent invalidation time and historical outcome-evaluation time are distinct. A signal detected at time T uses only information available at or before T. Future bars never retroactively change the original detection score; a later failed breakout is recorded as a subsequent invalidation or outcome event. The same rules apply to pivot detection, pattern confirmation, corporate-action adjustment and historical signal validation. Truncation-invariance and other look-ahead tests are retained.

**Preferred technology defaults (PROPOSED preferences, not final decisions; the named story owns each decision):** Go core; storage SQLite or DuckDB by benchmark (E01-S08, E04-S01); CLI Cobra (E13-S01); HTTP Go `net/http` (E16-S01); logging Go `log/slog` (E14-S01); testing Go `testing` (E02-S05); front end lightweight TypeScript (E16-S01); charting TradingView Lightweight Charts subject to licence and dependency review (E16-S02); CI GitHub Actions (E03-S01); static analysis gofmt, go vet and golangci-lint (E02-S04); Go version = current stable at implementation time (E02-S02).

### Architecture depth tiers and AC-ARCH menu
Each architecture story states its tier and which AC-ARCH topics apply; not-applicable topics are listed as N/A with a one-line reason. **Light** = short note (~1-3 topics from 1, 4, 6, 10 plus the story's specific items; may live inside the story/PR). **Standard** = about 8-10 applicable topics. **Deep** = all applicable topics, with alternatives and failure analysis. Documents are split into as many PRs as needed so each stays <= 400 changed lines (no fixed number). Tiers are APPROVED; architecture reviews are individual (no batch approvals).
**AC-ARCH menu (not a fixed checklist):** (1) problem statement and scope; (2) functional requirements; (3) non-functional requirements; (4) proposed architecture; (5) component responsibilities; (6) interfaces and contracts; (7) data models; (8) data flows; (9) technology alternatives; (10) trade-offs and rationale; (11) concurrency and resource management; (12) failure scenarios and recovery; (13) security; (14) observability; (15) testing strategy; (16) performance expectations; (17) future extensibility; (18) unresolved questions. Plus: owner Authorization before the doc is written and explicit Acceptance after review (section 1, rule 5), recorded in the story row.

**Epics without an architecture story:** E00 (governance actions), E01 (spikes; E01-S09 is the decision record), E15 (release/docs; E15-S01 holds a short ADR-style note), E17 (Deferred register, no active stories).

## 11. Complexity scale (justification)
S = one PR, <=~200 changed lines, ~0.5-1 day, low design risk. M = 1-2 PRs each <=400 changed lines, ~2-4 days, moderate design/test effort. L = 3+ PRs (multi-PR; PR split plan given in the AC), ~1 week+, high uncertainty or breadth. Sizing is relative and revisited after each architecture approval.

---
## 12. Milestones and delivery sequence
Every story has exactly one milestone (MS column). **v1 scope = M0..M4 (APPROVED); M5 = post-v1 operational maturity.** A story may depend only on stories in the same or an earlier milestone.
| MS | Theme | User-visible outcome | Exit criteria (owner accepts the milestone) |
|---|---|---|---|
| M0 | Governance, feasibility, architecture, repository foundations, CI enforcement | A rules-enforced repository: every PR is size-checked and identity-checked; data source and storage feasibility decided | Bootstrap (E00-S06) executed on owner authorization; E01-S09 and E01-S08 decisions accepted; E02-S01 Accepted; skeleton, E03-S02 PR-size check and E03-S05 identity check live (as required checks where E03-S04 shows that is possible, otherwise the reported owner-controlled alternative) |
| M1 | Historical data ingestion, persistence, minimal CLI, basic browser candlestick viewer | `universe list`, `data update/backfill/status`, `bars show/export`; open a local candlestick + volume chart for an ingested symbol, with quality status; bad bars quarantined on ingest; corrections stored as revisions | Fixture end-to-end ingest -> store -> CLI and viewer passes; quarantine, revision and status model working; viewer binds 127.0.0.1 only (test); local binary builds; owner try-out on real data only if the provider is accepted |
| M2 | Individual stock analysis, indicators, overlays, support/resistance, data-quality reporting | `analyze <symbol>` with core indicators, rolling 52-week high/low with distances, S/R, breakouts; chart overlays; split/bonus-adjusted series from confirmed actions only; refusal on UNTRUSTED and labelling of DEGRADED data | Golden-tested core indicators incl. 52-week high/low; analysis gate verified on stale/incomplete/quarantined inputs; dataset-version reproducibility test passes; flagged discontinuities reported, never auto-confirmed |
| M3 | Concurrent market scanner, core patterns, ranking, explainability | `scan`, `rank`, `explain` over the universe with evidence score, risks, quality status; pattern markers on chart; quickstart docs | Look-ahead harness green for every detector (truncation invariance and score immutability); scan meets memory/time budget; results identical across worker counts; score-semantics guard in place |
| M4 | Basic historical signal validation | Empirical outcome statistics (fixed-horizon forward returns, sample sizes, survivorship and revision-visibility caveats) shown separately from scores | Look-ahead-safe evaluation proven; report states caveats; no strategy backtesting |
| M5 | Operational maturity, scheduling, watchlists, alerts, advanced dashboard (post-v1) | Scheduled refresh snippets, watchlists, local alerts, scanner dashboard | Separate owner go-ahead |

**Gates:** G-ARCH(Exx) (section 1 rule 5); G-CI (rule 10) - no implementation story (not architecture documents or research) outside E00-E03 starts before E03-S02 and E03-S05 are Done; G-BOOT (rule 11) - no PR-producing story starts before E00-S06 is Done; G-MS - milestone N+1 stories start only when their listed and gate dependencies are Done (the owner may also hold a milestone until its exit criteria are accepted).

### Epic dependency graph (generated from the story tables by script)
Edges are direct "Depends on" edges only (implicit G-ARCH/G-CI/G-BOOT edges are added in the verification; Done stories carry zero remaining effort). Interleaving epics are split into nodes: E00b = E00-S05; E02a = E02-S01..S03, E02b = E02-S04..S06; E03a = E03-S01..S02, E03b = E03-S03..S06; E06b = E06-S07; E07a = E07-S01, S02, S05, E07b = E07-S03, S06; E14b = E14-S05; unsplit epics use their ID. E17 (deferred register) has no edges.
| Node | Successors (nodes that depend on it) |
|---|---|
| E00 | E00b, E01, E02a, E03a |
| E00b | (no successors) |
| E01 | E04, E05, E06, E15 |
| E02a | E00b, E02b, E03a, E04, E08, E13, E14, E15, E16 |
| E02b | E03b, E04, E06, E07a, E08, E09, E13, E14 |
| E03a | E02b, E03b |
| E03b | (no successors) |
| E04 | E05, E06, E06b, E07a, E10, E13, E14, E16, E19 |
| E05 | E06, E06b, E07a, E07b, E10, E12, E13, E14, E16 |
| E06 | E06b, E07a, E14 |
| E06b | E13 |
| E07a | E06b, E07b, E13, E16 |
| E07b | E10, E13, E16 |
| E08 | E09, E10, E11, E13, E15, E16 |
| E09 | E10, E11, E12, E13, E15, E16 |
| E10 | E11, E12, E13, E18, E19 |
| E11 | E12, E13, E15, E18, E19 |
| E12 | (no successors) |
| E13 | E12, E14b, E15, E16, E19 |
| E14 | E13, E14b, E16 |
| E14b | (no successors) |
| E15 | (no successors) |
| E16 | E18 |
| E18 | (no successors) |
| E19 | (no successors) |

### Dependency validation (deterministic script run over the final story tables)
- Stories parsed: 125 required stories in 19 active epics (+ E17 register with 17 deferred entries); 265 explicit edges, 616 edges including implicit G-ARCH, G-CI and G-BOOT gates.
- All referenced story IDs exist: PASS. No dependency cycles (topological sort consumed all 125 stories): PASS. Epic-level node graph acyclic (25 nodes): PASS.
- No dependency on a later milestone: PASS. No required story depends on a deferred story (D-xx) or on a non-blocking/conditional story (E00-S05, E03-S06, E01-S03..S06): PASS.
- Every architecture story is the first story of its epic (16 architecture stories): PASS. The promoted E08-S09 (52-week high/low) is depended on by E08-S08, E10-S05 and E13-S05: PASS. Existing story IDs are preserved; additions are E00-S06, E03-S06, E08-S09.

### Story-level edges: architecture stories (other edges are in the Depends-on columns)
| Arch story (tier) | Explicit depends on |
|---|---|
| E02-S01 (Standard) | E00-S01, E00-S03 |
| E03-S01 (Light) | E00-S03 |
| E04-S01 (Deep) | E01-S08, E01-S09, E02-S01 |
| E05-S01 (Deep) | E01-S07, E04-S01 |
| E06-S01 (Standard) | E01-S09, E04-S01, E05-S01 |
| E07-S01 (Standard) | E04-S01, E06-S01 |
| E08-S01 (Light) | E02-S01 |
| E09-S01 (Standard) | E02-S06, E08-S01 |
| E10-S01 (Standard) | E04-S01, E08-S01, E09-S01 |
| E11-S01 (Standard) | E09-S01, E10-S01 |
| E12-S01 (Standard) | E05-S01, E10-S01, E11-S01 |
| E13-S01 (Light) | E02-S01 |
| E14-S01 (Light) | E02-S01 |
| E16-S01 (Standard) | E02-S01, E13-S01 |
| E18-S01 (Standard) | E10-S01, E11-S01, E16-S01 |
| E19-S01 (Light) | E11-S01, E13-S01 |
Gate edges: every non-architecture story in an epic implicitly depends on that epic's architecture story (G-ARCH); every implementation story outside E00-E03 depends on E03-S02 and E03-S05 (G-CI; architecture documents and research use the manual procedure); every PR-producing story depends on E00-S06 (G-BOOT). Spikes feed only E04-S01 (E01-S08, E01-S09), E05-S01 (E01-S07), E06-S01 (E01-S09) and E15-S04 (E01-S09). E01-S09 depends on E01-S02 and E01-S07; the conditional spikes E01-S03..S06 are inputs only if executed and nothing depends on them.

### Critical path (recomputed from the corrected graph incl. implicit gates)
**Two different measures - neither is a calendar estimate.** *Dependency-path effort* = the heaviest chain of stories that must run in sequence (weights S=1, M=3, L=5 are relative effort units, NOT time). *Total sequential implementation effort* = the sum of the weights of all required v1 stories if one person did them one after another. Owner Authorization/Acceptance latency and the real-world delays of data-source investigation are NOT in the units and add to every architecture story and spike.
- **Dependency-path effort to the end of v1 (M0..M4): 53 units over 21 stories:** E00-S01 -> E00-S06 -> E00-S03 -> E02-S01 -> E02-S02 -> E02-S03 -> E03-S02 -> E02-S05 -> E02-S06 -> E08-S02 -> E09-S02 -> E09-S03 -> E09-S04 -> E09-S07 -> E09-S14 -> E11-S02 -> E11-S03 -> E11-S05 -> E13-S06 -> E13-S07 -> E15-S02.
- **Dependency-path effort to the M1 outcome: 41 units over 13 stories:** E00-S01 -> E00-S06 -> E01-S01 -> E01-S02 -> E01-S09 -> E04-S01 -> E05-S01 -> E06-S01 -> E06-S03 -> E06-S04 -> E06-S05 -> E06-S07 -> E13-S04.
- **Longest chain by story count (v1): 22 stories:** E00-S01 -> E00-S06 -> E00-S03 -> E02-S01 -> E02-S02 -> E02-S03 -> E03-S02 -> E02-S05 -> E02-S06 -> E08-S02 -> E09-S02 -> E09-S03 -> E09-S04 -> E09-S07 -> E09-S14 -> E11-S02 -> E11-S03 -> E11-S05 -> E11-S06 -> E13-S09 -> E13-S07 -> E15-S02.
- **Total sequential implementation effort (v1, M0..M4): 311 units** across 118 stories (M0 52, M1 103, M2 77, M3 69, M4 10); M5 adds 19 units post-v1.
- Ties among equal-weight predecessors are broken by the lowest story ID. Parallel branches: (A) E01 spikes start at once and feed only E04-S01/E05-S01/E06-S01/E15-S04; (B) after E02-S01 the architecture notes E13-S01, E14-S01, E16-S01, E08-S01 run in parallel; (C) after E02-S06 the data branch E04 -> E05 -> E06 -> E07 (M1) and the analytics branch E08 -> E09 core are independent until they join at E10/E13-S05; (D) E03-S03/S04/S05/S06 run parallel to E02-S04..S06; (E) the viewer branch E16-S02..S06 runs parallel to the CLI E13-S02..S04; (F) E15-S01, E15-S04, E14-S03, E14-S06 are off the critical path.



**Story counts (v0.3, generated by script):** 125 required stories in 19 active epics; 17 deferred entries (D-01..D-17) in E17.
| MS | Required stories | Sizes |
|---|---|---|
| M0 | 27 | S 14 / M 13 / L 0 |
| M1 | 35 | S 4 / M 28 / L 3 |
| M2 | 27 | S 2 / M 25 / L 0 |
| M3 | 25 | S 3 / M 22 / L 0 |
| M4 | 4 | S 1 / M 3 / L 0 |
| M5 | 7 | S 2 / M 4 / L 1 |

## 13. Epic summary
| Epic | Name | Milestones | Arch story (tier) |
|---|---|---|---|
| E00 | Governance and owner actions | M0 | none |
| E01 | Data-source and storage investigation | M0 | none (spikes) |
| E02 | Engineering foundations | M0 | E02-S01 (Standard) |
| E03 | CI and PR enforcement | M0 | E03-S01 (Light) |
| E04 | Storage and schema | M1 | E04-S01 (Deep) |
| E05 | Universe, calendar, corporate actions | M1, M2 | E05-S01 (Deep) |
| E06 | Ingestion and primary provider | M1 | E06-S01 (Standard) |
| E07 | Data quality | M1, M2 | E07-S01 (Standard) |
| E08 | Indicator library (core) | M2 | E08-S01 (Light) |
| E09 | Price structure and chart patterns | M2, M3 | E09-S01 (Standard) |
| E10 | Scanner engine | M3 | E10-S01 (Standard) |
| E11 | Ranking and explainability | M3 | E11-S01 (Standard) |
| E12 | Basic signal validation | M4 | E12-S01 (Standard) |
| E13 | CLI | M1, M2, M3 | E13-S01 (Light) |
| E14 | Platform: config, observability, security, scheduling | M1, M2, M5 | E14-S01 (Light) |
| E15 | Local build and documentation | M1, M3 | none |
| E16 | Basic local chart viewer | M1, M2, M3 | E16-S01 (Standard) |
| E17 | Deferred stories register | - | none |
| E18 | Advanced scanner dashboard | M5 | E18-S01 (Standard) |
| E19 | Watchlists and alerts | M5 | E19-S01 (Light) |

---
## 14. Epics and stories
Columns: MS = milestone; Depends on = listed dependencies (plus implicit G-ARCH and G-CI); Size S/M/L; Status for every story is `Draft - Not Approved` except E00-S04 (Done); PRs = recorded PR refs ("-" = none). Story size target: deliverable in <=400 changed lines per PR.

### E00 Governance and owner actions (M0; no architecture story)
| ID | Title | MS | Depends on | Size | Status | PRs | Acceptance criteria |
|---|---|---|---|---|---|---|---|
| E00-S01 | Owner review and written approval of epic.md baseline | M0 | - | S | Done (owner decision recorded 2026-12-04: v0.3 accepted as v1.0 — Approved Planning Baseline) | #1, #2 (approved repository): in-repository record carried by E00-S06 | (1) Owner accepts the corrected document as `v1.0 — Approved Planning Baseline` in a recorded owner statement; (2) remaining questions in section 16 answered or consciously deferred; (3) the in-repository record of the approval is committed by the baseline PRs of E00-S06 (criterion 4 there); (4) type A (administrative): build/test N/A |
| E00-S02 | Repository identity and destination prerequisites (owner action) | M0 | - | S | Done (closed by the owner 2026-12-04 on the verified personal repository configuration) | - (no PR) | (1) Repository-local identity is the approved personal identity and the approved repository destination exists (state recorded 2026-12-04; owner confirmed closure); (2) credential method is owner-managed; (3) contributor notes plan lists the pre-operation identity checks (section 3); (4) type A: build/test N/A |
| E00-S03 | Record approved policy decisions and confirm DoD types | M0 | E00-S06 | S | Done (owner-accepted 2026-12-04; closed after the E00-S06 baseline PRs merged) | #1, #2 (approved repository) | (1) Sections 2 and 4 reflect the decisions approved on 2026-12-04 (400-line cap, no exclusions, binary prohibition, rename counting, manual merges, no force pushes); (2) owner confirms DoD story types and milestone exit criteria; (3) type A: build/test N/A |
| E00-S04 | Repo-local git identity guards (pre-commit, commit-msg, pre-push) | M0 | E00-S02 | S | Done (owner-accepted 2026-12-04; live SSH verification reported successful by the owner) | - (no PR: local hooks only) | (1) Hooks reject an unapproved author/committer, an unapproved remote (incl. HTTPS), unapproved identities in identity trailers, and failed or timed-out SSH authentication; fail closed; (2) pre-push handles initial push, new/existing branches, multiple refs, tags, force pushes (prohibited), deletions and historical commits with unapproved identities; (3) isolated temp-repo suite with mocked ssh and synthetic identities, no push to the real remote (55/55 passed - accepted); (4) existing hooks and the effective hooks path inspected first, nothing unrelated overwritten, no global or corporate configuration changes; (5) installed hooks verified by the offline check; (6) limits documented in section 3; (7) owner-run live SSH verification reported successful |
| E00-S05 | PROPOSED: version-controlled, configurable identity-guard installer and verifier | M0 | E00-S04, E02-S03 | S | Draft - Not Approved | - | (1) Guard, hook templates and an idempotent installer/verifier committed as a normal story; (2) identity allowlist, approved destination and deny patterns are read from owner-controlled local configuration outside version control (tracked templates contain placeholders only; no corporate or personal identifiers in tracked files); (3) installer refuses to overwrite unrelated hooks or when the hooks path is redirected; (4) verify command reports hook presence, content match and effective config, usable after every clone; (5) tests use synthetic identities only; logs and fixtures never expose local configuration; (6) docs state hooks do not survive re-cloning; (7) <=400 changed lines. Needs individual owner authorization; no other story depends on it |
| E00-S06 | Repository bootstrap and governance baseline introduction (procedure in section 2.1; explicit owner authorization required) | M0 | E00-S01, E00-S04 | M | Done (owner confirmed bootstrap complete 2026-12-04) | Initial commit 7d20dda (no PR, bootstrap); #1, #2 (approved repository) | (1) Initial commit contains only the accepted README title stub and is created and published only on explicit owner authorization with identity checks passing; (2) `epic.md` is introduced through K coherent PRs each <=400 changed lines, size verified manually and recorded; (3) no exemption from the cap, identity checks or manual merge; (4) the final PR removes the incomplete marker and records the owner's baseline acceptance; (5) type A: build/test N/A (docs only) |


### E01 Data-source and storage investigation (M0; spikes; each yields a findings note under `docs/research/` and GO/NO-GO; no production code)
Every spike covers terms of use/licence (quoted, URL, retrieval date), rate limits, historical depth, adjustment handling, symbol coverage (incl. delisted), reliability, and sample-fetch method. Small, compliant sample requests are permitted (APPROVED) after the terms have been read and found to allow them; sources whose terms prohibit the intended usage are rejected. Investigation is prioritised: lower-priority conditional spikes may be terminated early when sufficient evidence exists and the owner accepts the selected source (no unnecessary requests). Ordering: spike outcomes feed ONLY the data/storage architecture decisions (E04-S01, E05-S01, E06-S01) and E15-S04; they do not gate E02-S01.
| ID | Title | MS | Depends on | Size | Status | PRs | Acceptance criteria |
|---|---|---|---|---|---|---|---|
| E01-S01 | Spike template, scorecard and candidate priority order | M0 | E00-S01 | S | Done (owner-accepted; PR #3 merged by the owner) | #3 (approved repository) | (1) Template with fixed fields and weighted scorecard; (2) go/no-go rubric incl. hard-fail rule (terms prohibit the intended usage => NO-GO; reject such sources); (3) candidates ordered by promise using public information only, with the order stated as ASSUMPTION; investigation stops early when one candidate gives sufficient evidence and the owner accepts it; (4) sample requests only after the terms are read and found to permit them, kept small and compliant; (5) legal-caution note: not legal advice, owner decides |
| E01-S02 | Spike: NSE official archive files (candidate: bhavcopy-style; assumed first priority - E01-S01 may re-rank) | M0 | E01-S01 | M | Done (owner-accepted; PR #6 merged by the owner; outcome UNKNOWN - completion does not approve any provider) | #6 (approved repository) | (1) Findings note per template; (2) file layout/format changes over time, series coverage, adjusted/unadjusted status; (3) terms/automation determination; (4) GO/NO-GO |
| E01-S03 | Spike (conditional): NSE website endpoints (candidate) | M0 | E01-S01 | M | Draft - Not Approved | - | (1) Executed only if earlier candidates are insufficient or NO-GO; may be recorded Not executed with owner acceptance; (2) findings note per template; (3) bot-protection/session behaviour and explicit terms stance on scraping; (4) GO/NO-GO |
| E01-S04 | Spike (conditional): Yahoo-style unofficial endpoints (candidate) | M0 | E01-S01 | M | Done (owner-accepted; PR #11 merged by the owner; outcome UNKNOWN, leaning NO-GO; investigation terminated early; completion does not approve any provider) | #11 (approved repository) | (1) Conditional as E01-S03; (2) findings note per template; (3) terms and personal-use stance; NSE symbol mapping, adjustment semantics, accuracy sample checks; (4) GO/NO-GO |
| E01-S05 | Spike (conditional): other free APIs/aggregators (candidate list) | M0 | E01-S01 | M | Done (owner-accepted; PR #8 merged by the owner; Upstox UNKNOWN (promising, not selected); Zerodha and Dhan UNKNOWN (terminated); completion does not approve any provider) | #8 (approved repository) | (1) Conditional as E01-S03; (2) shortlist of up to 3 candidates with free-tier limits, each scored; (3) GO/NO-GO per candidate; (4) no reliability claim without evidence |
| E01-S06 | Spike (conditional): Go libraries for NSE/market data (candidate) | M0 | E01-S01 | S | Draft - Not Approved | - | (1) Conditional as E01-S03; (2) candidate libs with licence, maintenance, last release, dependencies; (3) verdict (use/reference-only/reject); supply-chain risk note |
| E01-S07 | Spike: reference data (symbol master, calendar, corporate actions with citable evidence, index series) | M0 | E01-S01 | M | Draft - Not Approved | - | (1) Per data class, free source(s) or "none found"; (2) corporate-action completeness AND whether each action can cite a verifiable source record, evaluated on >=10 owner-chosen historical cases; (3) fallback = flag-only plus owner override with provenance (never inference); (4) GO/NO-GO per class |
| E01-S08 | Spike: storage benchmark - SQLite vs DuckDB (CGO implications) | M0 | E01-S01 | M | Draft - Not Approved | - | (1) Synthetic benchmark (~2,500 symbols x 15 years daily, with revision rows) for bulk write, range read, full scan, size, RAM; (2) CGO deployment implications (build, cross-compile, toolchain, licence) documented per option BEFORE a selection; pure-Go and CGO SQLite drivers are variants of one candidate; (3) concurrency, migrations, tooling; (4) data-backed recommendation; any other storage alternative needs a concrete justification and owner approval; benchmark code outside the main tree or <=400 lines |
| E01-S09 | Synthesis: data-source decision record (exactly ONE primary provider) | M0 | E01-S02, E01-S07 | M | Draft - Not Approved | - | (1) Chooses exactly ONE primary provider (or "none viable" with escalation to owner) from the spikes executed, incorporating any conditional spikes that ran; no second provider required; (2) sources whose terms prohibit the intended usage are rejected; residual terms risk listed for owner sign-off; (3) required provider-interface capabilities fed into E06-S01; (4) owner acceptance recorded |


### E02 Engineering foundations (M0)
System-overview architecture is first and depends on governance only, not on spikes.
| ID | Title | MS | Depends on | Size | Status | PRs | Acceptance criteria |
|---|---|---|---|---|---|---|---|
| E02-S01 | ARCH (Standard): system overview, module layout, package boundaries (`docs/architecture/00-system-overview.md`) | M0 | E00-S01, E00-S03 | M | Draft - Not Approved | - | (1) Tier Standard; applicable AC-ARCH topics 1,3,4,5,6,8,10,17,18 (others N/A with reason); (2) package/dependency-direction diagram (core has no I/O imports) with enforceable rule proposal; (3) end-to-end flow ingestion -> quality gate -> analysis -> output; cross-cutting decisions (IST, errors, context, logging) with storage/provider choices left as interfaces; (4) Authorization before writing and Acceptance after review recorded |
| E02-S02 | ADR set: Go version/toolchain, numeric representation, dependency policy, licence stance | M0 | E02-S01 | S | Draft - Not Approved | - | (1) ADRs record decisions with alternatives; Go version = current stable at selection time; (2) float64 vs decimal vs integer-paise per layer; (3) dependency licence vetting checklist; (4) project is private - no public licence chosen, public licensing deferred; dependency licences checked for compatibility with a possible later public release |
| E02-S03 | Repo skeleton: go.mod, cmd/ and internal/ layout (no logic) - first implementation PR after bootstrap | M0 | E02-S02, E00-S02, E00-S04, E00-S06 | S | Draft - Not Approved | - | (1) Layout matches accepted E02-S01; (2) `go build ./...` and `go vet ./...` pass on empty packages; (3) .gitignore, minimal Makefile/task runner; (4) <=400 changed lines (lockfiles count), size verified manually (section 2) |
| E02-S04 | Lint and static-analysis configuration | M0 | E02-S03, E03-S02 | S | Draft - Not Approved | - | (1) Linters chosen with rationale (tool choice ASSUMPTION evaluated here); (2) config passes on skeleton; (3) documented local run command; (4) CI wiring is E03-S03 |
| E02-S05 | Test conventions and minimal helpers | M0 | E02-S03, E03-S02 | S | Draft - Not Approved | - | (1) Standard Go `testing` (table tests, `testdata/`, `t.TempDir`) is the default; custom helpers only where a documented need exists (e.g. golden-file compare with an `-update` flag); (2) a guard that fails tests attempting real network access; (3) fixture conventions and a fake clock only if required; (4) one example test per kind; no third-party assertion/mocking framework without an ADR justification |
| E02-S06 | Core domain types: Symbol/ISIN, Date (IST), Price, Bar, Series, DataQualityStatus, error taxonomy | M0 | E02-S02, E02-S05 | M | Draft - Not Approved | - | (1) Immutable Bar/Series with validation; (2) IST date handling tests; (3) typed sentinel errors with errors.Is; (4) DataQualityStatus (TRUSTED/DEGRADED/UNTRUSTED) type with ordering and combine rule tested; (5) >=90% coverage |


### E03 CI and PR enforcement (M0; PR-size check comes immediately after the skeleton)
Architecture here is Light: a short design note that may live inside E03-S01. Keep every story small.
| ID | Title | MS | Depends on | Size | Status | PRs | Acceptance criteria |
|---|---|---|---|---|---|---|---|
| E03-S01 | ARCH (Light): CI, PR-size, identity-check and tag-validation design note | M0 | E00-S03 | S | Draft - Not Approved | - | (1) Tier Light (topics 1,4,6,10; rest N/A); (2) counting algorithm via `git diff -M --numstat` against the merge-base implementing the approved rules (all files count, pure rename = 0, content changes in renames counted, whitespace counted, unapproved binaries rejected) and anti-gaming flags; (3) PR-commit identity validation: author and committer, identity-bearing trailers, against an owner-controlled policy untrusted PRs cannot weaken (choose the policy source); (4) a separate tag-event validation approach for annotated tags; (5) required-check plan and the server-side capability question (E03-S04); (6) Authorization and Acceptance recorded |
| E03-S02 | Implement PR-size check (script + deterministic tests) - immediately after skeleton | M0 | E03-S01, E02-S03 | M | Draft - Not Approved | - | (1) Counts additions + deletions against the correct merge-base and fails above 400; (2) counts all files incl. generated files, lockfiles, tests, docs, fixtures and config - no exclusions; (3) content changes within renamed files counted, pure renames count zero; (4) whitespace changes counted; (5) unapproved binary files rejected; (6) auditable log of the numbers; (7) deterministic fixture-repo tests for every counting rule; (8) manual procedure retired only after this is Done and enforced as far as E03-S04 shows is possible |
| E03-S03 | Build/test/lint pipeline (macOS + Linux) | M0 | E03-S01, E03-S02, E02-S04, E02-S05 | M | Draft - Not Approved | - | (1) Workflow runs build, vet, lint, tests; (2) no live network; (3) pinned action versions; (4) dependency vulnerability stage only if tool chosen in E14-S06, otherwise N/A until then |
| E03-S04 | PR template, story-reference check, server-side capability verification and branch-protection checklist | M0 | E03-S01, E03-S02 | S | Draft - Not Approved | - | (1) PR template with story ID, size line (command + numbers), DoD checklist, disclaimer-impact box; (2) check that the PR title references an Approved/Authorized story ID; (3) verify what the hosting plan and repository visibility actually support for required status checks and branch protection (ASSUMPTION until verified); (4) if required server-side enforcement is unavailable, report the limitation and propose an owner-controlled alternative - advisory checks are never described as mandatory; (5) settings checklist for the owner to apply (manual merges) |
| E03-S05 | Implement CI identity enforcement for PR commits (MANDATORY) | M0 | E03-S01, E03-S02 | M | Draft - Not Approved | - | (1) Inspects author AND committer name/email and identity-bearing trailers (`Co-authored-by`, `Signed-off-by`, ...) of every commit in the PR range; never relies on the PR creator's platform identity alone; (2) validates against an owner-controlled identity policy that the PR cannot weaken or replace (a PR touching the policy source fails); (3) deterministic fixture-repo tests using synthetic identities (author-ok/committer-bad, trailer cases, policy-tamper case); (4) logs and fixtures expose no local configuration; (5) set as a required check where E03-S04 shows that is possible; otherwise the owner-controlled alternative applies and is reported; (6) required by DoD and M0 exit criteria |
| E03-S06 | Annotated-tag identity validation on tag events | M0 | E03-S01, E03-S05 | S | Draft - Not Approved | - | (1) Separate from PR commit validation: validates tagger identity and tag message trailers on tag-push events against the same owner-controlled policy; (2) local pre-push tag validation retained; (3) synthetic-identity tests; (4) until Done, no tag is pushed to the remote; not an M0 exit criterion and no story depends on it |


### E04 Storage and schema (M1)
| ID | Title | MS | Depends on | Size | Status | PRs | Acceptance criteria |
|---|---|---|---|---|---|---|---|
| E04-S01 | ARCH (Deep): storage engine, revisioned data model and time semantics (`docs/architecture/storage-and-data-model.md`) | M1 | E02-S01, E01-S08, E01-S09 | L | Draft - Not Approved | - | (1) Tier Deep; AC-ARCH topics applicable listed; (2) engine chosen between SQLite and DuckDB only (others need concrete justification and owner approval) from E01-S08 evidence, with CGO deployment implications documented first; (3) immutable original observations; corrected historical observations stored as new revisions; idempotent ingestion of identical observations; rule for selecting the current accepted revision; revision provenance; reproducibility of previous analytical runs; deterministic dataset versioning; (4) distinct time fields: market observation date, source publication/availability time (where available), local ingestion time, correction/revision time; (5) historical validation must not use corrections or corporate-action information unavailable at the evaluation time without explicitly identifying the limitation; (6) entities: instruments, symbol history, calendar, corporate actions (status + evidence), raw bars + revisions, adjustment factors + provenance, quality flags/status, run history with dataset version; (7) migrations approach, backup/safe-copy, single-writer rule; (8) Authorization and Acceptance recorded |
| E04-S02 | Schema migrations using a simple, established mechanism | M1 | E04-S01, E02-S06 | M | Draft - Not Approved | - | (1) Adopt an established migration library/tool (choice recorded in E04-S01) with a thin wrapper; no general-purpose migration framework is built; (2) ordered, repeatable migrations; refuses unknown or newer schema versions; (3) tests on empty and partially migrated DBs |
| E04-S03 | Reference-data schemas (instruments, symbol history, calendar, corporate actions) | M1 | E04-S02 | M | Draft - Not Approved | - | (1) Migrations + constraints; (2) corporate_actions has status (FLAGGED/CONFIRMED/REJECTED), evidence reference and override provenance columns; (3) as-of query test for symbol history |
| E04-S04 | Price schemas (immutable raw observations, revisions, adjustment factors with provenance, quality flags) | M1 | E04-S03 | M | Draft - Not Approved | - | (1) Original raw observations are immutable (no UPDATE path; test); (2) a corrected observation is a new revision row with revision time, reason and source, never an overwrite; a view/query selects the current accepted revision and another selects the revision set as of a given time; (3) the four time fields exist (observation date, publication/availability time where known, ingestion time, revision time); (4) adjustment-factor rows carry action id, evidence ref, factor, computed-at, algorithm version; (5) quality status/flag semantics tested; duplicate constraints |
| E04-S05 | Repository interfaces, in-memory fake, idempotent bulk write/read paths | M1 | E04-S04 | M | Draft - Not Approved | - | (1) Interfaces in the domain package with a contract suite run against fake and real; (2) ingesting an identical observation is a no-op (content hash), a differing observation for the same key creates a new revision - never an overwrite; (3) streaming range reads for the current revision and for an as-of revision set; (4) benchmark vs budget from E04-S01 |
| E04-S06 | DB location, single-writer locking and safe access, integrity check | M1 | E04-S05 | M | Draft - Not Approved | - | (1) Data dir passed as a parameter (wired to config by E13-S04/E14-S02); (2) single-writer lock with a clear error and safe concurrent read access; (3) basic integrity-check routine; (4) backup = documented safe-copy procedure with a restore round-trip test; no custom backup tooling or other nonessential operational tooling in v1 |


### E05 Universe, calendar, corporate actions (M1 core; M2 adjustment)
| ID | Title | MS | Depends on | Size | Status | PRs | Acceptance criteria |
|---|---|---|---|---|---|---|---|
| E05-S01 | ARCH (Deep): universe, calendar, corporate actions, adjustment (`docs/architecture/universe-calendar-corporate-actions.md`) | M1 | E04-S01, E01-S07 | L | Draft - Not Approved | - | (1) Tier Deep; (2) instrument identity; universe = NSE EQ equities (APPROVED), other instrument classes deferred (D-16); symbol change/merger/delisting handling; (3) corporate-action lifecycle FLAGGED -> CONFIRMED (cited source evidence or owner override with provenance) - never auto-confirmed from price/volume; (4) default technical series is split- and bonus-adjusted (APPROVED), raw preserved, factors and provenance preserved, dividends excluded, price returns never presented as total returns; (5) explicit policy for rights, mergers, demergers and unsupported actions: flag or exclude affected observations rather than produce incorrect results; (6) point-in-time rule: adjustment/corporate-action knowledge available at the evaluation time; survivorship policy; calendar source; dataset version rule; (7) Authorization and Acceptance recorded |
| E05-S02 | Symbol master model and import | M1 | E05-S01, E04-S03 | M | Draft - Not Approved | - | (1) Import from provider chosen in E01-S09 using recorded fixtures; (2) idempotent re-import; (3) series/ISIN validation tests |
| E05-S03 | Symbol change history, listing lifecycle, point-in-time universe | M2 | E05-S02 | M | Draft - Not Approved | - | (1) Rename/merge continuity maps old to new instrument id; (2) suspended/delisted statuses with dates; (3) `UniverseAsOf(date)` tests incl. delisted names; (4) survivorship flag exposed |
| E05-S04 | Trading calendar model and import | M1 | E05-S01, E04-S03 | M | Draft - Not Approved | - | (1) Holidays/special sessions from approved source or fixture; (2) `IsTradingDay`, previous/next session tests; (3) IST weekday edge cases; (4) weekend-only fallback flagged low-confidence (status DEGRADED) |
| E05-S05 | Corporate action model and evidence-gated import (split, bonus, dividend, rights, merger) | M2 | E05-S01, E05-S02 | M | Draft - Not Approved | - | (1) Typed actions with ex-date, ratio, status FLAGGED/CONFIRMED/REJECTED; (2) CONFIRMED requires a cited source record (source, record id/URL, retrieval date) or an owner override record (who, when, reason); (3) test proving flag detection can never write CONFIRMED; (4) override file format and precedence tests |
| E05-S06 | Adjustment factor computation with provenance and golden tests | M2 | E05-S05, E04-S04 | M | Draft - Not Approved | - | (1) Uses CONFIRMED split and bonus actions only; backward cumulative factors; (2) dividends are not applied in the default series (dividend-adjusted/total-return is deferred D-15); (3) provenance stored per factor (action, evidence, factor, time, version); raw observations never mutated; (4) golden cases from real events (owner supplies); (5) records when each action became known so as-of evaluation can identify the limitation |
| E05-S07 | Adjusted series builder | M2 | E05-S06, E04-S05 | M | Draft - Not Approved | - | (1) Adjusted OHLCV and inverse-adjusted volume from raw + confirmed factors; (2) raw view always accessible; (3) memory-bounded; (4) test: the mechanical discontinuity attributable to each confirmed factor is removed (adjusted ratio equals raw ratio times factor within tolerance); genuine market moves are not smoothed and adjusted returns are NOT required to be continuous across action dates; unconfirmed discontinuities stay visible |
| E05-S08 | Rights, merger, demerger and unsupported-action handling policy and tests | M2 | E05-S06 | M | Draft - Not Approved | - | (1) Documented policy per type: adjust only if reliable and confirmed, otherwise flag or exclude affected observations (`needs-review`); (2) never silently produce incorrect results; (3) synthetic and owner-supplied cases |
| E05-S09 | Dataset version/hash and reproducibility guarantee | M2 | E05-S06, E04-S05 | M | Draft - Not Approved | - | (1) Dataset version = deterministic content hash over the accepted observation revisions, CONFIRMED actions, adjustment config and the revision selection rule; (2) identical inputs + config + code version => identical hash and outputs (test); a previous run can be reproduced from its recorded dataset version even after later corrections; (3) API for recording the version in each analysis run |


### E06 Ingestion and the primary provider (M1; ONE provider, validate/quarantine on ingest)
| ID | Title | MS | Depends on | Size | Status | PRs | Acceptance criteria |
|---|---|---|---|---|---|---|---|
| E06-S01 | ARCH (Standard): provider interface and ingestion pipeline (`docs/architecture/data-ingestion.md`) | M1 | E04-S01, E05-S01, E01-S09 | M | Draft - Not Approved | - | (1) Tier Standard; topics 1,4,6,8,10,12,13,15,17,18; (2) provider interface (bulk file vs per-symbol), provenance, rate limiting/backoff, caching, ToS controls (kill switch); (3) resumable backfill/incremental; ingest-time validation and quarantine hook; (4) single provider; multi-provider/failover recorded as extension point only; (5) Authorization and Acceptance recorded |
| E06-S02 | Provider interface, contract test suite, recorded-fixture harness | M1 | E06-S01, E02-S05, E02-S06 | M | Draft - Not Approved | - | (1) Interface + reusable contract tests; (2) fixture recorder/replay with no live network; (3) sample fake provider |
| E06-S03 | HTTP client: timeouts, compliant rate limiting, cancellation, bounded retries | M1 | E06-S01, E02-S05 | M | Draft - Not Approved | - | (1) Per-host rate limiter within the provider's terms; request timeouts; context cancellation honoured; (2) bounded retries with jittered backoff, honouring Retry-After; (3) cancel/retry tests with a fake clock; (4) User-Agent and kill-switch configurable; (5) circuit breaker or adaptive resilience only if E06-S01/E01 findings show provider behaviour that needs it |
| E06-S04 | Raw response cache and provenance recording | M1 | E06-S03, E04-S04 | M | Draft - Not Approved | - | (1) Content-hash keyed disk cache with size cap/TTL; (2) provenance row per fetch (source, URL pattern, time, hash); (3) offline replay from cache test |
| E06-S05 | Provider adapter: the single primary source chosen in E01-S09 | M1 | E06-S02, E06-S03, E06-S04, E05-S02 | L | Draft - Not Approved | - | (1) Passes contract suite on recorded fixtures; (2) parser errors explicitly on unknown schema; (3) maps source symbols to instruments; (4) PR plan: PR1 transport+parsing+fixtures, PR2 mapping, PR3 error handling; each <=400 lines |
| E06-S07 | Backfill and incremental-update orchestrator with ingest-time validation | M1 | E06-S05, E05-S04, E04-S05, E07-S05 | M | Draft - Not Approved | - | (1) Resumable checkpointed backfill; idempotent daily update skipping non-trading days; identical re-fetched observations are no-ops and changed ones become new revisions (never overwrites); (2) every bar passes E07 validation before storage; failing bars are quarantined, not stored as trusted; run summary counts accepted/quarantined/revised; (3) bounded concurrency within rate limits; (4) end-to-end fixture test into a temp DB |


### E07 Data quality (M1 ingest-time gate; M2 analysis gate)
Reconciliation across sources is Deferred (D-01).
| ID | Title | MS | Depends on | Size | Status | PRs | Acceptance criteria |
|---|---|---|---|---|---|---|---|
| E07-S01 | ARCH (Standard): data quality, quarantine and status model (`docs/architecture/data-quality.md`) | M1 | E04-S01, E06-S01 | M | Draft - Not Approved | - | (1) Tier Standard; topics 1,4,6,7,10,12,15,18; (2) rule catalogue with severities; (3) quarantine vs fix policy (no silent mutation); (4) status semantics per section 10 (TRUSTED / DEGRADED / UNTRUSTED), propagation contract to CLI, API, viewer, scanner and ranking; (5) quantitative thresholds are decided HERE using feasibility evidence - none are invented in this backlog; (6) Authorization and Acceptance recorded |
| E07-S02 | OHLCV invariants, calendar-gap and staleness checks | M1 | E07-S01, E02-S06, E05-S04 | M | Draft - Not Approved | - | (1) high/low bounds, non-negative, zero-volume, duplicate dates; (2) gap detection vs calendar excluding suspensions; (3) staleness per symbol; (4) table tests with seeded defects |
| E07-S03 | Discontinuity, outlier and volume-anomaly detection (FLAG ONLY) | M2 | E07-S02, E05-S05 | M | Draft - Not Approved | - | (1) Unexplained large jumps are FLAGGED as suspected corporate actions with candidate ratio, for owner/source review; never written as CONFIRMED actions; (2) jumps matching a CONFIRMED action are not flagged; (3) volume spike/zero anomalies with documented thresholds; (4) false-positive fixture of genuine moves |
| E07-S05 | Quarantine, quality flags and per-symbol quality status | M1 | E07-S02, E04-S04 | M | Draft - Not Approved | - | (1) Quarantined bars excluded from trusted reads and never silently substituted; (2) per-symbol/series status TRUSTED/DEGRADED/UNTRUSTED using thresholds fixed by E07-S01; (3) quality report struct incl. affected capabilities; (4) scanner/viewer-facing API; (5) raw data and quality issues stay inspectable even when UNTRUSTED |
| E07-S06 | Analysis data-quality gate and status propagation | M2 | E07-S05, E07-S03 | M | Draft - Not Approved | - | (1) UNTRUSTED: affected technical analysis is refused (distinct exit code/error) and no trusted score, signal or ranking is produced; DEGRADED: analysis runs only where the data supports the calculation, with warnings and affected capabilities visible; TRUSTED: normal; (2) status carried in CLI text/JSON/CSV, API JSON and viewer; (3) tests for stale, gap, quarantined and flagged-discontinuity inputs; (4) no analytical path bypasses the gate; diagnostic inspection of raw data and quality issues is still allowed |


### E08 Indicator library (M2; core indicators only; pure computation)
Core: SMA, EMA, RSI, MACD, ATR, ADX, Bollinger Bands, relative volume, OBV, rolling 52-week high/low (E08-S09). Additional indicators are Deferred (D-09..D-11; relative strength vs an index only in D-11). Reference values for golden tests: ASSUMPTION - determined in E08-S02.
| ID | Title | MS | Depends on | Size | Status | PRs | Acceptance criteria |
|---|---|---|---|---|---|---|---|
| E08-S01 | ARCH (Light): indicator library and 52-week window semantics (`docs/architecture/indicators.md`) | M2 | E02-S01 | S | Draft - Not Approved | - | (1) Tier Light; topics 4,6,10,18; (2) own implementation vs library decision; (3) warm-up/NaN semantics, Wilder vs standard smoothing; registry and parameter schema; (4) decide whether the rolling 52-week high/low uses a calendar-based window or a documented trading-session approximation, and which adjusted price fields feed it; (5) Authorization and Acceptance recorded |
| E08-S02 | Indicator interface, warm-up semantics, golden-test methodology | M2 | E08-S01, E02-S05, E02-S06 | M | Draft - Not Approved | - | (1) `Indicator` contract with valid-from index; (2) golden fixture format and tolerances; (3) reference source written up; (4) one trivial indicator proves the pipeline |
| E08-S03 | SMA and EMA | M2 | E08-S02 | M | Draft - Not Approved | - | (1) Golden tests; (2) warm-up tested; (3) streaming equals batch |
| E08-S04 | RSI (Wilder) | M2 | E08-S02 | S | Draft - Not Approved | - | (1) Golden tests; (2) Wilder smoothing vs reference; (3) flat-price/zero-range edge cases; 0-100 bound |
| E08-S05 | MACD and Bollinger Bands | M2 | E08-S03 | M | Draft - Not Approved | - | (1) Golden tests; (2) parameters validated; (3) population vs sample std-dev documented and tested |
| E08-S06 | True Range, ATR, ADX/DMI | M2 | E08-S02 | M | Draft - Not Approved | - | (1) Golden tests (Wilder); (2) gap handling on adjusted data; (3) ATR% helper |
| E08-S07 | OBV, volume SMA, relative volume | M2 | E08-S03 | M | Draft - Not Approved | - | (1) Golden tests; (2) zero-volume handling; (3) relative volume windows use trading sessions |
| E08-S08 | Property-based tests and benchmarks | M2 | E08-S03, E08-S04, E08-S05, E08-S06, E08-S07, E08-S09 | M | Draft - Not Approved | - | (1) Properties: determinism, bounds, prefix invariance; (2) per-indicator benchmarks for 2,500 symbols x 15y; (3) allocation goals recorded |
| E08-S09 | Rolling 52-week high/low and distance from high/low | M2 | E08-S02 | M | Draft - Not Approved | - | (1) Rolling 52-week high and low per the window semantics accepted in E08-S01, computed on the split/bonus-adjusted series (same adjusted-price semantics as other indicators); (2) distance from the rolling high and low (absolute and percentage); (3) insufficient historical coverage returns an explicit insufficient-history result, never a silently partial value; (4) deterministic golden tests and a truncation-invariance test (window ends at the evaluation bar, no look-ahead); (5) one function reused by `analyze`, scanner and ranking |


### E09 Price structure and chart patterns (M2 structure; M3 core patterns)
Core price structure: support/resistance, breakouts/breakdowns (M2). Core patterns: double top/bottom, triangles, flags, common candlesticks (M3). Complex patterns Deferred (D-12..D-14). Results include type, span, key levels, parameters, pattern quality (evidence) score, evidence list, invalidation level; "as of bar t" uses only data <= t. The score is NOT a probability of success (AR10).
| ID | Title | MS | Depends on | Size | Status | PRs | Acceptance criteria |
|---|---|---|---|---|---|---|---|
| E09-S01 | ARCH (Standard): pattern detection and signal lifecycle (`docs/architecture/pattern-detection.md`) | M2 | E08-S01, E02-S06 | M | Draft - Not Approved | - | (1) Tier Standard; topics 1,4,6,7,10,15,17,18; (2) pivot definition with confirmation lag, ATR-normalised tolerances; (3) common result schema and evidence-score outline; (4) signal lifecycle model separating formation time, earliest detection time, confirmation time, subsequent invalidation time and historical outcome-evaluation time; a signal detected at T uses only information available at or before T; (5) look-ahead rule and test approach (truncation invariance, score immutability); core pattern list rationale; (6) Authorization and Acceptance recorded |
| E09-S02 | Pattern spec types, registry, result model | M2 | E09-S01, E08-S02 | M | Draft - Not Approved | - | (1) Parameter schema with defaults/validation; (2) detector registry; (3) JSON-serialisable result with data-quality status field and the lifecycle time fields; (4) later invalidation/outcome are separate linked events and never rewrite the original detection record |
| E09-S03 | Swing pivot detection (confirmed pivots) | M2 | E09-S02 | M | Draft - Not Approved | - | (1) N-bar and ATR-threshold variants; (2) pivot emitted only after confirmation; the record carries formation time and confirmation time (lag tested); (3) golden tests on hand-labelled series |
| E09-S04 | Look-ahead bias test harness | M2 | E09-S03 | M | Draft - Not Approved | - | (1) Result at bar t on the full series equals the result on the series truncated at t; (2) appending future bars never changes an earlier detection record or score (immutability test); (3) reusable by every detector; (4) catches a deliberately leaking detector |
| E09-S05 | Support/resistance zone detection | M2 | E09-S03, E08-S06 | M | Draft - Not Approved | - | (1) Clusters pivots into zones with strength (touches, recency); (2) ATR-based width; (3) deterministic ordering |
| E09-S06 | Trendline fitting | M3 | E09-S03 | M | Draft - Not Approved | - | (1) Lines through pivots with tolerance; (2) slope/touch metrics; (3) log vs linear scale tested |
| E09-S07 | Candlestick patterns (engulfing, hammer, shooting star, doji, harami, morning/evening star) | M3 | E09-S02, E09-S04 | M | Draft - Not Approved | - | (1) Numeric definitions with parameters; (2) table tests incl. near-miss negatives; (3) optional trend-context parameter |
| E09-S08 | Breakout/breakdown detection with volume confirmation (detection only) | M2 | E09-S05, E09-S04, E08-S07 | M | Draft - Not Approved | - | (1) Close-based break beyond a zone with ATR buffer, both directions, using only data at or before the detection bar; (2) relative-volume confirmation flag computed at the detection/confirmation bar only; (3) the detection score is never changed by later bars; a later failed breakout is recorded as a separate subsequent invalidation event, and outcome evaluation belongs to E12; (4) passes the E09-S04 harness |
| E09-S09 | Double top / double bottom | M3 | E09-S03, E09-S04 | M | Draft - Not Approved | - | (1) Peak similarity tolerance, trough depth rules; (2) neckline-break confirmation; (3) golden tests |
| E09-S11 | Triangles (ascending, descending, symmetrical) | M3 | E09-S06, E09-S04 | M | Draft - Not Approved | - | (1) Converging trendlines with minimum touches; (2) breakout-direction evidence; (3) golden tests |
| E09-S12 | Flags | M3 | E09-S06, E09-S04 | M | Draft - Not Approved | - | (1) Pole strength, consolidation slope/depth rules; (2) volume contraction evidence; (3) golden tests |
| E09-S14 | Pattern quality (evidence) score model and labelled fixtures | M3 | E09-S07, E09-S09, E09-S11, E09-S12 | M | Draft - Not Approved | - | (1) Transparent additive score (geometry, volume, trend context) with documented weights, deterministic, bounded 0-1, computed from information available at the detection time only; (2) named "pattern quality score"/"evidence score" everywhere, never "probability/confidence of success"; output carries the disclaimer that it is a heuristic, not a probability; (3) labelled owner-curated fixtures with expected detections |


### E10 Scanner engine (M3; Go-coded or simple typed scans, no rule language)
| ID | Title | MS | Depends on | Size | Status | PRs | Acceptance criteria |
|---|---|---|---|---|---|---|---|
| E10-S01 | ARCH (Standard): scanner engine (`docs/architecture/scanner-engine.md`) | M3 | E08-S01, E09-S01, E04-S01 | M | Draft - Not Approved | - | (1) Tier Standard; topics 1,4,6,8,10,11,16,17,18; (2) scan definitions as Go-coded or simple typed config, with an extension point for a later rule language (D-04, not designed here); (3) batch model, worker pool, memory budget, indicator reuse; (4) result schema with dataset version and data-quality status; explicit policy for DEGRADED and UNTRUSTED symbols (UNTRUSTED excluded from scoring and ranking and reported in diagnostics; DEGRADED handled only for supported calculations and labelled); (5) Authorization and Acceptance recorded |
| E10-S02 | Typed scan definition and validation | M3 | E10-S01 | M | Draft - Not Approved | - | (1) Typed config structs parsed and validated; (2) errors cite field and suggest fixes; (3) unknown indicator/pattern rejected; (4) fuzz test of config loader |
| E10-S03 | Scan evaluator over indicator and pattern outputs | M3 | E10-S02, E08-S02, E09-S02 | M | Draft - Not Approved | - | (1) Boolean/comparison/cross/lookback conditions per symbol/as-of date; (2) deterministic; (3) no-look-ahead tests via E09-S04 harness |
| E10-S04 | Universe batch runner (worker pool, bounded memory, quality gate) | M3 | E10-S03, E04-S05, E07-S06, E05-S03 | M | Draft - Not Approved | - | (1) Bounded workers streaming symbols; (2) cancel and per-symbol error isolation; (3) UNTRUSTED symbols are excluded from scoring and ranking and listed in diagnostics (never silently dropped); DEGRADED symbols are processed only for supported calculations, labelled, and handled by the explicit policy from E10-S01/E11-S01; (4) memory test on a synthetic 2,500-symbol universe; results identical regardless of worker count |
| E10-S05 | Built-in scan presets and liquidity/universe filters | M3 | E10-S03, E09-S08, E07-S06, E08-S09 | M | Draft - Not Approved | - | (1) Presets (breakout with volume, momentum, oversold in uptrend, near 52-week high using the E08-S09 function) as typed definitions; (2) min turnover/price, series and data-quality filters; (3) preset tests on fixtures |
| E10-S06 | Scan result persistence and history | M3 | E10-S04, E04-S02, E05-S09 | M | Draft - Not Approved | - | (1) Stores results with scan version, dataset hash, config hash, quality status; (2) query previous runs; (3) migration included |
| E10-S07 | Scanner performance benchmark and budget test | M3 | E10-S04 | M | Draft - Not Approved | - | (1) Reproducible synthetic benchmark; (2) budgets recorded; (3) hotspot notes |


### E11 Ranking, evidence score, explainability (M3)
| ID | Title | MS | Depends on | Size | Status | PRs | Acceptance criteria |
|---|---|---|---|---|---|---|---|
| E11-S01 | ARCH (Standard): scoring, ranking, explainability, risk levels (`docs/architecture/ranking-explainability.md`) | M3 | E10-S01, E09-S01 | M | Draft - Not Approved | - | (1) Tier Standard; topics 1,4,6,10,15,17,18; (2) evidence-score components, normalisation, weights; (3) explanation model (evidence, counter-evidence, risks); (4) ATR risk-level method, liquidity/volatility flags; (5) ranking behaviour for DEGRADED inputs and exclusion of UNTRUSTED symbols; (6) non-advice and not-a-probability language rules; (7) Authorization and Acceptance recorded |
| E11-S02 | Evidence-score components (trend, momentum, volume, pattern) | M3 | E11-S01, E10-S03, E09-S14 | M | Draft - Not Approved | - | (1) Each component bounded, documented; (2) structured evidence strings; (3) component named evidence score, with disclaimer field; (4) golden tests |
| E11-S03 | Weighting, normalisation, deterministic ranking | M3 | E11-S02 | M | Draft - Not Approved | - | (1) Configurable validated weights; (2) stable tie-break (score, then symbol); (3) identical order across runs and worker counts; (4) explicit treatment of DEGRADED inputs (labelled, ranked only on supported components, never mixed silently with TRUSTED); UNTRUSTED symbols never receive a trusted rank |
| E11-S04 | ATR-based reference risk levels | M3 | E11-S02, E08-S06 | M | Draft - Not Approved | - | (1) Documented formulas; (2) labelled reference levels, not recommendations; (3) golden tests incl. gaps |
| E11-S05 | Deterministic evidence-and-risk narrative | M3 | E11-S03, E11-S04 | M | Draft - Not Approved | - | (1) Template text from structured evidence (no AI); (2) always lists >=1 risk incl. data quality and liquidity; (3) snapshot tests |
| E11-S06 | Disclaimer, score-semantics guard and liquidity/volatility flags | M3 | E11-S05 | S | Draft - Not Approved | - | (1) Output cannot render without disclaimer and quality status (test enforced); (2) test/lint rejects the words probability/likelihood-of-success next to scores; (3) liquidity and volatility flags with thresholds; (4) advice-phrase wording checklist |


### E12 Basic historical signal validation (M4; NOT a strategy backtester)
Full strategy backtesting is Deferred (D-06).
| ID | Title | MS | Depends on | Size | Status | PRs | Acceptance criteria |
|---|---|---|---|---|---|---|---|
| E12-S01 | ARCH (Standard): basic signal-outcome validation methodology (`docs/architecture/signal-validation.md`) | M4 | E11-S01, E10-S01, E05-S01 | M | Draft - Not Approved | - | (1) Tier Standard; topics 1,4,8,10,15,18; (2) fixed-horizon forward-return/outcome definition using the signal lifecycle (outcome-evaluation time is distinct from detection time); point-in-time universe; adjustment leakage; revisions and corporate-action knowledge limited to what was available at the evaluation time, or the limitation stated explicitly; multiple-testing and overfitting caveats; (3) sample-size and survivorship caveats; explicit out-of-scope list (no strategy simulation); (4) Authorization and Acceptance recorded |
| E12-S02 | Fixed-horizon forward-outcome study of detected signals | M4 | E12-S01, E10-S04, E05-S03, E09-S14, E05-S09 | M | Draft - Not Approved | - | (1) Forward returns at fixed horizons per pattern/scan with the point-in-time universe, no tuning on test windows; detection records are taken as originally produced, never re-scored with future data; (2) evaluation proven look-ahead-safe by a truncation test and a revision-visibility test (or the limitation recorded); (3) deterministic, records the dataset version |
| E12-S03 | Validation report with sample sizes and caveats | M4 | E12-S02 | M | Draft - Not Approved | - | (1) Reports n, dispersion, survivorship and small-sample caveats; (2) empirical stats clearly separate from the evidence score, never presented as success probability; (3) JSON and text; disclaimer |
| E12-S04 | Surface outcome statistics in `explain` output | M4 | E12-S03, E13-S06 | S | Draft - Not Approved | - | (1) `explain` shows historical outcome stats with sample sizes in a separate block; (2) suppressed or labelled when n below threshold; (3) golden test |


### E13 CLI (M1 generic framework and data commands; M2 analyze; M3 scan/rank/explain)
| ID | Title | MS | Depends on | Size | Status | PRs | Acceptance criteria |
|---|---|---|---|---|---|---|---|
| E13-S01 | ARCH (Light): CLI framework, command conventions, output formats, exit codes (`docs/architecture/cli-design.md`) | M1 | E02-S01 | S | Draft - Not Approved | - | (1) Tier Light; topics 1,4,6,10,18; (2) generic design: command tree conventions, flags, config precedence, text/JSON (and CSV for tabular outputs), exit-code table incl. the data-quality refusal code; Cobra is the PREFERRED default, final choice here; (3) later scanner/ranking commands extend it through their own stories; no scanner/ranking dependency; (4) no shell-completion or presentation infrastructure in v1; (5) Authorization and Acceptance recorded |
| E13-S02 | CLI skeleton, global flags, version, exit codes | M1 | E13-S01, E02-S05, E02-S06 | M | Draft - Not Approved | - | (1) Root command, `version`, `help`; (2) error-to-exit-code mapping tested; (3) no business logic in cmd package |
| E13-S03 | Output formatters (text, JSON, CSV for tabular results) | M1 | E13-S02 | M | Draft - Not Approved | - | (1) One result model rendered as text and JSON for all commands and CSV for tabular outputs; (2) JSON schema versioned; includes disclaimer and data-quality status fields; (3) CSV quoting tests |
| E13-S04 | `universe` and `data` commands (universe list, init/backfill/update, status) | M1 | E13-S03, E06-S07, E05-S02, E14-S02 | M | Draft - Not Approved | - | (1) Commands drive the orchestrator with progress to stderr; (2) `data status` shows coverage, last update, quarantine counts and quality status; (3) fixture integration test |
| E13-S08 | `bars show` and `bars export` commands | M1 | E13-S03, E04-S05, E07-S05 | M | Draft - Not Approved | - | (1) Shows/exports raw bars for symbol and range in text/JSON/CSV; (2) output labelled RAW and carries per-bar/series quality status; (3) diagnostic inspection is allowed for UNTRUSTED data and says so; (4) unknown/delisted symbol gives a clear error |
| E13-S05 | `analyze <symbol>` command (indicators, 52-week high/low, support/resistance, breakouts) | M2 | E13-S03, E07-S06, E08-S08, E08-S09, E09-S08, E05-S07, E14-S04 | M | Draft - Not Approved | - | (1) Shows core indicators, rolling 52-week high/low with distances (explicit insufficient-history result where applicable), S/R, breakouts and data-quality status; UNTRUSTED data is refused, DEGRADED results are labelled per E07-S06; (2) records the dataset version in run history; (3) unknown/delisted symbol error; text/JSON/CSV as applicable |
| E13-S06 | `scan`, `rank`, `explain` commands | M3 | E13-S03, E10-S04, E10-S05, E11-S05 | M | Draft - Not Approved | - | (1) Run preset or typed scan, top-N, filters; (2) explain prints evidence, risks, quality status; (3) distinct exit codes for no-results vs error |
| E13-S09 | `analyze`: add core patterns and pattern quality score | M3 | E13-S05, E09-S14, E11-S06 | S | Draft - Not Approved | - | (1) Patterns listed with evidence score and disclaimer; (2) not-a-probability wording enforced; (3) 3 formats |
| E13-S07 | CLI golden output tests and help text | M3 | E13-S04, E13-S05, E13-S06, E13-S08, E13-S09 | M | Draft - Not Approved | - | (1) Snapshot tests per command and format; (2) help text reviewed for non-advice language; (3) shell completion is NOT part of v1 (deferred D-17) |


### E14 Platform: config, observability, run history, security (M1-M2; scheduling M5)
| ID | Title | MS | Depends on | Size | Status | PRs | Acceptance criteria |
|---|---|---|---|---|---|---|---|
| E14-S01 | ARCH (Light): configuration, observability, run history (`docs/architecture/platform-config-observability.md`) | M1 | E02-S01 | S | Draft - Not Approved | - | (1) Tier Light; topics 4,6,7,10,18; (2) config format, precedence, no-secrets policy; (3) log fields, run-history model incl. dataset hash; (4) Authorization and Acceptance recorded |
| E14-S02 | Configuration loading and validation | M1 | E14-S01, E02-S05 | M | Draft - Not Approved | - | (1) Straightforward defaults < file < env < flags precedence tested; (2) unknown keys rejected; (3) config hash; (4) no secrets in config files; no configuration abstraction layers |
| E14-S03 | Structured logging (slog) and run summaries | M1 | E14-S01 | M | Draft - Not Approved | - | (1) Leveled structured logs via Go `log/slog` with run ID; (2) simple timing/counter summary - no metrics framework; (3) no sensitive data logged (test) |
| E14-S04 | Run history table | M2 | E14-S01, E04-S02, E05-S09 | M | Draft - Not Approved | - | (1) Simple run-history table recording command, args hash, versions, dataset version, config hash, data-quality status, outcome (required for reproducibility); no separate audit infrastructure; (2) query last N runs; (3) migration included |
| E14-S05 | Scheduling helpers (launchd plist / cron snippet generation, catch-up logic) | M5 | E13-S04, E14-S02 | S | Draft - Not Approved | - | (1) Prints snippets only, never installs; (2) catch-up via calendar; (3) IST timing documented |
| E14-S06 | Security and supply-chain review | M1 | E14-S02, E06-S03 | M | Draft - Not Approved | - | (1) Dependency licence/vulnerability scan procedure (tool selected here); (2) secrets scan, data-dir permissions; (3) TLS verification enforced; (4) loopback-only binding checklist for the viewer (127.0.0.1; no 0.0.0.0 or external binding) |


### E15 Local build and documentation (M1 and M3; no architecture story; E15-S01 holds a short ADR)
Cross-platform release automation is Deferred (D-05).
| ID | Title | MS | Depends on | Size | Status | PRs | Acceptance criteria |
|---|---|---|---|---|---|---|---|
| E15-S01 | Local build script (developer machine only) with short ADR | M1 | E02-S03, E13-S02 | S | Draft - Not Approved | - | (1) ADR: versioning and CGO consequences from E04-S01 (cross-platform packaging explicitly out of scope); (2) local script builds a binary embedding version/commit; (3) no CI release workflow |
| E15-S02 | User documentation: quickstart and CLI reference | M3 | E13-S07 | M | Draft - Not Approved | - | (1) Quickstart from empty machine to first scan and first chart; (2) CLI reference checked against help; (3) disclaimer and data-source caveats prominent |
| E15-S03 | Methodology docs: indicator, pattern and scoring definitions | M3 | E08-S08, E09-S14, E11-S06 | M | Draft - Not Approved | - | (1) Formula and default for each core indicator/pattern; (2) known limitations and false-positive modes; (3) states evidence score is not a probability; (4) docs checked against registry (test) |
| E15-S04 | Data provenance, legal notice and third-party licence notices | M1 | E01-S09, E02-S02 | S | Draft - Not Approved | - | (1) Data-source terms summary with owner sign-off, non-advice notice; (2) dependency licence list; (3) users responsible for source ToS compliance |


### E16 Basic local chart viewer (M1 candlestick + volume; M2/M3 overlays); independent of any scanner dashboard
Local-only HTTP server bound to 127.0.0.1 (no external binding); no dependency on scanner or ranking.
| ID | Title | MS | Depends on | Size | Status | PRs | Acceptance criteria |
|---|---|---|---|---|---|---|---|
| E16-S01 | ARCH (Standard): local viewer and JSON API (`docs/architecture/viewer-api.md`) | M1 | E02-S01, E13-S01 | M | Draft - Not Approved | - | (1) Tier Standard; topics 1,4,6,8,10,13,17,18; (2) resources (symbols, bars, quality status; later overlays), reuse of the CLI result model; (3) v1 binds 127.0.0.1 only: no 0.0.0.0 or external binding, no remote access, authentication service or multi-user features; Host/Origin/CSRF/DNS-rebinding checks; (4) lightweight TypeScript front end (PREFERRED) served by the Go `net/http` server with embedded built assets; decide how build output and any lockfile fit the 400-line cap with no exclusions; (5) extension path to E18 without designing it; (6) Authorization and Acceptance recorded |
| E16-S02 | Charting library evaluation and ADR | M1 | E16-S01 | M | Draft - Not Approved | - | (1) Candidates scored on licence, size, offline operation, candlestick+volume+overlay support; TradingView Lightweight Charts is the PREFERRED candidate subject to licence and dependency review; (2) decision recorded (PROPOSED until owner accepts); (3) how the dependency is introduced under the 400-line cap with no exclusions (lockfile/bundle size); if impossible within policy, report the conflict to the owner - do not circumvent; (4) prototype <=400 lines |
| E16-S03 | Local server skeleton bound to 127.0.0.1 with security headers | M1 | E16-S01, E14-S06 | M | Draft - Not Approved | - | (1) Binds 127.0.0.1 only; there is no flag or setting for 0.0.0.0 or any external address, and non-loopback addresses are rejected by config validation (tests assert the listener address); (2) Host/Origin validation tests; (3) graceful shutdown |
| E16-S04 | API endpoints: symbols, raw bars, data-quality status | M1 | E16-S03, E04-S05, E07-S05, E05-S02 | M | Draft - Not Approved | - | (1) JSON matches CLI result schema incl. disclaimer and quality status; (2) pagination limits; (3) contract tests |
| E16-S05 | Viewer asset pipeline and page shell (embedded assets) | M1 | E16-S02, E16-S03 | M | Draft - Not Approved | - | (1) Works offline from the single binary; (2) shell with symbol search and disclaimer; (3) generated assets/lockfiles count toward the cap and are introduced only in compliant PRs per E16-S02's decision; (4) <=400 lines per PR |
| E16-S06 | Candlestick + volume chart view with quality badge | M1 | E16-S05, E16-S04 | M | Draft - Not Approved | - | (1) Candlestick and volume for a selected symbol/range, labelled RAW unadjusted; (2) data-quality badge and quarantined-bar markers; UNTRUSTED data is shown only as a labelled diagnostic view; (3) works offline |
| E16-S07 | API: indicator series, S/R zones, breakout markers | M2 | E16-S04, E08-S08, E09-S08, E07-S06, E05-S07 | M | Draft - Not Approved | - | (1) Endpoints return core indicators, zones, breakouts with quality status; (2) adjusted series offered only from confirmed actions and labelled; (3) contract tests |
| E16-S08 | Chart overlays UI (moving averages, Bollinger, S/R, breakouts) | M2 | E16-S06, E16-S07 | M | Draft - Not Approved | - | (1) Toggleable overlays; (2) quality status visible; (3) disclaimer visible |
| E16-S09 | Pattern markers with evidence score on chart | M3 | E16-S08, E09-S14 | S | Draft - Not Approved | - | (1) Core pattern markers with evidence score and not-a-probability label; (2) evidence list on click |


### E18 Advanced scanner dashboard (M5; post-v1)
| ID | Title | MS | Depends on | Size | Status | PRs | Acceptance criteria |
|---|---|---|---|---|---|---|---|
| E18-S01 | ARCH (Standard): advanced dashboard and scanner API (`docs/architecture/advanced-dashboard.md`) | M5 | E16-S01, E11-S01, E10-S01 | M | Draft - Not Approved | - | (1) Tier Standard; topics 1,4,6,8,10,13,18; (2) scans/rankings resources building on the E16 API; (3) Authorization and Acceptance recorded |
| E18-S02 | API endpoints: scans and rankings | M5 | E18-S01, E10-S06, E11-S06, E16-S04 | M | Draft - Not Approved | - | (1) JSON matches CLI schema; (2) pagination; (3) contract tests |
| E18-S03 | Scanner table with sort/filter and evidence drawer | M5 | E18-S02, E16-S06 | L | Draft - Not Approved | - | (1) Sortable/filterable table, evidence drawer, quality status, disclaimer; (2) works offline; (3) PR plan: PR1 table, PR2 drawer, each <=400 lines |


### E19 Watchlists and alerts (M5; post-v1)
| ID | Title | MS | Depends on | Size | Status | PRs | Acceptance criteria |
|---|---|---|---|---|---|---|---|
| E19-S01 | ARCH (Light): watchlists and alerts | M5 | E13-S01, E11-S01 | S | Draft - Not Approved | - | (1) Tier Light; topics 4,6,7,10,18; (2) local-only alert delivery (no external services); (3) Authorization and Acceptance recorded |
| E19-S02 | Watchlists: storage and CLI commands | M5 | E19-S01, E04-S02, E13-S03 | M | Draft - Not Approved | - | (1) Create/list/edit watchlists persisted with migration; (2) scan restricted to a watchlist; (3) tests |
| E19-S03 | Local alerts on watchlist scan results | M5 | E19-S02, E10-S06 | M | Draft - Not Approved | - | (1) Alert rules over scan results with data-quality status honoured; (2) terminal/file output only; (3) deduplicated and deterministic |


### E17 Deferred stories register (no active stories; nothing here may start or be depended on by a required story)
| D-ID | What | Old ID | Intended milestone | Rationale | Must be true before activation |
|---|---|---|---|---|---|
| D-01 | Cross-source data reconciliation | E07-S04 | M5+ (post-v1) | Needs two providers; v1 uses one | D-02 active; owner approves second source |
| D-02 | Second provider adapter | E06-S06 (part) | M5+ (post-v1) | Exactly ONE provider in M1-M3 (premature complexity) | Provider interface (E06-S02) accepted and stable; E01-S09 lists a viable second source; ToS reviewed |
| D-03 | Automatic provider failover and priority policy | E06-S06 (part) | M5+ (post-v1) | Needs D-02; adds failure modes | D-02 done; owner approves failure policy |
| D-04 | Declarative scan rule language / DSL | E10-S02 (part) | M5+ (post-v1) | Go-coded or typed scans suffice; extension point kept (AR5) | M3 scanner accepted; concrete need shown by real scan definitions; owner approves grammar |
| D-05 | Cross-platform release automation, packaging, CI release workflow | E15-S01 (part) | M5+ (post-v1) | M1-M3 need a local binary only | M3 done; owner wants distribution |
| D-06 | Full strategy backtesting (entries/exits, costs, portfolio) | E12-S02/S03 (part) | post-v1 | Basic signal validation (E12, M4) covers v1 | E12 accepted; owner approves backtest scope and costs model |
| D-07 | Intraday and live data, incl. feasibility note | E17-S01 | post-v1 | Out of v1; needs source and storage re-architecture | v1 stable; free-source ToS feasible; owner go-ahead |
| D-08 | Optional AI explanation layer note | E17-S02 | post-v1 | Analytics must stay deterministic without it | E11 accepted; owner request; privacy review |
| D-09 | Additional oscillators: ROC, Stochastic, CCI, Williams %R | E08-S04 (part) | M4 (deferred, optional) | Core set suffices for M2-M3 | E08-S08 done; owner picks which |
| D-10 | Additional trend/volatility indicators: WMA, Donchian, Ichimoku, Supertrend, VWAP-style (daily) | E08-S03/S05 (part) | M4/M5+ | Not core; VWAP-style is weak on EOD data | E08-S08 done; owner picks which |
| D-11 | Relative strength vs a benchmark index and index series ingestion (rolling 52-week high/low was promoted into v1: E08-S09) | E08-S07 (part) | M4 (deferred, optional) | Needs index data (E01-S07 outcome) beyond core | Index source viable; E05-S03 done |
| D-12 | Head and shoulders / inverse | E09-S10 | M4 (deferred, optional) | Complex pattern; core patterns first | E09-S14 done; labelled examples from owner |
| D-13 | Cup and handle | E09-S13 | M4 (deferred, optional) | Complex pattern | As D-12 |
| D-14 | Wedges, channels, rounding bottoms, pennants, harmonic patterns | E09-S12 (part), new | M4/M5+ | Complex/subjective patterns | As D-12; E12 stats show core patterns add value |
| D-15 | Dividend-adjusted / total-return series and analysis | new (v0.3) | post-v1 | Default series is split/bonus-adjusted; dividend data/evidence not required for v1 | v1 accepted; reliable dividend source evidenced; owner approves |
| D-16 | Instrument classes other than NSE EQ equities (SME, ETFs, REITs/InvITs, other series) | new (v0.3) | post-v1 | Universe is NSE EQ equities initially | v1 accepted; owner picks classes; per-class data and adjustment policy |
| D-17 | Shell completion and presentation polish for the CLI | E13-S07 (part) | M5+ (post-v1) | Functional commands and essential formats first | M3 CLI accepted; owner requests |


---

## 15. Risks and technical concerns
| # | Risk | Mitigation / story |
|---|---|---|
| R1 | No free source is legally usable, stable, or deep enough for bulk NSE history; terms may forbid automation | E01 spikes with hard-fail rule (reject sources whose terms prohibit the intended usage); owner acceptance E01-S09; kill-switch design E06-S01 |
| R2 | Corporate-action/symbol-change data unavailable or incomplete => wrong adjusted prices and false patterns | E01-S07, E05-S05 evidence-gated confirmation, E05-S08 flag-or-exclude policy, E07-S03 flag-only detection |
| R3 | Survivorship bias (delisted names missing) distorting scans/validation | E05-S03 point-in-time universe, E12 caveats, report caveats |
| R4 | Look-ahead bias in pivots, patterns, adjustment, revisions and validation | Signal lifecycle (section 10), E09-S04 truncation and immutability harness, E04-S04 revision times, E12-S01/S02 revision-visibility rule |
| R5 | CGO deployment/cross-compile friction or storage concurrency limits | CGO permitted; implications documented before selection (E01-S08); E04-S01 decision; local build only in M1-M3 |
| R6 | Source format drift breaks parsers silently | Contract tests, hard errors on unknown schema, fixtures (E06-S02/S05) |
| R7 | Pattern definitions subjective; low precision creates false confidence | Parameterised rules, labelled fixtures E09-S14, outcome stats E12 |
| R8 | Output perceived as investment advice | E11-S06 enforced disclaimer, wording checklist, E15-S04 |
| R9 | 400-line PR limit with no exclusions inflates story count; docs-heavy architecture stories | Tiered depth, docs split into as many PRs as needed, L-story PR plans |
| R10 | Individual architecture authorization/acceptance latency stalls the pipeline (no batch approvals) | Light/Standard tiers, parallel branches (see critical path); latency is excluded from effort units |
| R11 | An unapproved identity or destination is used | Installed local guards, mandatory CI identity check E03-S05, tag check E03-S06, section 3 |
| R12 | Memory/time budget missed for universe scan | Streaming design, E10-S07 benchmark, E08-S08 budgets |
| R13 | Float rounding differences vs reference platforms | Tolerance policy E08-S02, ADR E02-S02 |
| R14 | Corporate actions wrongly inferred from price/volume discontinuities | Detection flags only (E07-S03); CONFIRMED needs cited evidence or owner override (E05-S05); raw preserved (E04-S04); tests prove no auto-confirmation |
| R15 | Stale/incomplete/quarantined data silently produces trusted results | Ingest-time quarantine (E06-S07), analysis gate (E07-S06), UNTRUSTED exclusion and DEGRADED labelling in scans (E10-S04) |
| R16 | Heuristic score misread as probability of investment success | AR10, E09-S14, E11-S02, E11-S06 guard, E12-S03 separate empirical stats with sample sizes |
| R17 | Scope creep (extra providers, DSL, AI, intraday, exotic patterns, full backtesting, extra instrument classes) | Deferred register E17 with activation conditions; no required story may depend on deferred ones |
| R18 | Server-side required checks or branch protection may be unavailable on the hosting plan/visibility, leaving CI checks advisory | E03-S04 capability verification; limitation reported with an owner-controlled alternative; advisory checks never described as mandatory; manual verification procedure remains |
| R19 | Corrections, revisions or late-known corporate actions leak into historical evaluation | Revision/availability times (AR12), E04-S04/S05, E05-S06 knowledge time, E12 limitation statements |
| R20 | Front-end dependencies, lockfiles or bundles exceed the 400-line cap with no exclusions | E16-S02 decides how to introduce the charting dependency compliantly; if impossible, the conflict is reported to the owner - never circumvented (minification and splitting are prohibited) |
| R21 | The bootstrap sequence is mishandled (direct commits beyond the initial one, oversize baseline PR) | Section 2.1, E00-S06, G-BOOT |

## 16. Owner questions - status after baseline acceptance (2026-12-04)
Resolved: baseline acceptance as v1.0; E00-S06 authorization; the six narrowings and new deferrals; closure of E00-S02. Open only when triggered (nothing needs an answer now):
1. If E03-S04 finds that mandatory server-side checks are unavailable on the hosting plan/repository visibility, the exact limitation is reported and the owner chooses an alternative; no subscription is bought and no visibility changed without explicit owner approval.
2. If a required dependency (for example the charting library, E16-S02) cannot be introduced through compliant PRs under the 400-line cap with no exclusions, the affected story stops and the owner decides among reported alternatives.

## 17. Remaining genuine architecture and feasibility decisions (all PROPOSED / AWAITING their owning story)
Primary data provider and terms (E01-S09); storage engine SQLite vs DuckDB and CGO consequences (E01-S08, E04-S01); numeric representation (E02-S02); revision model details and current-revision rule (E04-S01); rights/merger/demerger policy details (E05-S01, E05-S08); data-quality thresholds (E07-S01); 52-week window - calendar vs trading-session approximation (E08-S01); scan definition format (E10-S01); DEGRADED ranking policy (E10-S01, E11-S01); CLI framework, Cobra preferred (E13-S01); charting library and front-end build approach (E16-S01, E16-S02); lint/static tools (E02-S04); vulnerability/licence tooling (E14-S06); identity-policy source for CI (E03-S01); server-side enforcement capability (E03-S04); Go version (E02-S02, current stable at that time).

## 18. Model usage
- Orchestrator: Sonnet 5.5 (this session; coordination, verification, this section). Tokens/cost not exposed to the agent.
- Planning worker (v0.1): 1 x Sonnet, medium effort. Reported usage: ~104.6k tokens, 2 tool calls, ~5.2 min.
- v0.2 revision worker: 1 x Sonnet, medium effort. Reported usage: ~174.9k tokens, 11 tool calls, ~9.0 min.
- v0.3 revision: performed directly in the orchestrator session with deterministic scripts; no workers or reviewers. Effort level of the session is not visible to the agent; token usage and cost not exposed.
- Baseline acceptance step (v1.0 promotion, final verification, bootstrap preparation): performed directly in the orchestrator session with deterministic scripts; no workers or reviewers.
- Opus / Haiku: not used. Dollar cost: not measurable from within the session; check /cost for the authoritative figure.

---
## Appendix A. History: v0.1 -> v0.2 change summary and ID mapping (retained for traceability)
**Changes by theme**
1. Milestones: backlog reorganised into M0-M5 (new MS column; every story has exactly one milestone); phase table replaced by milestone delivery with outcomes and exit criteria (section 12); full strategy backtesting, intraday/live, optional AI, multi-provider, failover, rule DSL, wider release automation, additional indicators and complex patterns moved to the Deferred register (E17), nothing silently removed.
2. PR enforcement: old GATED E03 stories un-gated; E03-S02 (PR-size check) immediately follows the skeleton E02-S03 in M0; E03-S05 (identity CI, mandatory) added; manual size verification procedure added (section 2); E00-S03 no longer re-asks approved items.
3. Architecture semantics: two owner gates (Authorization vs Acceptance), new statuses Authorized / In Review / Accepted; dependents wait for Accepted AND Done; tiered doc depth (Light/Standard/Deep) replaces the mandatory 18-heading checklist (kept as a menu) and the fixed "3 doc PRs" rule.
4. Dependencies: full audit and rewrite. CLI architecture (E13-S01) is generic and no longer depends on scanner/ranking; basic data commands in M1; basic browser viewer in M1 independent of any scanner dashboard (old E16 split into E16 viewer and E18 advanced dashboard); data-quality integrated into ingestion and analysis; no required story depends on a deferred story; E02-S01 no longer depends on any spike; critical path recomputed (section 12).
5. Data correctness: corporate actions are never inferred automatically (detection only FLAGS; CONFIRMED needs cited source evidence or recorded owner override); stale/incomplete/quarantined data is refused or labelled TRUSTED/DEGRADED/UNTRUSTED and the label propagates; raw prices preserved permanently, adjustment provenance stored, dataset version/hash recorded per analysis run.
6. Analytics priority: core vs deferred indicators and patterns; basic signal-outcome validation (E12, M4) added to proposed v1; score-is-not-a-probability requirement (AR10, AC in E09-S14, E11-S02, E11-S06, E12-S03/S04).
7. Premature complexity: no rule DSL, one primary provider, no failover, no AI/intraday architecture, local build only for M1-M3.
8. Governance: all v0.1 rules preserved; section 3 identity text preserved in full; Questions section rewritten; risks updated; section 18 updated.

**ID mapping (old -> new)**
| Old ID(s) | New |
|---|---|
| E00-S01..S05, E01-S01..S09, E02-S01..S06 | same IDs (E00-S03/S04/S05 reworded, E01-S09 and E02-S01 dependencies narrowed) |
| E03-S01..S04 | same IDs, un-gated, M0 (S02 PR-size check, S03 build/test/lint, S04 PR template); new E03-S05 identity CI |
| E04-S01..S06 | same IDs (M1) |
| E05-S01, S02, S04 | same (M1); E05-S03, S05..S08 same (M2); new E05-S09 |
| E06-S01..S05, S07 | same (M1); E06-S06 -> Deferred D-02 (second provider) and D-03 (failover) |
| E07-S01, S02, S05 | same (M1); E07-S03 same (M2, flag-only); E07-S04 -> D-01; new E07-S06 |
| E08-S01, S02, S06, S08 | same (M2); E08-S03 narrowed to SMA/EMA (WMA -> D-10); E08-S04 narrowed to RSI (ROC, Stochastic, CCI, Williams %R -> D-09); E08-S05 MACD + Bollinger (Donchian -> D-10); E08-S07 OBV, volume SMA, relative volume (52-week H/L and relative strength vs index -> D-11) |
| E09-S01..S05, S08 | same (M2); E09-S06, S07, S09, S11, S12, S14 same (M3); E09-S10 -> D-12; E09-S13 -> D-13; pennants (from S12) -> D-14 |
| E10-S01..S07 | same (M3); E10-S02 rescoped to typed scan definitions (rule DSL -> D-04) |
| E11-S01..S06 | same (M3, reworded for evidence score) |
| E12-S01..S03 | same IDs (now basic signal-outcome validation, required in M4); full strategy backtesting -> D-06; new E12-S04 |
| E13-S01..S04 | same (M1; E13-S01 decoupled from scanner/ranking); E13-S05 `analyze` (M2); E13-S06, S07 (M3); new E13-S08 (M1), E13-S09 (M3) |
| E14-S01..S03, S06 | same (M1); E14-S04 (M2); E14-S05 (M5) |
| E15-S01 | retitled local build script (M1); cross-platform release automation -> D-05; E15-S02, S03 (M3); E15-S04 (M1) |
| E16-S01..S03 | same IDs (basic viewer, M1); old E16-S04 -> E16-S04 (bars/quality API) + E16-S07 (overlay API) + E18-S02 (scans/rankings); old E16-S05 -> E16-S05/S06 (shell, candlestick), E16-S08/S09 (overlays), E18-S03 (scanner table); new E18-S01, E19-S01..S03 |
| E17-S01 | Deferred D-07 |
| E17-S02 | Deferred D-08 |
| Removed | none removed outright |

