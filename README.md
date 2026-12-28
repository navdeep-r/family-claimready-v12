# Family ClaimReady v12

Family ClaimReady is a first-level packet check for a single adult EPF nominee and helpers. It compares a claim form with supporting member, death, nomination, identity and bank records for missing, mismatched or unreadable information. It does not file a claim, decide entitlement, detect forgery or predict EPFO's decision. Minors and multiple nominees need a person.

Use synthetic specimens only. Do not upload real Aadhaar, PAN, bank or medical records. The six records in this test set are not an official EPFO document list.

## Import and execution

Sign in at https://playground.bharatgen.com, open Build your own workflow and select Import. Choose `final-v12.json`. From `synthetic-tests/`, upload a case's `-form.pdf` as Your claim form and `-docs.pdf` as Your documents. Both are needed; the documents file should have at most six pages. Select Run it live, inspect All results and download JSON.

A pass is not claim acceptance. A failure needs action; a warning calls for human review. Inspect results and source pages before acting.

## Files and evaluation

`synthetic-tests/` contains K01–K20 form/docs pairs. `expected-fresh.csv` is the pre-run key. `results-v12-fresh.csv`, `metrics-fresh-v12.txt` and `evaluation-runs/` contain results and run evidence. `evaluation-lock.txt` records the freeze. `Family-ClaimReady-v12-writeup-revised.pdf` is the two-page write-up.

On the locked 20-case fresh synthetic set, v12 matched status in 16/20 and status plus reasons in 11/20. Three of six correct packets passed; one of 14 problem packets incorrectly passed. K03 was a false READY.

Expected outcomes were written and the workflow frozen and hashed before runs; the first completed run counted. This was not blind: the same AI made the packets and workflow. Run-to-run variation is unmeasured, and these synthetic tests do not establish real-world performance.