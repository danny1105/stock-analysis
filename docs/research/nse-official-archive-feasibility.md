# NSE official archives - feasibility findings (story E01-S02)

Template version 1.0 (`data-source-evaluation-template.md`) | Evidence retrieved 2026-12-08 | Evaluator: Claude (Sonnet 5.5), planning agent | Weights/thresholds unchanged: yes

## 1. Executive summary
- **Outcome: UNKNOWN, leaning NO-GO for automated retrieval.** Secondary evidence indicates NSE's Terms of Use prohibit "systematic or automated data collection" on or in relation to its website without express written consent, and that NSE sells EOD/historical data commercially. Permission for the intended usage (scripted download, local storage, bulk backfill, daily updates) is therefore **unresolved**, so per the template no provider selection and no sample requests are allowed.
- **No NSE request of any kind was made.** The one attempted read of the terms page was declined by the permission layer and was not worked around. All evidence is from web-search summaries of official pages, not from reading the pages. Nothing below is therefore VERIFIED.
- The official archive offerings do appear to include market-wide daily CM bhavcopy files in several formats, but coverage, fields, naming, adjustment status and history depth are **unverified** (section 4).
- **Owner review (2026-12-08):** the owner accepted the UNKNOWN outcome, supplied independent corroboration of the automation concern (section 2a), and stated that **direct automated NSE website retrieval is not approved**; applicability to public archive downloads remains unresolved. Completing this research story does not approve NSE as a data provider.
- This is not a decision (E01-S09 decides). It indicates that other candidates probably need investigation and that the owner has a permission question to resolve first (section 10).

## 2. Evidence index (all SECONDARY: search-engine summaries of the official page; page text not read directly)
| # | Official source (URL) | Used for |
|---|---|---|
| S1 | https://www.nseindia.com/static/nse-terms-of-use | Website terms: automated collection, reproduction |
| S2 | https://www.nseindia.com/static/website-policies | Copyright / storage on other sites |
| S3 | https://www.nseindia.com/static/nse-disclaimer | "Best effort" accuracy; research-data access limits |
| S4 | https://www.nseindia.com/static/market-data/nse-data-policy and https://nsearchives.nseindia.com/web/sites/default/files/inline-files/NSE_DataUsageandSharingPolicy.pdf | Market Data definition (incl. EOD/historical), redistribution |
| S5 | https://dotexdata.nseindia.com/OOG/TermsAndConditions/TermsofUse.pdf | NSE Data portal terms (same automation clause) |
| S6 | https://www.nseindia.com/static/market-data/eod-historical-data-subscription | Paid EOD/historical data channel |
| S7 | https://nsearchives.nseindia.com/web/mediaattachment/2026-03/NSE_Pricing_file_-_Domestic_clients_20260309171343.pdf | Price list (may be outdated) |
| S8 | https://www.nseindia.com/all-reports | Public report listing incl. CM bhavcopy variants |
| S9 | https://nsearchives.nseindia.com/content/press/Data_details_CM.pdf | "Historical Data Dissemination of Capital Market Segment ... from late 1995" |
| S10 | https://nsearchives.nseindia.com/web/sites/default/files/inline-files/Data%20list%20under%20NSE%20Data%20Sharing%20Policy%20for%20Research%20and%20Analysis_20250728.pdf | Research-data tiers (EOD historical >2GB chargeable) |
| S11 | https://www.nseindia.com/static/resources/forms-formats-members and the UDiFF guidance PDF under nsearchives.nseindia.com | UDiFF format documentation |
Access date for S1-S11: 2026-12-08. Search summaries noted that some indexed copies are about a year old and that clause numbering differs across results, so clause numbers are not cited.

### 2a. Owner-supplied independent review (NOT retrieved or verified by the planning agent)
The owner reports an independent review of the official documents below that corroborates the automation concern. These are recorded as supplied; this agent did not retrieve them.
| # | Document (URL as supplied) | Owner-reported relevance |
|---|---|---|
| O1 | https://betanseapi.nseindia.com/static/nse-terms-of-use | Website Terms of Use, clause 9 (automated collection) |
| O2 | https://dotexdata.nseindia.com/TermsAndConditions/TermsofUse.pdf | Historical data portal Terms of Use, clause 18 |
| O3 | https://betanseapi.nseindia.com/static/market-data/nse-data-policy | Data Sharing and Usage Policy |
| O4 | https://www.nseindia.com/static/market-data/eod-historical-data-subscription | Official EOD and historical data subscription |

## 3. Usage-permission findings
| Question | Finding | Label |
|---|---|---|
| Automated downloads / scraping | Quoted by the search summaries of S1 (and S5 for the NSE Data portal): "User is prohibited to conduct any systematic or automated data collection activities (including scraping, data mining, data extraction and data harvesting) on or in relation to our Website / Mobile Application." Other NSE sites repeat it with a written-consent exception. | ASSUMPTION (secondary quote), corroborated by the owner-supplied review O1/O2 - strongly indicates D1 |
| Does it cover the archive host (`nsearchives`) and static files? | Not determinable: "on or in relation to our Website" may or may not include archive file hosts. | UNKNOWN |
| Scheduled incremental downloads / bulk retrieval | Same clause; no documented permission found. | UNKNOWN (leaning prohibited) |
| Local persistent storage / processing | S2 says information may not be reproduced on or stored in another website without permission; storage on a private local machine is not addressed in the evidence found. | UNKNOWN |
| Personal technical analysis / derived results | No evidence found either way for private use; S4 defines Market Data to include end-of-day and historical data and restricts redistribution to what the subscription agreement allows. | UNKNOWN |
| Redistribution | Prohibited without agreement (S4); not intended by this project anyway. | ASSUMPTION |
| Public accessibility vs permission | Free reports are publicly listed (S8), but the terms treat access and automated collection separately; public availability is not treated as permission. | ASSUMPTION |
| Cost (D2) | A paid EOD/historical subscription exists (S6); a price sheet lists a CM EOD annual fee per site (S7, about INR 1,00,000/yr as summarised, may be outdated). Whether the free public reports suffice is not established; the research-data policy describes historical EOD as chargeable above 2GB (S10). Mandatory cost is not confirmed. | UNKNOWN (D2 possible) |

## 4. Archive inventory (what the evidence indicates; none verified by inspection)
| Item | Evidence | Label |
|---|---|---|
| CM UDiFF Common Bhavcopy Final (zip), CM Bhavcopy (PR.zip), CM Common Bhavcopy (csv) listed on the public All Reports page | S8 summary | ASSUMPTION |
| Legacy CM bhavcopy `cmDDMMMYYYYbhav.csv.zip` naming | 2023 circular summary | ASSUMPTION |
| Old bhavcopy files discontinued with effect from 2024-07-08 in favour of UDiFF (circular 62424 of 2024-06-12); summaries conflict on which segments (F&O/commodity vs CM) | S8 summaries | UNKNOWN for CM specifics |
| UDiFF file-format documents and sample files are published for members | S11 | ASSUMPTION |
| Exact UDiFF CM field names, ISIN/series/symbol fields, OHLCV fields, file naming/URL convention | Not found in any official text retrieved | UNKNOWN |
| Earliest available date of the free public archive | S9 describes dissemination "from late 1995" for the historical data product (not shown to be the free archive); an unofficial third-party script hints at 2007 paths (not evidence) | UNKNOWN |
| Raw vs adjusted prices | Not established | UNKNOWN |
| Market-wide vs per-security files | Bhavcopy is described as an end-of-day market-wide report; per-security price/volume/deliverable archives are listed separately | ASSUMPTION |
| Compression, trading-date representation, publication schedule, correction behaviour, holiday/non-trading-day behaviour | Not found | UNKNOWN |

## 5. Sample validation
**Not performed - and not permitted.** Usage permission is unresolved (section 3), and the template forbids sample requests until the terms are read and found to permit them. Request log: no HTTP requests were made to any NSE host. No data, no row counts, no schema differences, no instrument-level checks can be reported. Nothing was downloaded or committed.

## 6. Historical coverage findings
Continuous availability is **not established** and cannot be inferred. The documented facts are limited to: a CM historical data product described as covering "from late 1995" (S9, paid-product context unclear) and a 2024 format transition legacy -> UDiFF (S8). Format-change handling would therefore be required for any backfill (ASSUMPTION). Coverage must be measured, not assumed, if permission is ever granted.

## 7. Ingestion feasibility (assumes permission were granted)
| Capability | Assessment | Label |
|---|---|---|
| Market-wide daily ingestion | One file per trading day looks plausible | ASSUMPTION |
| Historical backfill | Depends on archive depth and format transition | UNKNOWN |
| Incremental daily update | Plausible if files publish after market close | ASSUMPTION |
| Idempotent ingestion / deterministic parsing | Achievable with content hashing; schema versions unknown | ASSUMPTION |
| Detect missing sessions / corrected files | Needs the trading calendar (E01-S07) and revision handling (E04-S01); source correction behaviour unknown | UNKNOWN |
| Reproducible datasets | Possible via stored raw files + hashes | ASSUMPTION |

## 8. Operational estimates (ASSUMPTIONS; no measurement, only for planning)
Assumptions: about 250 trading days/year; one market-wide file per day; 250 requests/year; about 0.1-0.3 MB compressed and 0.5-1.5 MB uncompressed per day (guessed, not measured).
| History | Requests | Compressed | Uncompressed |
|---|---|---|---|
| 1 year | ~250 | ~25-75 MB | ~125-375 MB |
| 5 years | ~1,250 | ~125-375 MB | ~0.6-1.9 GB |
| 10 years | ~2,500 | ~0.25-0.75 GB | ~1.3-3.8 GB |
| 15 years | ~3,750 | ~0.4-1.1 GB | ~1.9-5.6 GB |
Daily incremental: one file, about 0.1-0.3 MB compressed. Operational limits (rate limits, authentication, bot protection, availability windows): UNKNOWN.

## 9. Limitations and items for E01-S07 (not resolved here)
Corporate-action adjustment (a bhavcopy carries prices, not action records), symbol changes, delisted securities and survivorship bias, historical universe reconstruction, missing/suspended sessions, historical corrections, publication delays and format stability are all **UNKNOWN** for this source. They belong to E01-S07 (reference data) and to the revision model of E04-S01.

## 10. Scorecard (weights from the approved template; ASSUMPTION caps at 2; UNKNOWN = 0)
| ID | Criterion | W | Score | Label | Note |
|---|---|---|---|---|---|
| C1 | Licensing/terms | 12 | 0 | ASSUMPTION | secondary quote indicates a restriction |
| C2 | Automated retrieval/storage | 14 | 0 | ASSUMPTION | automated collection indicated as prohibited |
| C3 | Monetary cost | 8 | 0 | UNKNOWN | paid channel exists; free sufficiency unknown |
| C4 | Historical EOD availability | 8 | 1 | ASSUMPTION | late-1995 product mentioned; free depth unverified |
| C5 | NSE equity coverage | 8 | 2 | ASSUMPTION | CM bhavcopy listed; contents unverified |
| C6 | OHLCV completeness/accuracy | 10 | 0 | UNKNOWN | no inspection |
| C7 | Raw vs adjusted | 6 | 0 | UNKNOWN | |
| C8 | Corporate actions/reference | 8 | 0 | UNKNOWN | belongs to E01-S07 |
| C9 | Bulk vs per-symbol | 4 | 2 | ASSUMPTION | market-wide daily report |
| C10 | Rate limits/authentication | 4 | 0 | UNKNOWN | |
| C11 | Format stability | 4 | 1 | ASSUMPTION | 2024 format transition |
| C12 | Incremental updates | 3 | 2 | ASSUMPTION | daily files |
| C13 | Reliability/maintenance | 4 | 0 | UNKNOWN | |
| C14 | Delisted/survivorship | 7 | 0 | UNKNOWN | |
Weighted score = 10.5 / 100 (heuristic only). Critical criteria C4, C5, C6, C14 = 1, 2, 0, 0. The score is low because almost nothing is verified, and it plays no part in the outcome: D1 and D2 are undetermined.

## 11. Outcome and recommendation
- **Outcome: UNKNOWN** (template rule: a disqualifier is undetermined and C1-C3 are not VERIFIED). It is not recorded as NO-GO because the terms were not read directly, and not as GO. Evidence leans toward D1 (automated collection prohibited).
- **Viable as a primary automated source?** Not on current evidence. An official-archive source could become viable only if D1 and D2 are cleared.
- **Selection:** unresolved permission blocks selecting this source; E01-S09 decides.
- **Other providers:** yes, investigation of other candidates (the conditional spikes E01-S03 to S06, in the order set in the template) is warranted. Note E01-S03 (NSE website endpoints) falls under the same terms and is likely to hit the same clause. E01-S07 also depends on NSE-published reference data.

## 12. Open questions / conditions before provider selection
1. The owner's independent review (O1-O4) corroborates the automation clause for the website and the historical data portal. Still open: whether it covers public archive-file downloads and personal local storage; the owner records that determination.
2. If unclear, the owner decides whether to request written clarification or consent from NSE (the evidence names a written-consent route and a market-data contact); no outreach was made.
3. Confirm whether the free public reports are free of mandatory cost for this use (D2), and whether the paid channel is the only compliant automated path.
4. If permission is ever granted: measure format, depth, naming and fields with a minimal compliant sample, then re-score.
5. Pass the reference-data limitations (section 9) to E01-S07.
Owner decision: ____________________ (blank until the owner decides)
