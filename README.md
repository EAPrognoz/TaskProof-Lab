# TaskProof Lab — runnable episode examples

Small, reproducible examples accompanying practical office-automation videos from TaskProof Lab. Every input is synthetic tutorial data. The Python scripts use only the standard library and keep source CSVs unchanged; Episode 003 creates verified copies in a separate output folder when explicitly applied. Episodes 053, 054, 056, 057, 058, and 059 use LibreOffice Writer, a local browser, and Google Sheets.

## Episodes

| Episode | Public video | What the example produces |
|---|---|---|
| [001 — Clean a messy sales CSV](episode-001/README.md) | [Watch Episode 001](https://youtu.be/uOKYgptAFs0) | Normalize sales rows, separate exact duplicates, quarantine conflicts and invalid rows, and calculate regional totals. Outputs include cleaned orders, review queue, duplicate log, cancellations, regional totals, and a row-reconciliation summary. |
| [002 — Reconcile two invoice CSV exports](episode-002/README.md) | [Watch Episode 002](https://youtu.be/m8r2VVzPmH8) | Compare two synthetic snapshots and separate unchanged, changed, previous-only, current-only, and review rows, with two-sided row accounting. |
| [003 — Plan file renames safely](episode-003/README.md) | [Watch Episode 003 (HD)](https://youtu.be/zCtjZF3oX9s) | Validate a synthetic CSV rename plan, block collisions and unsafe/missing inputs, then optionally copy only validated rows while preserving originals. |
| [004 — Create a daily action digest](episode-004/TaskProof_EP004_Daily_Action_Digest_Companion_v1.zip) | [Watch Episode 004](https://youtu.be/CBQ9dTwMuF8) | Generate a local HTML action digest and a CSV review queue from synthetic tasks. |
| [005 — Validate a project intake CSV](episode-005/TaskProof_EP005_Project_Intake_Companion_v1.zip) | [Watch Episode 005](https://youtu.be/zc5XH6Wd6zk) | Validate required intake fields, dates, priority and unique IDs; write clear and review reports. |
| [006 — Find overdue invoices](episode-006/TaskProof_Lab_EP006_Invoice_Aging_Guide_v3.zip) | [Watch Episode 006](https://youtu.be/73DhgRyiXK0) | Create a dated invoice aging report from synthetic CSV records. |
| [007 — Compare two inventory snapshots](episode-007/TaskProof_EP007_Inventory_Comparison_Companion_v1.zip) | [Watch Episode 007](https://youtu.be/Y5vXiVv4_0k) | Compare matching SKU/location keys and hold duplicate or invalid rows for review. |
| [008 — Create a low-stock reorder shortlist](episode-008/README.md) | [Watch Episode 008](https://youtu.be/6HiphM1DgVU) | Check reorder rules, review invalid rows, and round suggestions up to whole packs; no order is placed. |
| [009 — Flag missing timesheet fields and overlaps](episode-009/README.md) | [Watch Episode 009](https://youtu.be/2goCMBc7JXE) | Validate fields within existing rows and identify overlapping shifts. |
| [045 — Reconcile invoice payments](episode-045/TaskProof_EP045_Invoice_Payment_Reconciliation_Viewer_v3.zip) | [Watch Episode 045](https://youtu.be/sv5qKlmwM-0) | Calculate invoice balances and review duplicate, conflicting, or whitespace-colliding payment IDs; no reminders are sent. |
| [049 — Calculate business-day due dates](episode-049/TaskProof_Lab_EP049_Business_Day_Companion_v2.zip) | [Watch Episode 049](https://youtu.be/jKyxjX-_N9I) | Calculate due dates excluding weekends and supplied closure dates. |
| [050 — Create an owner-by-deadline checklist](episode-050/TaskProof_EP050_Deliverables_Checklist_Companion_v2.zip) | [Watch Episode 050](https://youtu.be/x7iHFZz66BM) | Separate completed, open, and review tasks; flag overdue deadlines. |
| [051 — Turn site checks into an exception list](episode-051/TaskProof_Lab_EP051_Facilities_Exceptions_Companion_v2.zip) | [Watch Episode 051](https://youtu.be/PxvJjJ07c7g) | Distinguish confirmed issues from conflicting or incomplete site checks. |
| [052 — Compare equipment registers](episode-052/TaskProof_EP052_Equipment_Companion_v1.zip) | [Watch Episode 052](https://youtu.be/F1TbCDqLDZE) | Compare a register with a physical scan and identify missing or unlisted tags. |
| [053 — Compare document versions](episode-053/TaskProof_EP053_Practice_LibreOffice_v3.zip) | [Watch Episode 053](https://youtu.be/8SdcCQZuAYQ) | Use LibreOffice Writer to compare two fictional DOCX documents without overwriting the originals. |
| [054 — Convert UTC timestamps to local dates](episode-054/EP054_Event_Log_Practice_v3.zip) | [Watch Episode 054](https://youtu.be/vZxA4iEWn3Q) | Compare fixed-offset local dates, retain UTC ordering, and download a CSV; no time-zone or DST lookup. |
| [055 — Draw weekly orders chart](episode-055/EP055_Weekly_Orders_Practice_v2.zip) | [Watch Episode 055](https://youtu.be/kDWhW7Kpivw) | Compare complete and partial weeks with synthetic daily orders and a review queue. |
| [056 — Preserve leading zeros in CSV imports](episode-056/EP056_Practice_v1.zip) | [Watch Episode 056](https://youtu.be/ahFo24DUImQ) | Compare two Google Sheets import settings, preserve distinct employee IDs, and convert only expense amounts with VALUE. |
| [057 — Export a complete Google Sheets PDF](episode-057/EP057_Practice_v1.zip) | [Watch Episode 057](https://youtu.be/pDibW4ga6Z0) | Compare selected-cells and current-sheet exports, preserve the Next Action column, repeat headers and verify the final saved PDF. |
| [058 — Fix a pivot table that hides new categories](episode-058/EP058_Practice_v1.zip) | [Watch Episode 058](https://youtu.be/83S8TMb8xeY) | Compare a saved value list with a prefix condition, prove pivot updates, and verify that new in-range locations appear automatically. |
| [059 — Catch duplicate SKUs before XLOOKUP returns a price](episode-059/README.md) | Publication pending | Compare first-match results across source row orders and use COUNTIF to hold duplicate SKUs, distinguish missing and blank keys, and preserve zero prices. |

## Requirements

- Python 3.9 or newer for most Python examples; use the episode-specific minimum (EP055 requires Python 3.11+).
- No third-party Python packages.
- EP053: LibreOffice Writer; EP054: a modern desktop browser; EP056, EP057, EP058, and EP059: Google Sheets.

For an episode linked to a ZIP, download and extract the archive first. Follow that episode's README, including its exact inputs, platform notes and output directory. For the unpacked examples, run the commands from their episode directories; use the included expected outputs to check the sample results.

## Synthetic data and interpretation

Names, identifiers, file contents, quantities, and dollar values are invented placeholders. They are not real customer or business records, and sample amounts are not financial claims. The summaries verify how these particular rows were classified; they do not establish that a real source export is complete or correct. Review the rules and outputs before adapting a script to a copy of a real file.
