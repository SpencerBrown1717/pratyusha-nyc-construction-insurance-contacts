# Pratyusha NYC + key-metro construction / insurance contacts

## Canonical import set (use this)
`pratyusha_crm_2026-12-01_final_part01.csv` through `..._final_part26.csv`. Same header in every file. 802 rows total (32 per file, part26 has 2). Built Dec 1, 2026. Import all 26 files; no row appears twice.

## Counts
- VERIFIED: 309 (117 from the NJ certified-business directory, 192 with the email printed on a firm page next to the name)
- INFERRED: 493 (unverified; email built from a confirmed colleague's pattern at the same firm; `email_basis` states it)
- Priority: 518 normal, 284 low (274 beyond 10 rows per firm, 10 with a printed office phone outside the target metros). Low rows are kept, not deleted.
- LinkedIn URL: 284 rows, only where a web search result matched the person's name and firm. Blank means not found, never guessed.

## Columns
person_id, first_name, last_name, full_name, title, organization, email, phone (published only), linkedin_url, linkedin_status, segment, city, state, verification_tier, email_basis, priority, source_url, source_note, blurb, call_script, date_added

## Superseded files (do not import)
- `pratyusha_crm_2026-12-01_part01..03.csv` (v1, first 109 verified rows, now in final set)
- `pratyusha_crm_2026-12-01_v2_part01..08.csv`, `_v3_part01..02.csv`, `_v4_part01..06.csv` (earlier checkpoints; contain non-person garbage rows and no priority column)
- `nyc_candidates_unverified.csv`, `nyc_developers_gcs.csv`, `nyc_developers_gcs_part2.csv`, `nyc_insurance_brokers_carriers_reinsurers.csv`, `conference_only_candidates.csv`: older Nov list, different schema, kept for history

No outreach has been sent. Free-mail and role mailboxes are excluded.
