# Dec 8 2026 notes

800 rows, new source: NYC Department of Buildings "DOB License Info" open dataset (data.cityofnewyork.us, dataset t8hj-ruu2). Each row is an active licensee whose business email is printed on the city record. Name, firm, phone and email all come from that one record. Nothing is inferred.

- pratyusha_crm_2026-12-08_DOB_MATCHED_part01..21.csv: 800 rows. Tier "ADDRESS PRINTED BY CITY - ... local part matches licensee name". Free-mail addresses, role mailboxes and expired or inactive licences are excluded. At most 3 rows per email domain. All segments in this set are CORE (general contractors, construction superintendents, site safety, plumbing, rigging, fire suppression, oil burner, sign hanger).
- The name is the licensee on the record. The email is the business email the licensee filed, so the name is tied to the address by the city record, not by a firm website.
- Spot check: rows were built directly from the downloaded city dataset. 8 random rows were re-fetched from the city API and matched on email, status and surname (the API then throttled further checks).
- Left for later days: about 4,900 more matched or shared-mailbox rows, plus adjacent licensee types (filing representatives, special inspection agencies, elevator agencies, concrete labs).

Dec 7 follow-up: QA flagged charlie.sr@succorsafetyllc.com in the Dec 3 file. I re-fetched the cited page (succorsafetyllc.com/contact-us) on Dec 7 and the address is printed there, so the row stays as "ADDRESS ON FIRM SITE - name adjacency unconfirmed", which is how it was already labelled. The page does not name Charlie Watts beside it.

LinkedIn not searched. No mail was sent.
