# Dec 5 2026 notes

Total: 800 rows (37 verified-tier, 763 inferred). Inferred rows are in separate files and never mixed with verified-tier rows.

- pratyusha_crm_2026-12-05_CORE_part01.csv: 6 rows, construction trades from the NYC SBS directory. Address printed on the firm site and the local part matches the SBS contact name (VERIFIED where the name sits beside the address, otherwise "ADDRESS ON FIRM SITE - name adjacency unconfirmed").
- pratyusha_crm_2026-12-05_ADJACENT_part01.csv: 31 rows, same tiers, for adjacent firm types (architects and engineers, building services, property management, design).
- pratyusha_crm_2026-12-05_INFERRED_part01..26.csv: 763 rows, first-name@firm-domain guesses (about 50% base rate), MX-checked, one person per firm, no printed address found. Segment column marks CORE or ADJACENT.

New today: a "design (interior / landscape / specialized)" adjacent segment (NAICS 5414). It is adjacent to architects, but it is a judgment call beyond the earlier list and is labelled so it can be dropped.

The pool of NYC SBS firms with a website and a named contact in the construction, architect, engineer and property types is nearly used up. Verified-tier yield from crawling is low (about 3 to 4 percent of firms). 69 inferred rows remain in reserve.

LinkedIn is not searched on any Dec 5 row. Phone numbers come from the SBS directory. No mail was sent.
