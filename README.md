# Pratyusha NYC + key-metro construction / insurance contacts

Dec 1, 2026 build. 802 contacts in `pratyusha_crm_2026-12-01_final_part01..26.csv` (about 32 rows each; part26 adds 10 VERIFIED normal-priority NJ directory rows). These files supersede every other CSV dated 2026-12-01 (v1-v4 parts) and the older nyc_* files.

## Verification tiers (column `verification_tier`)
{'VERIFIED - individual email printed by NJ state directory beside contact name': 117, 'VERIFIED - individual email printed on firm page beside name (upgraded from inferred)': 192, 'INFERRED - unverified': 493}  (normal priority: 518, low: 284)
- VERIFIED: email is printed on a public page (NJ certified-business directory or a firm team page) and the local part matches the person's name.
- INFERRED: email built from the pattern of a confirmed colleague at the same firm. Untested. `email_basis` states the pattern and source colleague. Do not treat as confirmed.

## Priority (column `priority`)
{'normal': 508, 'low - printed office phone outside target metro': 10, 'low - firm cap (more than 10 rows from this firm)': 274}
Rows beyond about 10 per firm, or with a printed office phone outside the target metros, are marked low priority and kept.

## Other columns
person_id, names, title, organization, email, phone (published only), linkedin_url (search-matched only; blank otherwise), linkedin_status, segment, city, state, source_url, source_note, blurb, call_script, date_added.

No outreach has been sent. Free-mail and role mailboxes are excluded.
