# Yahoo Finance feasibility (story E01-S04)

Template version 1.1 (`data-source-evaluation-template.md`) | Evidence retrieved 2026-12-08 | Evaluator: Claude (Sonnet 5.5), planning agent | Weights/thresholds unchanged: yes

## 1. Executive summary
- **Outcome: UNKNOWN, leaning NO-GO. Investigation terminated early.** Secondary evidence indicates Yahoo's Terms of Service prohibit collecting data from its services with automated tools (robots, spiders, scrapers) without Yahoo's express prior permission, and Yahoo's API terms prohibit automated means other than Yahoo's own APIs. No official Yahoo Finance historical-data API was found. Yahoo Finance data would therefore have to come from undocumented endpoints, which are the unofficial route open-source clients use. Disqualifier **D1 is indicated** (not VERIFIED: the primary pages were not read).
- Per the approved protocol, **no sample requests were made** and nothing was downloaded. Technical questions (coverage, adjustment semantics, history depth) were deliberately not researched further, because permission is unresolved and appears to be absent.
- Yahoo Finance is **not a viable primary automated source on current evidence**. This is not provider selection (E01-S09 decides). Upstox's UNKNOWN classification is unchanged.

## 2. Usage and licensing findings
| Question | Finding | Label |
|---|---|---|
| Automated historical retrieval | Main Terms of Service (US and Ireland versions, summarised) bar collecting data with automated tools such as robots, spiders or scrapers unless Yahoo gives express prior permission | ASSUMPTION (secondary summary), indicates D1 |
| Automated access outside Yahoo's own APIs | Yahoo API terms prohibit automated means other than the Yahoo APIs to collect Yahoo-related information | ASSUMPTION (secondary summary) |
| Official Yahoo Finance historical-data API | None found in the results; no documented REST interface, authentication model or rate limits found | UNKNOWN (absence of evidence) |
| Private analytical use, local persistent storage, retention, market-wide scanning, backtesting, derived results | No Yahoo clause found granting any of these for automated collection; one open-source project README describes the data as intended for personal use only and tells users to read Yahoo's terms for their rights | UNKNOWN |
| Underlying market-data licensing | Not established; exchange-sourced data is usually subject to separate redistribution rules | UNKNOWN |
| Personal-use permission vs automated-collection permission | Distinct questions: nothing found permits automated collection even for personal use | ASSUMPTION |
Public accessibility and the existence of an open-source client establish **no** permission. Community and project statements are not authoritative usage permissions.

## 3. API and Go integration feasibility
| Item | Finding | Label |
|---|---|---|
| Officially supported historical-data API | None identified | UNKNOWN |
| Documented REST interface / authentication / limits | None identified | UNKNOWN |
| Supported Go client | None identified; not searched further (terminated) | UNKNOWN |
| Unofficial / reverse-engineered interface | The widely used open-source `yfinance` project states it is not affiliated with Yahoo, uses Yahoo's publicly available (undocumented) endpoints, is for research, education and personal use, and notes Yahoo has changed/encrypted some web data since December 2022 | ASSUMPTION (secondary: project README) |
| Interface stability | Undocumented endpoints can change without notice | ASSUMPTION |
`yfinance` is not an official Yahoo product. No Python runtime or `yfinance` dependency is introduced or proposed, and no provider adapter was built.

## 4. Historical data capabilities
NSE EQ coverage, daily OHLCV, history depth, range per request, NSE symbol suffix conventions, raw vs adjusted prices, split/bonus/dividend semantics, corrections, delisted and renamed instruments, publication timing, rate limits and bulk retrieval were **not investigated** (investigation terminated on D1). All are UNKNOWN. Nothing is inferred from community reports.

## 5. Operational estimates and sample validation
- **Operational estimates: not produced.** Without permission and documented limits, any request counts or durations would be invented. (For scale, the Upstox estimates in the E01-S05 findings remain the only provider estimates.)
- **Sample validation: not performed.** Usage permission is unresolved, so the template forbids sample requests. No requests were made to any Yahoo host; nothing was downloaded or committed.

## 6. Comparison with Upstox (Upstox classification preserved: UNKNOWN, promising, not selected)
| Dimension | Yahoo Finance | Upstox (per E01-S05) |
|---|---|---|
| Usage permission for automated private use | Indicated prohibited; no permission found | Owner-reported as permitted for private use; primary text not recorded; UNKNOWN |
| Mandatory recurring cost | Not examined; free via undocumented endpoints (ASSUMPTION) | API free; account maintenance up to the owner-approved INR 354/yr allowance (Upstox only) |
| Authentication | None documented | Token required; Analytics Token advertised one-year read-only (owner-reported) |
| Official API support | None found | Documented API (V3 historical candles) |
| Historical depth | UNKNOWN | Daily from January 2000 documented |
| NSE EQ coverage | UNKNOWN | `NSE_EQ` instruments documented; coverage unverified |
| Data quality, corporate-action semantics | UNKNOWN | UNKNOWN |
| Automated synchronization | Not permitted on current evidence | Plausible with the Analytics Token (unvalidated) |
| Operational reliability | Undocumented endpoints: high change risk (ASSUMPTION) | Reported 403 issues; UNKNOWN |
| Go integration complexity | Unofficial interface only; no Go client identified | Documented REST; client not evaluated |

## 7. Evidence index (all SECONDARY: search-engine summaries; pages not read directly; nothing is VERIFIED)
| # | Source | Used for |
|---|---|---|
| Y1 | https://legal.yahoo.com/us/en/yahoo/terms/otos/index.html (and the Ireland version) | Terms of Service: automated tools prohibited without express permission |
| Y2 | https://legal.yahoo.com/us/en/yahoo/terms/product-atos/apitnc/index.html | API terms: automated means other than Yahoo APIs prohibited |
| Y3 | https://raw.githubusercontent.com/ranaroussi/yfinance/main/README.md (UNOFFICIAL project page) | Unaffiliated status, personal-use/educational intent, undocumented endpoints |
Access date 2026-12-08. Summaries noted that some indexed copies may be older than the live pages. Direct retrieval of Yahoo pages was not attempted: earlier direct page fetches were denied in this environment and are not repeated or worked around. No clause numbers are cited because primary text was not read.

## 8. Scorecard (template weights; ASSUMPTION caps at 2; UNKNOWN = 0)
| ID | Criterion | W | Score | Label |
|---|---|---|---|---|
| C1 | Licensing/terms | 12 | 0 | ASSUMPTION (restrictive, indicated) |
| C2 | Automated retrieval/storage | 14 | 0 | ASSUMPTION (prohibited, indicated) |
| C3 | Monetary cost | 8 | 1 | ASSUMPTION (free endpoints; no official offering) |
| C4 | Historical EOD availability | 8 | 0 | UNKNOWN |
| C5 | NSE equity coverage | 8 | 0 | UNKNOWN |
| C6 | OHLCV completeness/accuracy | 10 | 0 | UNKNOWN |
| C7 | Raw vs adjusted | 6 | 0 | UNKNOWN |
| C8 | Corporate actions/reference | 8 | 0 | UNKNOWN |
| C9 | Bulk vs per-symbol | 4 | 0 | UNKNOWN |
| C10 | Rate limits/authentication | 4 | 0 | UNKNOWN |
| C11 | Format stability | 4 | 1 | ASSUMPTION (undocumented endpoints; reported changes) |
| C12 | Incremental updates | 3 | 0 | UNKNOWN |
| C13 | Reliability/maintenance | 4 | 0 | UNKNOWN |
| C14 | Delisted/survivorship | 7 | 0 | UNKNOWN |
Weighted score = 3.0 / 100 (heuristic only). Critical criteria C4, C5, C6, C14 = 0, 0, 0, 0. Disqualifiers: **D1 indicated (not VERIFIED)**; D2, D3 not examined; D4 undetermined. The score plays no part in the outcome.

## 9. Recommendation and next steps
- **Yahoo Finance: UNKNOWN, leaning NO-GO** (rule: D1 undetermined at VERIFIED level, C1-C3 not VERIFIED). Not selectable; investigation terminated. A primary read of Y1 and Y2 by the owner confirming the prohibition would convert this to NO-GO; written permission from Yahoo would be needed to reopen it.
- No automated sample requests are justified; no further Yahoo research is recommended.
- Upstox remains UNKNOWN (promising, not selected). The owner decides whether another bounded provider investigation is justified (separately authorized scope) before E01-S09.
- E01-S07 (reference data) and E01-S09 (selection) are unchanged.
Owner decision: ____________________ (blank until the owner decides)
