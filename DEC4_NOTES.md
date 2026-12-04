# Dec 4 2026 batch

Verified-source rows: pratyusha_crm_2026-12-04_part01.csv, 16 rows: 8 VERIFIED (email printed beside the name on a firm page) and 8 "ADDRESS PRINTED BY STATE - person name derived from first.last address, not printed" (NYS DBE directory, dataset pfeu-dsx6; confirm the name before use).
Inferred tier: pratyusha_crm_2026-12-04_INFERRED_part01..12.csv, 371 rows (first-name@firm-domain guess, about 50% base rate, MX-checked, NYC SBS names and firms, kept separate).
Total Dec 4: 387 rows, short of 800.

Why: the NYS DBE directory prints firm emails (453 construction/insurance firms) but no contact names. Crawling those firm sites found a printed name beside the address for only 8 firms. A deeper crawl of the SBS firm sites also found no new verified rows. Reserve of inferred candidates is now used up. No weak rows were added to reach 800.
