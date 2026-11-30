# NYC construction-insurance contact list (work in progress)

Target: 1,000 NYC-area contacts for a construction-insurance firm (GCs, developers and development partners, brokers, carriers, reinsurers). **This is not at 1,000 and is not finished.**

## Status (computed from the CSVs, 2026-11-29)
- VERIFIED: 425 contacts, 223 with a phone number (52%). These are mixed-evidence, see the qualification_status column:
  - 211 person-level: the person's title or role is printed on the source (an RFP list, an official carrier sheet or a current firm team page).
  - 57 firm-level, where the same first and last name also appears on the firm's website (fetched 2026-11-29, page in firm_site_evidence). This is a screening match only: it is not bound to the email and not proof of current employment. Role not printed.
  - 157 firm-level only: the firm's type and NYC-area presence are confirmed (printed on the source, or on the firm's website), but this person's role and current employment are NOT checked. Many came from 2019-2025 NYC agency RFP contact lists.
- CANDIDATES: 186 more, NOT counted (nyc_candidates_unverified.csv). The firm's profession is only inferred from its name, or the person was not found on the firm's website. 27 have a phone.

## Files
- nyc_developers_gcs.csv: verified developers, GCs and nonprofit housing developers
- nyc_insurance_brokers_carriers_reinsurers.csv: verified brokers, carriers, reinsurers
- nyc_candidates_unverified.csv: uncounted candidates
- conference_only_candidates.csv: uncounted
- pratyusha_nyc_contacts_PARTIAL.csv: superseded, ignore.

## Notes
- Phones are as printed. Firm main lines are marked "not personal".
- Email drafts are intentionally empty. No outreach has been sent.
- Locality: printed NYC-area (NYC, Long Island, Westchester, NJ metro) office, an NY Metro region or market remit, or firm site reference to NYC-area work.
