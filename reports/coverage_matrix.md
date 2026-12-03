# Step 3 Coverage Matrix

**Batch:** `step3-admin-20261203`  
**Scope:** Candidate evidence in this run only. `found` means source-backed candidate or text mention exists; it does not mean approved, verified, or a complete inventory. `conflict` preserves the existing `Source Conflict` status for human review. `not_found` means no relevant candidate evidence was produced; it is not a claim that a facility does not exist.

Candidate facts and observations are stored only in the existing per-college research-batch artifacts. No authoritative collection was written. Campus values come from the batch manifest resolved through `campuses`; directory IDs remain separate.

| Directory ID | College | campus_id | Buildings (names/count) | Floors per building | Classrooms | Labs (names) | Seminar halls | Study areas/library | Equipment/devices |
|---:|---|---:|---|---|---|---|---|---|---|
| 1 | Sir M. Visvesvaraya Institute of Technology (Sir MVIT) | 11 | conflict (1 candidate records) | found (2 typed candidates) | found (70 typed candidates) | found (57 typed candidates) | found (text only; 70 Needs Review observations) | found (text only; 48 Needs Review observations) | conflict (2 candidate records) |
| 2 | R.V. College of Engineering | 5 | not_found | not_found | not_found | not_found | not_found | not_found | not_found |
| 3 | B.M.S. College of Engineering | 6 | conflict (6 candidate records) | conflict (8 candidate records) | found (17 typed candidates) | conflict (1 candidate records) | not_found | not_found | conflict (15 candidate records) |
| 4 | Ramaiah Institute of Technology | 59 | found (text only; 1 Needs Review observations) | not_found | not_found | found (text only; 10 Needs Review observations) | not_found | not_found | found (text only; 5 Needs Review observations) |
| 5 | PES University | 60 | not_found | not_found | not_found | not_found | not_found | not_found | not_found |
| 6 | Bangalore Institute of Technology | 61 | not_found | not_found | not_found | not_found | not_found | not_found | not_found |
| 7 | Dayananda Sagar College of Engineering | 62 | not_found | not_found | not_found | not_found | not_found | not_found | not_found |
| 8 | Nitte Meenakshi Institute of Technology | 9 | found (text only; 9 Needs Review observations) | found (text only; 2 Needs Review observations) | found (text only; 12 Needs Review observations) | found (text only; 29 Needs Review observations) | found (text only; 11 Needs Review observations) | found (text only; 20 Needs Review observations) | found (1 typed candidates) |
| 9 | Cambridge Institute of Technology | 63 | not_found | not_found | not_found | not_found | not_found | not_found | not_found |
| 10 | MVJ College of Engineering | 64 | not_found | not_found | not_found | not_found | not_found | not_found | not_found |
| 11 | New Horizon College of Engineering | 65 | found (text only; 7 Needs Review observations) | not_found | found (text only; 6 Needs Review observations) | found (text only; 83 Needs Review observations) | found (text only; 11 Needs Review observations) | found (text only; 4 Needs Review observations) | found (text only; 23 Needs Review observations) |
| 12 | CMR Institute of Technology | 66 | not_found | not_found | not_found | not_found | not_found | not_found | not_found |
| 13 | Dr. Ambedkar Institute of Technology | 67 | not_found | not_found | not_found | not_found | not_found | not_found | not_found |
| 14 | IIIT Bangalore | 68 | not_found | not_found | not_found | not_found | not_found | not_found | not_found |
| 15 | Christ University | 69 | not_found | not_found | not_found | not_found | not_found | not_found | not_found |
| 16 | Jain University | 45 | not_found | not_found | not_found | not_found | not_found | not_found | not_found |
| 17 | Bangalore University | 70 | not_found | not_found | not_found | not_found | not_found | not_found | not_found |
| 18 | St. Joseph's University | 71 | not_found | not_found | not_found | not_found | not_found | not_found | not_found |
| 19 | Mount Carmel College | 46 | not_found | not_found | not_found | not_found | not_found | not_found | not_found |
| 20 | NMKRV College for Women | 72 | found (text only; 6 Needs Review observations) | not_found | found (text only; 2 Needs Review observations) | found (text only; 1 Needs Review observations) | not_found | found (text only; 64 Needs Review observations) | found (text only; 1 Needs Review observations) |
| 21 | Vijaya College | 73 | not_found | not_found | not_found | not_found | not_found | not_found | not_found |
| 22 | National College | 74 | not_found | not_found | not_found | not_found | not_found | not_found | not_found |
| 23 | MES College | 75 | not_found | not_found | found (text only; 1 Needs Review observations) | found (text only; 1 Needs Review observations) | found (text only; 1 Needs Review observations) | found (text only; 1 Needs Review observations) | not_found |
| 24 | Seshadripuram College | 51 | not_found | not_found | not_found | not_found | not_found | not_found | not_found |

## Coverage totals

- Colleges represented: **24/24**
- Colleges with normalized candidate artifacts: **16/24**
- Candidate records across those artifacts: **6003**
- Candidate review-status counts: **{'Candidate for Import': 19, 'Needs Review': 5642, 'Parent Relationship Unconfirmed': 303, 'Source Conflict': 39}**
- Identity gate: **16 confirmed for research; 8 need clarification**. The unresolved colleges did not receive candidate artifacts.
- Legacy candidate rows have `extraction_timestamp: null` where their source snapshot did not contain a fetch time. Those timestamps were not fabricated. Current extraction observations retain extractor provenance and timestamps.
- Source records: 92 total; 38 latest retrievals succeeded, 53 failed, and 1 was not attempted. Latest failure reasons: 48 `robots_unavailable`, 3 `robots_denied`, 1 `response_too_large`, 1 `dns_failed`.
- Extraction: 27 successfully extracted HTML documents. One HTML source returned failed extraction. A PDF extraction stalled in the existing parser and was stopped. No PDF-derived candidate was produced from that stalled extraction.

## Human review notes

- Existing `Source Conflict` candidates remain conflicts; no values were reconciled or removed.
- Text-only mentions remain `Needs Review` and are shown separately from typed facility candidates.
- No candidate was approved or imported. Existing `Candidate for Import` values in pre-existing legacy evidence were preserved by the adapter; this run did not change their review decision.
- Multi-campus or directory/address mismatch cases remain at the identity gate. Resolve the exact campus before discovery can safely attribute observations.
