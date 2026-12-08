# Pratyusha NYC + key-metro construction / insurance contacts

## Dec 4 2026 adjacent-relevance tier (separate files)

- `pratyusha_crm_2026-12-04_ADJACENT_part01..05.csv`: 138 rows (architects and engineers, property managers, building services and consulting). 69 VERIFIED, 69 "ADDRESS ON FIRM SITE - name adjacency unconfirmed". Segment starts with ADJACENT. Not core construction/insurance.
- `pratyusha_crm_2026-12-04_ADJACENT_INFERRED_part01..09.csv`: 275 rows, first-name@firm-domain guesses (about half will bounce), labelled INFERRED.
- With the 387 core rows above, Dec 4 totals 800. See `DEC4_ADJACENT_NOTES.md`.

## Dec 4 2026 batch (latest)

- `pratyusha_crm_2026-12-04_part01.csv`: 16 rows (8 VERIFIED, 8 with the address printed by the NYS DBE directory and the name read from the address; labelled).
- `pratyusha_crm_2026-12-04_INFERRED_part01..12.csv`: 371 rows, first-name@firm-domain guesses (about half will bounce), kept separate and labelled INFERRED.
- 387 rows total, short of 800. See `DEC4_NOTES.md`.

## Dec 3 2026 batch (latest)

- Files: `pratyusha_crm_2026-12-03_part01.csv` to `part12.csv`, 366 rows: 327 VERIFIED, 39 labelled "ADDRESS ON FIRM SITE - name adjacency unconfirmed". None inferred. Firm cap of 10 applied. 154 rows have a search-matched LinkedIn profile. See `DEC3_NOTES.md`.
- Inferred tier: `pratyusha_crm_2026-12-03_INFERRED_part01..14.csv`, 434 rows (first-name@firm-domain guesses, about half will bounce), kept separate and labelled INFERRED. Do not mix with the verified files.
- 71 rows are NYC contacts from the NYC SBS certified-business directory with an email printed on the firm site.

## Dec 2 2026 batch (latest)

- Files: `pratyusha_crm_2026-12-02_part01.csv` to `part24.csv`, 764 rows, all VERIFIED (individual email printed beside the name). None inferred. Firm cap of 10 enforced; the 114 extra rows are in `pratyusha_crm_2026-12-02_overflow_1..3.csv` (not canonical).
- NJ state rows: `source_url` is the per-record query on data.nj.gov. LinkedIn: 278 search-matched rows, others "searched, no verified match".
- Dec 1 files (`pratyusha_crm_2026-12-01_final_part01..26.csv`) remain canonical for Dec 1. See `DEC2_NOTES.md`.

## Canonical import set (use this)
`pratyusha_crm_2026-12-01_final_part01.csv` through `..._final_part26.csv`. Same header in every file. 823 rows total (32 per file, part26 has 23). Final cleanup Dec 1, 2026. Import all 26 files; no row appears twice.

## Email verification (column `verification_tier`)
- VERIFIED, 639 rows: the email is printed on a public page beside the person's name and the local part matches the name. `source_url` gives the page. Sources: NJ certified-business directory (117), firm team/contact pages (478), other public pages found by search (44).
- INFERRED, 184 rows (unverified): email built from a pattern that matches at least 2 confirmed printed addresses at the same domain and is not outnumbered by a different pattern. Domain has an MX record (passive DNS lookup only). The address itself was not found printed. `email_basis` names the pattern and the confirmed colleagues.
- No mail was sent and no SMTP probing was done.

## Priority, titles, LinkedIn
- Priority: 582 normal, 241 low (rows beyond 10 per firm, or a printed office phone outside the target metros). Low rows are kept, not deleted.
- Titles: 540 rows have a title printed on the firm page; the rest show "(not printed)".
- LinkedIn URL on 371 rows, only where a web search result matched the person's name and firm. `linkedin_status` shows `not found` otherwise.
- Organization names come from the firm's own site or the state directory.

## Columns
person_id, first_name, last_name, full_name, title, organization, email, phone (published only), linkedin_url, linkedin_status, segment, city, state, verification_tier, email_basis, priority, source_url, source_note, blurb, call_script, date_added

## Superseded files (do not import)
- `pratyusha_crm_2026-12-01_part01..03.csv` (v1), `_v2_part01..08.csv`, `_v3_part01..02.csv`, `_v4_part01..06.csv` (earlier checkpoints; contain non-person garbage rows)
- `nyc_candidates_unverified.csv`, `nyc_developers_gcs.csv`, `nyc_developers_gcs_part2.csv`, `nyc_insurance_brokers_carriers_reinsurers.csv`, `conference_only_candidates.csv` (older Nov list, different schema)

Free-mail and role mailboxes are excluded. No outreach has been sent.

## Dec 5 2026 (separate files)

800 rows: 37 verified-tier (CORE_part01, ADJACENT_part01) and 763 inferred (INFERRED_part01..26). Inferred rows are first-name@firm-domain guesses and are kept apart. See DEC5_NOTES.md.

## Dec 6 2026 (separate files)

800 rows in labelled adjacent segments: 83 verified-tier (ADJACENT_part01..03) and 717 inferred (INFERRED_part01..25). See DEC6_NOTES.md.

## Dec 7 2026 (separate files)

497 rows in labelled adjacent segments: 44 verified-tier (ADJACENT_part01..02) and 453 inferred (INFERRED_part01..16). See DEC7_NOTES.md for why the count is under 800.

## Dec 8 2026 (new source)

800 rows from the NYC DOB License Info open dataset: active licensee, business email printed on the city record, local part matches licensee name (DOB_MATCHED_part01..21). See DEC8_NOTES.md.
