# Pratyusha NYC + key-metro construction / insurance contacts

## Canonical import set (use this)
`pratyusha_crm_2026-12-01_final_part01.csv` through `..._final_part26.csv`. Same header in every file. 832 rows total (32 per file). Re-reviewed Dec 1, 2026 (afternoon). Import all 26 files; no row appears twice.

## Email verification (column `verification_tier`)
- VERIFIED, 648 rows: the email is printed on a public page (NJ certified-business directory, a firm team/contact page, or another public page found by search) beside the person's name, and the local part matches the name. `source_url` gives the page.
- INFERRED, 184 rows (unverified): email built from a pattern that matches at least 2 confirmed printed addresses at the same domain (and not outnumbered by a different pattern). Domain has an MX record (passive DNS lookup only). The address itself was not found printed. `email_basis` names the pattern and the confirmed colleagues.
- This review upgraded 44 inferred rows to verified, corrected 12 addresses to the printed form, dropped 265 inferred rows whose pattern had weak support (fewer than 2 confirmed colleagues or conflicting patterns), and backfilled 295 verified rows from firm pages.
- No mail was sent and no SMTP probing was done.

## Priority and LinkedIn
- Priority: 590 normal, 242 low (rows beyond 10 per firm, or a printed office phone outside the target metros). Low rows are kept, not deleted.
- LinkedIn URL on 214 rows, only where a web search result matched the person's name and firm. `linkedin_status` shows `not found` or `not searched` otherwise (the 295 backfilled rows were not searched yet).

## Columns
person_id, first_name, last_name, full_name, title, organization, email, phone (published only), linkedin_url, linkedin_status, segment, city, state, verification_tier, email_basis, priority, source_url, source_note, blurb, call_script, date_added

## Superseded files (do not import)
- `pratyusha_crm_2026-12-01_part01..03.csv` (v1), `_v2_part01..08.csv`, `_v3_part01..02.csv`, `_v4_part01..06.csv` (earlier checkpoints; contain non-person garbage rows)
- `nyc_candidates_unverified.csv`, `nyc_developers_gcs.csv`, `nyc_developers_gcs_part2.csv`, `nyc_insurance_brokers_carriers_reinsurers.csv`, `conference_only_candidates.csv` (older Nov list, different schema)

Free-mail and role mailboxes are excluded. No outreach has been sent.
