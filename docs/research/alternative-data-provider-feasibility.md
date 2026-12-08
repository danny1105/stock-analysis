# Alternative data provider feasibility (story E01-S05)

Template version 1.0 (`data-source-evaluation-template.md`) | Evidence retrieved 2026-12-08 | Evaluator: Claude (Sonnet 5.5), planning agent | Weights/thresholds unchanged: yes

## 1. Executive summary
- **Upstox (investigated in detail): outcome UNKNOWN, promising.** Documented capabilities look compatible with the project: private-use historical retrieval, daily candles from January 2000, a long-lived read-only token and clear rate limits. Nothing is VERIFIED: the primary Upstox documents could not be read by the planning agent (direct fetches were not permitted), no authenticated test was run, and usage permission therefore stays unresolved. Per the template, GO/CONDITIONAL GO need C1-C3 VERIFIED, so the outcome is UNKNOWN. Documented feasibility is not operationally validated feasibility.
- **Zerodha and Dhan (screened only): disqualifier D2 indicated.** Both appear to charge a mandatory recurring fee for historical data. Investigation of both is terminated; formally UNKNOWN until a primary read confirms the fee (section 5).
- **Not investigated here (separate stories):** Yahoo-style endpoints (E01-S04) and NSE website endpoints (E01-S03, deprioritized by the owner).
- This is not provider selection (E01-S09 decides). No account was created, no credentials were requested, no purchase was made, no API request was sent to any provider, and nothing was downloaded.

## 1a. Owner decisions recorded (2026-12-08)
- The owner already has an Upstox account; account-specific eligibility for every documented feature is not assumed.
- Upstox account maintenance charges up to INR 354 per year are permitted. This allowance is **Upstox-specific**, not a general recurring-cost allowance; **mandatory paid market-data subscriptions remain prohibited**.
- Authenticated Upstox sample testing is **deferred**.
- Other free providers are investigated **before** selecting Upstox. No primary provider is selected (E01-S09 decides).
- Private, local-only usage and all existing compliance requirements are preserved.
- Policy note: these decisions refine the approved zero-recurring-cost wording. Any correction to `epic.md` needs a separately authorized, size-compliant governance change; none is made here.

## 2. Provider comparison
| | Upstox | Zerodha (Kite Connect) | Dhan (DhanHQ Data API) |
|---|---|---|---|
| Free access to daily history | Candle API stated available on all plans; API subscription and account opening shown as free | Free "Personal" plan excludes historical data | Trading API free; Data API is a paid subscription |
| Mandatory recurring data fee | Not indicated for data; broker AMC up to INR 354/yr permitted by the owner (4.3) | Indicated: about INR 500/month for historical data | Indicated: about INR 499/month + tax; a trade-activity waiver is mentioned but unconfirmed |
| Daily history depth | From January 2000 (documented) | Not examined | From inception (stated) |
| Adjusted for splits/bonus | Not established | Not examined | Stated adjusted (unverified) |
| Depth of review | Detailed (section 4) | Screened only | Screened only |
| Outcome | UNKNOWN | UNKNOWN (D2 indicated; terminated) | UNKNOWN (D2 indicated; terminated) |

## 3. Evidence index
All evidence is SECONDARY unless noted: search-engine summaries of provider pages; page text was not read directly and nothing below is labelled VERIFIED. Access date 2026-12-08.
| # | Source | Used for |
|---|---|---|
| U1 | https://upstox.com/developer/api-documentation/api-usage-policy/ (owner-supplied; NOT retrieved by the agent) | Usage permissions as reported by the owner |
| U2 | https://upstox.com/developer/api-documentation/v3/get-historical-candle-data/ | Candle API, instrument keys, limits |
| U3 | https://upstox.com/developer/api-documentation/rate-limiting/ | 50/s, 500/min, 2,000 per 30 min |
| U4 | https://upstox.com/developer/api-documentation/get-token/ and .../analytics-token/ | Token lifetime, Analytics Token |
| U5 | https://upstox.com/brokerage-charges/ | Account opening, API subscription, AMC |
| U6 | https://upstox.com/developer/api-documentation/backtesting/ and .../announcements/expired-instruments-api/ | Plan tiers (Plus applies to expired-contract endpoints) |
| U7 | community.upstox.com threads (usage permission, 403 errors, special-session discrepancy) | UNOFFICIAL user reports; not evidence of policy |
| Z1 | https://support.zerodha.com/category/trading-and-markets/general-kite/kite-api/articles/what-are-the-charges-for-kite-apis | Kite Connect plans and fee |
| D1 | https://dhan.co/support/platforms/dhanhq-api/what-are-the-available-api-subscription-plans-and-how-can-i-subscribe-to-them/ and related dhan.co support pages | Data API fee, adjustment note |

### 3a. Owner's documentation review (reported by the owner; NOT retrieved or authenticated by the planning agent)
Official pages supplied by the owner: API usage policy (U1), Analytics Token https://upstox.com/developer/api-documentation/analytics-token/, Historical Candle API V3 (U2), rate limits (U3), account charges https://upstox.com/open-demat-account/, brokerage charges (U5). The owner's independent review reports:
- private historical data retrieval permitted; persistent local storage and long-term retention permitted; private analytical processing and backtesting permitted;
- no separate exchange data licence required for permitted private API usage; public redistribution remains restricted;
- the read-only Analytics Token has a documented one-year validity and is advertised as free;
- historical candle retrieval supported; daily candles documented from January 2000; maximum ten-year daily window per request;
- standard account maintenance may be INR 354 annually including GST.
Classification: these are published capabilities as reported by the owner, recorded as ASSUMPTION (owner-reported) in the scorecard. They are not verified operational behaviour and no authenticated test has been run.

## 4. Upstox detailed findings
### 4.1 Usage-permission findings
| Question | Finding | Label |
|---|---|---|
| Private historical retrieval, local long-term storage, personal analysis/backtesting, no separate exchange licence for private use | Reported permitted by the owner's documentation review (section 3a), with public redistribution restricted; not retrieved or verified by the agent | ASSUMPTION (owner-reported) |
| Terms of Use on storage | An unofficial community reply quotes the Terms as barring copying, storing or distributing platform data for commercial or public purposes without written consent, and reads local private storage as acceptable. Staff confirmations were mentioned but not seen. | UNKNOWN (unofficial) |
| Whether the NSE data-sharing policy binds individual API users | Raised in community threads without an answer found | UNKNOWN |
| Market-wide scanning, derived analytical results | Not addressed in any evidence found | UNKNOWN |
| Automated retrieval | The API exists for programmatic use; automated historical pulls are the intended use | ASSUMPTION |
Conclusion: the owner's review supports private-use permission, but in this framework it stays owner-reported (not VERIFIED), and account-specific eligibility is not assumed; selection remains blocked until the permission evidence is recorded as quoted clauses with retrieval dates.

### 4.2 Authentication lifecycle (U4)
| Item | Finding | Label |
|---|---|---|
| Standard access token | Expires at about 03:30 the next day; no refresh token (staff statement reported); daily re-authentication would be needed | ASSUMPTION |
| Extended token | Mentioned for read-only prolonged use; validity not documented in what was found | UNKNOWN |
| Analytics Token | Read-only, GET-only, about one year validity, generated from the developer apps page; market data does not need a static IP; owner review: documented one-year validity, advertised free; availability for the owner's existing account is not assumed | ASSUMPTION |
| Unattended daily sync | Plausible with the Analytics Token (about yearly renewal) and not with the standard token; unsupported login automation is not proposed | ASSUMPTION |
| Reported problems | Community reports of HTTP 403 and Cloudflare errors with Analytics Tokens; unresolved in the threads | UNKNOWN |
| Brokerage account dependency | A developer app and account are required (account holder = the owner) | ASSUMPTION |

### 4.3 Cost findings (U5, U6)
- Account opening and API subscription are shown as free; AMC is shown as free the first year then about INR 300 + GST per year (a staff reply cites INR 75 + GST per quarter, which is the same INR 354 per year including 18% GST by arithmetic). **Owner decision (2026-12-08): maintenance charges up to INR 354 per year are permitted for Upstox only;** a mandatory paid market-data subscription remains disqualifying (D2). If actual mandatory charges on the owner's account exceed the allowance, D2 is reassessed. Actual account-specific charges are unverified. (ASSUMPTION)
- Historical Candle V3 is stated to be available on all plans; the paid "Plus" plan appears tied to expired-contract (derivatives) endpoints, not needed for equities. Plus price not found. (ASSUMPTION)
- No separate market-data licence fee found. (UNKNOWN)

### 4.4 Historical data capabilities (U2)
| Item | Finding | Label |
|---|---|---|
| NSE EQ coverage | Instrument keys use an `NSE_EQ` prefix followed by the ISIN; universe coverage unverified | ASSUMPTION |
| Daily history start | From January 2000 documented; per-instrument coverage not guaranteed | ASSUMPTION |
| Maximum range per request | Owner reports up to ten years of daily data per request; not confirmed by the evidence found | ASSUMPTION (owner-reported) |
| OHLCV, volume | Candles include volume (and open interest for derivatives); completeness unverified | ASSUMPTION |
| Raw vs adjusted, split/bonus/dividend handling | Not established | UNKNOWN |
| Corrections, publication timing | Not established; a community thread reports daily close/volume discrepancies on a 2025 special session | UNKNOWN |
| Delisted instruments, symbol changes | Instrument master is for current instruments; delisted/renamed coverage not established; keys are ISIN-based | UNKNOWN |
| Bulk vs per-instrument | One request per instrument; no bulk file found | ASSUMPTION |

### 4.5 Operational estimates (ASSUMPTIONS; theoretical capacity, not measured)
Limits (U3): 50/s, 500/min, 2,000 per 30 minutes per API per user; the 30-minute window binds. Planning rate with 20% headroom: 1,600 requests per 30 minutes (3,200/hour).
| Universe 2,500 instruments, daily candles | Requests (10-year range per request) | Requests (if only 1-year range allowed) | Time at planning rate (first / second column) |
|---|---|---|---|
| 1 year | 2,500 | 2,500 | about 0.8 h / 0.8 h |
| 5 years | 2,500 | 12,500 | about 0.8 h / 3.9 h |
| 10 years | 2,500 | 25,000 | about 0.8 h / 7.8 h |
| 15 years | 5,000 | 37,500 | about 1.6 h / 11.7 h |
Daily incremental update: about 2,500 requests (one per instrument; no bulk endpoint found) = about 0.8 h at the planning rate; fewer if only changed or watched symbols are updated. Exceeding limits may suspend access (reported), so pacing and bounded retries are required. Candle publication time after the close: UNKNOWN. The initial universe list and any delisted names are not covered by these counts.

### 4.6 Documented vs operationally validated
Documented (secondary or owner-reported): daily history from 2000, rate limits, token types, free API/account opening. **Not validated:** actual history per instrument, OHLCV accuracy, adjustment semantics, delisted coverage, token behaviour, error rates, real throughput.

## 5. Zerodha and Dhan screening
| Provider | Evidence (secondary) | Disqualifier | Decision |
|---|---|---|---|
| Zerodha | Free Personal plan excludes historical data; paid plan about INR 500/month includes it; older forum posts show other prices; a brokerage-based credit mechanism was mentioned | D2 indicated | Terminated; UNKNOWN until a primary read of Z1 confirms |
| Dhan | Data API (incl. historical) is a paid subscription, about INR 499/month + tax; an official support page title suggests a trade-activity waiver exists, its terms unseen; daily history stated from inception and adjusted | D2 indicated (a waiver tied to trading volume would not be zero-cost by itself) | Terminated; UNKNOWN until a primary read of D1 confirms |
Scorecards below use only the evidence already collected (no further research); weights per the template, ASSUMPTION capped at 2, UNKNOWN = 0. Free-tier limits: Zerodha free plan covers order/position APIs only (no market or historical data); Dhan Trading API is free, Data API paid, with up to 100,000 historical requests/day reported.
| ID | W | Zerodha | Dhan | Basis |
|---|---|---|---|---|
| C1, C2 | 12, 14 | 0 | 0 | terms unread (UNKNOWN) |
| C3 | 8 | 0 | 0 | D2 indicated: paid plan needed for historical data |
| C4 | 8 | 0 | 2 | Dhan: daily from inception stated (ASSUMPTION); Zerodha not examined |
| C5, C6, C8, C9, C10, C11, C12, C13, C14 | 52 combined | 0 | 0 | not examined (UNKNOWN) |
| C7 | 6 | 0 | 1 | Dhan: adjusted series stated, raw availability not established |
| Weighted score | 100 | 0.0 | 5.5 | heuristic only; D2 indicated overrides any score |

## 6. Scorecard - Upstox (template weights; ASSUMPTION caps at 2; UNKNOWN = 0)
| ID | Criterion | W | Score | Label |
|---|---|---|---|---|
| C1 | Licensing/terms | 12 | 2 | ASSUMPTION (owner-reported; primary text unread) |
| C2 | Automated retrieval/storage | 14 | 2 | ASSUMPTION |
| C3 | Monetary cost | 8 | 2 | ASSUMPTION (API and Analytics Token free; AMC within the owner allowance; account charges unverified) |
| C4 | Historical EOD availability | 8 | 2 | ASSUMPTION |
| C5 | NSE equity coverage | 8 | 2 | ASSUMPTION |
| C6 | OHLCV completeness/accuracy | 10 | 0 | UNKNOWN |
| C7 | Raw vs adjusted | 6 | 0 | UNKNOWN |
| C8 | Corporate actions/reference | 8 | 0 | UNKNOWN |
| C9 | Bulk vs per-symbol | 4 | 2 | ASSUMPTION |
| C10 | Rate limits/authentication | 4 | 2 | ASSUMPTION |
| C11 | Format stability | 4 | 1 | ASSUMPTION (V2 deprecated for V3) |
| C12 | Incremental updates | 3 | 2 | ASSUMPTION |
| C13 | Reliability/maintenance | 4 | 1 | ASSUMPTION (reported 403 issues) |
| C14 | Delisted/survivorship | 7 | 0 | UNKNOWN |
Weighted score = 32.5 / 100 (heuristic only; was 30.5 before the owner's cost decision). Critical criteria C4, C5, C6, C14 = 2, 2, 0, 0. Disqualifiers: D1 undetermined, D2 not indicated for data (AMC within the owner's INR 354/yr allowance; actual charges unverified), D3 not indicated, D4 not indicated.

## 7. Recommendation
- **Upstox: UNKNOWN (promising candidate, not an approved or selected provider).** Rule applied: C1-C3 are not VERIFIED (owner-reported in this framework). Even if the owner records the quoted clauses and retrieval dates so that C1-C3 can be VERIFIED, CONDITIONAL GO would still need score >= 55 and every critical criterion >= 2; C6 and C14 are UNKNOWN and need the deferred authenticated validation. The framework therefore does not support GO or CONDITIONAL GO now, and the score does not override unresolved evidence.
- **Zerodha, Dhan: UNKNOWN, terminated** on indicated recurring data fees.
- Per the owner's decision, other free providers are investigated before Upstox is selected: E01-S04 (Yahoo-style) is proposed next. Additional candidates beyond this story's shortlist of three need a separately authorized scope change. E01-S09 waits for the spikes' outcomes.

## 8. Authenticated validation procedure (DEFERRED by the owner 2026-12-08; not run)
Prerequisites (owner actions): record the quoted clauses from U1/U2/U3 and the Terms of Use with retrieval dates; the broker-charge question is decided (4.3); the owner's existing account and a developer app (Analytics Token availability for this account is not assumed); create an Analytics Token yourself and store it outside the repository (never in files, logs or fixtures). Minimal plan: (1) a handful of single-instrument daily requests across a recent session, an old session and a split/bonus date; (2) record status, row counts, fields, raw vs adjusted behaviour and gaps; (3) one delisted and one renamed instrument if resolvable; (4) log every request; stay far below the limits. Then re-score and re-evaluate.

## 9. Remaining uncertainties and next steps
Unresolved (none VERIFIED): actual account-specific charges; Analytics Token availability for the existing account; authenticated historical-candle access; actual instrument coverage; historical completeness; split and bonus adjustment semantics (also E01-S07); historical corrections; delisted securities; daily candle publication timing; operational reliability (reported 403 issues); permission evidence as quoted clauses with retrieval dates.
Next steps: E01-S04 (Yahoo-style) as the next proposed spike; E01-S07 for reference data; owner records permission clauses when ready; E01-S09 selects.
Owner decision: ____________________ (blank until the owner decides)
