# NYC-area construction insurance contacts (work in progress)

This is a partial list, not the 1,000 requested. It is built only from public sources and grows over time. Nothing here has been contacted.

## Current checkpoint (computed from the CSV files): 784 rows, 561 with a status of VERIFIED, 223 candidates

| qualification_status | Rows | With phone |
|---|---|---|
| Person-level: name, email (and title where printed) in one block on a current firm page | 354 | 326 |
| Name-screened: same first and last name appears on the firm's page, not bound to the email | 50 | 13 |
| Firm-only: firm is a developer, GC, broker, carrier or reinsurer by printed type, person's role unchecked (mostly 2019-2025 RFP lists) | 157 | 46 |
| Candidates: not counted (held for review, adjacent trades, name present only) | 223 | 44 |

The 561 is a mix of evidence levels, not 561 checked people. The checked-person count is 354.

| File | Rows |
|---|---|
| nyc_developers_gcs.csv | 192 |
| nyc_developers_gcs_part2.csv (same schema, continuation of the developers/GCs list) | 215 |
| nyc_insurance_brokers_carriers_reinsurers.csv | 154 |
| nyc_candidates_unverified.csv | 223 |

## How to read the rows

- Every email shown was printed next to that person's name in the cited source. Nothing was guessed.
- See the qualification_status column for each row's evidence. Phones marked "firm main line" are switchboards, not direct lines.
- Some person-level rows have no title printed (for example the TransRe casualty facultative contact list). The name, email and relevant team context are on the page.
- RFP-derived people (2019-2025) are not confirmed current. People change firms, so check before use.
- On 2026-11-29 every person-level row was re-checked against its cited pages. Rows whose email could not be reproduced were moved to candidates (not counted), and phones that could not be reproduced were removed.
- email_draft_unsent is empty on purpose. No outreach drafts have been written.

## Known gaps

- Target is 1,000. Checked-person count is 354.
- Insurance carriers and reinsurers are thin.
