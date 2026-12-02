# Dec 2 2026 batch (revised after QA round 2)

Canonical: pratyusha_crm_2026-12-02_part01.csv to part24.csv, 764 rows, all VERIFIED (individual email printed beside the name). None inferred.
- Firm cap enforced: max 10 rows per firm. The 114 rows over the cap moved to pratyusha_crm_2026-12-02_overflow_1..3.csv (not canonical, kept for reference).
- NJ state directory rows: source_url is now the per-record query https://data.nj.gov/resource/8anu-hsjm.json?email_address=<email>, which returns the printed state record.
- LinkedIn: 278 rows search-matched (name and firm in the profile headline). Three profiles that matched the same person name at two different firms (Asher Engel, Regina Badali, Alex Mckay) were blanked as unverified.
- Geography: 684 NJ, 80 elsewhere (NY 42, AZ 10, MA 10, CA 7, other). Titles read "(not printed)" where the source gave none.
- Dec 1 files remain canonical for Dec 1.
