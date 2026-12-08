# Data-source evaluation template and scorecard (story E01-S01)

Revision 1.1 (2026-12-08): disqualifier D2 amended by the owner-approved recurring-cost policy; scoring weights, thresholds and the other disqualifiers are unchanged. Revision 1.0: initial version.

Reusable framework for judging whether a free source can supply NSE historical end-of-day (EOD) data for this project. One findings note is written per candidate by copying section 8. This document makes **no claim about any specific provider**; every provider-specific statement belongs in that provider's own findings note.

## 1. Evidence labels
Every finding carries exactly one label and an evidence reference (URL + retrieval date, quoted text, or a request-log entry).
- **VERIFIED**: observed or quoted from a primary source, with URL and retrieval date.
- **ASSUMPTION**: believed but not verified; needs a follow-up check. Scores at most 2 (section 5).
- **UNKNOWN**: no evidence yet. Scores 0 and is listed under limitations.

Reliability, accuracy and stability claims need observed evidence (for example repeated fetches, or a spot-check against a second reference); never infer them from reputation.

## 2. Disqualifying conditions (checked first)
Any one of these makes the outcome **NO-GO**, whatever the score. If it cannot be determined, the outcome is **UNKNOWN**, never GO (fail closed).
| ID | Disqualifier |
|---|---|
| D1 | The terms prohibit the intended usage: automated retrieval, local storage/caching, or private analytical use. |
| D2 | A mandatory recurring market-data subscription cost, or any other mandatory recurring monetary charge (required paid tier, mandatory usage or account fees), is needed for the data the project requires. Optional paid tiers are recorded but never relied on. **Owner-approved exception (2026-12-08):** Upstox brokerage account maintenance charges up to INR 354 per year, inclusive of applicable taxes, are permitted. The exception applies exclusively to Upstox account maintenance; all other mandatory recurring charges remain disqualifying; a charge above the allowance needs a separate owner decision; the exception does not establish Upstox's viability or approve it as the primary provider. |
| D3 | Access requires bypassing technical controls (bot protection, rate or session limits) or unauthorised credentials. |
| D4 | The source cannot supply NSE EQ daily OHLCV history at all. |

Ambiguous, missing or unreadable terms are **UNKNOWN**. Permission is never assumed.

## 3. Request protocol (before any sample request)
1. Read the terms of use and any robots/API policy first; quote the relevant clauses with URL and date in the findings note.
2. Make a request only if the terms were read and found to permit it. If they do not clearly permit it, stop and record UNKNOWN or NO-GO.
3. Keep requests few, small and sequential (single requests, no parallel fetching, no bulk or full-history downloads), at a polite rate, with an honest client identity and no authentication or access-control circumvention.
4. Log every request (time, URL pattern, purpose, response status) in the findings note. Stop at the first block, challenge or rate-limit response; do not retry aggressively.
5. Do not commit raw downloaded data. Keep samples local and outside version control; commit only summaries and small excerpts the terms allow.

## 4. Criteria and weights
Weights are PROPOSED defaults (sum 100). They are fixed before the first spike and must not be changed after seeing results. D1-D4 are applied separately and are not weighted away.
| ID | Criterion | What to establish | W |
|---|---|---|---|
| C1 | Licensing and terms of use | Quoted terms; scope of permitted use; redistribution limits | 12 |
| C2 | Automated retrieval and local storage | Is scripted retrieval allowed? May data be stored and cached locally? | 14 |
| C3 | Monetary cost | Mandatory vs optional costs, free-tier limits | 8 |
| C4 | Historical EOD availability | Earliest date, gaps, daily granularity | 8 |
| C5 | NSE equity coverage | EQ symbols covered; symbol/ISIN mapping | 8 |
| C6 | OHLCV completeness and accuracy | Missing fields/days; spot-check against a second reference | 10 |
| C7 | Raw vs adjusted prices | Are raw prices available? Which adjustments are applied and documented? | 6 |
| C8 | Corporate actions and reference data | Symbol master, calendar, actions with a citable source record | 8 |
| C9 | Bulk vs per-symbol retrieval | Bulk files, per-symbol calls, request count for a full backfill | 4 |
| C10 | Rate limits and authentication | Documented limits; keys/login needed | 4 |
| C11 | Format stability | Evidence of format/schema changes over history | 4 |
| C12 | Incremental updates | Fetch only the latest day(s)? Publication timing | 3 |
| C13 | Reliability and maintenance | Observed availability; maintainer/operator activity | 4 |
| C14 | Delisted coverage and survivorship | Delisted/renamed instruments present? Survivorship limits | 7 |

## 5. Scoring
Score each criterion 0-4: **0** fails or prohibited; **1** poor; **2** acceptable with limits; **3** good; **4** strong. Rules: an ASSUMPTION caps the score at 2; UNKNOWN scores 0 and is flagged; scores need a VERIFIED evidence reference to exceed 2.
Weighted score = sum of (weight x score / 4), range 0-100. The score ranks candidates that have no disqualifier; **a high score never overrides a disqualifying condition** (section 2). Scores are decision-support heuristics, not guarantees of reliability or accuracy.
Critical criteria: C4, C5, C6, C14 (they decide whether the data is usable for the application at all).

## 6. Decision rubric
Apply in order; the first match wins.
| Outcome | Rule |
|---|---|
| **NO-GO** | Any disqualifier D1-D4 is VERIFIED, or the source is unsuitable or prohibited. |
| **UNKNOWN** | Any of D1-D4 is undetermined, or C1-C3 are not VERIFIED, or evidence is otherwise insufficient to decide. |
| **GO** | No disqualifier; C1-C3 VERIFIED permissive; weighted score >= 75; every critical criterion >= 3. |
| **CONDITIONAL GO** | No disqualifier; C1-C3 VERIFIED permissive; weighted score >= 55; every critical criterion >= 2; limitations written out with how each will be handled. |
| **NO-GO (score)** | Otherwise (below the CONDITIONAL GO bar). |
The thresholds (75 / 55 / 3 / 2) are PROPOSED defaults, set before any evidence is seen. The outcome is a recommendation; the owner decides (E01-S09). **UNKNOWN is never reported as NO-GO and never as GO.** A candidate whose licensing or usage permission is unresolved (UNKNOWN) cannot be selected as the primary provider until it is resolved.

## 7. Candidate priority and early termination
- **Method:** order candidates by promise using public information only (terms page, public documentation), never by trial: rate each High/Medium/Low on (a) how likely the public terms are to permit automated local use, (b) free access, (c) bulk historical availability, (d) adjustment and corporate-action information. Record the rating and its public source.
- **Order (ASSUMPTION, taken from the approved backlog and revisable by the owner):** official NSE archive files first (E01-S02); then, only if needed, the conditional spikes E01-S03 NSE website endpoints, E01-S04 Yahoo-style unofficial endpoints, E01-S05 other free APIs/aggregators, E01-S06 Go libraries (a tooling/supply-chain review, not a data source). These are candidates to investigate only; nothing is verified about any of them.
- **Early termination:** stop investigating further candidates when one reaches GO or CONDITIONAL GO with sufficient evidence and the owner accepts it. Skipped spikes are recorded "Not executed (early termination accepted by owner)". Reference data (E01-S07) and storage (E01-S08) are separate spikes.

## 8. Findings note template (copy per candidate)
```
# <candidate> - findings (story E01-Sxx)
Template version: 1.1 | Date: <YYYY-MM-DD> | Evaluator: <role> | Template weights unchanged: yes/no

## Terms (quote each clause: text, URL, retrieval date)
## Disqualifier check
| D1 | D2 | D3 | D4 |   each: Clear / Hit / Unknown  + evidence ref
## Request log (only if section 3 allowed requests)
| time | URL pattern | purpose | status |
## Criteria
| ID | Score 0-4 | Label | Evidence reference / notes |   (C1..C14)
Weighted score: <0-100>   Critical criteria (C4,C5,C6,C14): <scores>
## Outcome: GO | CONDITIONAL GO | NO-GO | UNKNOWN     (rule applied: <row of section 6>)
## Limitations and how each is handled (required for CONDITIONAL GO)
## Verified / Assumed / Unknown summary
## Residual risks and recommendation
## Owner decision: <blank until the owner decides>
```

## 9. Legal caution
This is a technical evaluation framework, **not legal advice**. Terms can change, and permission for personal use does not imply permission to redistribute. Record the retrieval date of every terms page and re-read it before any bulk use. If the terms are unclear, treat the result as UNKNOWN and let the owner decide, including whether to seek qualified advice. Sources whose terms prohibit the intended usage are rejected.
