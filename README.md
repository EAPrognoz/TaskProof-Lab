# TaskProof Lab — runnable episode examples

Small, reproducible Python examples accompanying practical office-automation videos from TaskProof Lab. Every input is synthetic tutorial data. The scripts use only the Python standard library and keep source CSVs unchanged; Episode 003 creates verified copies in a separate output folder when explicitly applied.

## Episodes

| Episode | Public video | What the example produces |
|---|---|---|
| [001 — Clean a messy sales CSV](episode-001/README.md) | [Watch Episode 001](https://youtu.be/uOKYgptAFs0) | Normalize sales rows, separate exact duplicates, quarantine conflicts and invalid rows, and calculate regional totals. Outputs include cleaned orders, review queue, duplicate log, cancellations, regional totals, and a row-reconciliation summary. |
| [002 — Reconcile two invoice CSV exports](episode-002/README.md) | [Watch Episode 002](https://youtu.be/m8r2VVzPmH8) | Compare two synthetic snapshots and separate unchanged, changed, previous-only, current-only, and review rows, with two-sided row accounting. |
| [003 — Plan file renames safely](episode-003/README.md) | [Watch Episode 003](https://youtu.be/i5x9uyzZqfI) | Validate a synthetic CSV rename plan, block collisions and unsafe/missing inputs, then optionally copy only validated rows while preserving originals. |
| [006 — Find overdue invoices](episode-006/TaskProof_Lab_EP006_Invoice_Aging_Guide_v3.zip) | [Watch Episode 006](https://youtu.be/73DhgRyiXK0) | Create a dated invoice aging report from synthetic CSV records. |
| [008 — Create a low-stock reorder shortlist](episode-008/README.md) | [Watch Episode 008](https://youtu.be/6HiphM1DgVU) | Check reorder rules, review invalid rows, and round suggestions up to whole packs; no order is placed. |
| [009 — Flag missing timesheet fields and overlaps](episode-009/README.md) | [Watch Episode 009](https://youtu.be/2goCMBc7JXE) | Validate fields within existing rows and identify overlapping shifts. |
| [049 — Calculate business-day due dates](episode-049/TaskProof_Lab_EP049_Business_Day_Companion_v2.zip) | [Watch Episode 049](https://youtu.be/jKyxjX-_N9I) | Calculate due dates excluding weekends and supplied closure dates. |
| [050 — Create an owner-by-deadline checklist](episode-050/TaskProof_EP050_Deliverables_Checklist_Companion_v2.zip) | [Watch Episode 050](https://youtu.be/x7iHFZz66BM) | Separate completed, open, and review tasks; flag overdue deadlines. |
| [051 — Turn site checks into an exception list](episode-051/TaskProof_Lab_EP051_Facilities_Exceptions_Companion_v2.zip) | [Watch Episode 051](https://youtu.be/PxvJjJ07c7g) | Distinguish confirmed issues from conflicting or incomplete site checks. |
| [052 — Compare equipment registers](episode-052/TaskProof_EP052_Equipment_Companion_v1.zip) | [Watch Episode 052](https://youtu.be/F1TbCDqLDZE) | Compare a register with a physical scan and identify missing or unlisted tags. |

## Requirements

- Python 3.9 or newer
- No third-party packages

For an episode linked to a ZIP, download and extract the archive first. Follow that episode's README, including its exact inputs, platform notes and output directory. For the unpacked examples, run the commands from their episode directories; use the included expected outputs to check the sample results.

## Synthetic data and interpretation

Names, identifiers, file contents, quantities, and dollar values are invented placeholders. They are not real customer or business records, and sample amounts are not financial claims. The summaries verify how these particular rows were classified; they do not establish that a real source export is complete or correct. Review the rules and outputs before adapting a script to a copy of a real file.
