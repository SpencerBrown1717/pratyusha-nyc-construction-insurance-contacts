# NYC-area construction insurance contacts (work in progress)

This is a partial list, not the 1,000 requested. It is built only from public sources and grows over time. Nothing here has been contacted.

## Current checkpoint: 605 contacts, 231 with a phone number (38%)

| File | Rows | With phone |
|---|---|---|
| nyc_developers_gcs.csv (developers, developer partners, GCs / construction managers) | 388 | 141 |
| nyc_developers_gcs_more.csv (second batch of developers/GCs/nonprofit housing developers from five more HPD RFP lists) | 62 | 0 |
| nyc_nonprofit_developers.csv (nonprofit housing developers that took part in NYC public development RFPs) | 58 | 0 |
| nyc_insurance_brokers_carriers_reinsurers.csv (surety and construction brokers, carriers, reinsurers) | 97 | 90 |
| conference_only_candidates.csv (not counted: adjacent trades, conference-only, and rows held for review) | 41 | n/a |

pratyusha_nyc_contacts_PARTIAL.csv is an older combined checkpoint and is superseded by the files above.

## How to read the rows

- Every email shown was printed next to that person's name in the cited source. Nothing was guessed.
- verification_level = person-level: a title or role was printed on the source. firm-level: the firm is a developer, builder or similar by its printed type or name, but the person's role was not printed. 407 rows are firm-level, mostly the developers and GCs who appear on NYC public development RFP contact lists. These people may not be the right decision maker.
- Phone numbers that say "firm main line" are the company switchboard, not the person's direct line. Other phones are as printed on the source.
- Locality: a printed NY, Long Island, Westchester or northern NJ office, an NYC branch or NY Metro region heading on the source, or participation in an NYC public development RFP.
- email_draft_unsent is empty on purpose. No outreach drafts have been written yet.
- Source dates vary (2023 to 2026). People change firms, so check before use.

## Known gaps

- Target is 1,000. Current count is 605.
- Phones: 231 of 605. A few firm main lines are out of area (for example Philadelphia).
- Carriers and reinsurers are thin (36 and 9).
- Some NJ broker rows are from the NASBP surety producer locator, with the listing URL in source_url.
