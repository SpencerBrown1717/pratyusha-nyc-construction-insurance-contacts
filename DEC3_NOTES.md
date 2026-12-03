# Dec 3 2026 batch

Files: pratyusha_crm_2026-12-03_part01.csv to part12.csv, 366 rows. 327 are VERIFIED (individual email printed beside the name); 39 NYC SBS rows are labelled "ADDRESS ON FIRM SITE - name adjacency unconfirmed" (the address is printed on the firm site and its local part matches the contact name, but the name was not found beside it). None inferred. 9 rows were removed in QA where the local part did not match the contact first name (for example a different person at the same firm).
- Sources: NYC SBS certified-business directory (contact name and firm site; email printed on the firm site, 71 rows, source_url is the per-record query on data.cityofnewyork.us), NJ state directory (264 rows), firm pages in other metros (44 rows).
- Geography: NJ 264, NY 60, MA 31, AZ 13, IL 2. Firm cap of 10 applied.
- LinkedIn: 154 rows search-matched (name and firm in the profile headline); the rest searched, no verified match. Titles read "(not printed)" where the source gave none.
- Shortfall against 800 is deliberate: no weak or inferred rows were added.

NYC SBS rows now cite the exact firm page where the address was found (email_basis and source_note). QA round 3 removed 4 more NYC rows whose address could not be re-found on any crawled page.
