# Invoice Billing Check Agent – Multi-Agent Invoice Processing

Automatically checks incoming supplier invoices: extracts the data, validates it, flags errors and proposes the booking.

<img width="1463" height="2020" alt="image" src="https://github.com/user-attachments/assets/3a6d353a-9201-4eae-8f65-2c17e5d0e777" />


# Rechnungsagent – Multi-Agent Invoice Processing for German SMEs

An agentic AI pipeline that takes incoming supplier invoices (PDF, scans, XRechnung/ZUGFeRD-style XML),
extracts and validates them, matches them against purchase orders and delivery notes, and only sends
real exceptions to a human. Built as a portfolio/demo project for the German Mittelstand ahead of the
B2B e-invoicing mandate (receiving since 2025, issuing from 2027 for >€800k revenue, from 2028 for all).

> All companies, people, VAT IDs and IBANs in `data/` are **fictional** and generated for testing.

## The problem (pitch in one sentence)
Accounts-payable clerks in small companies spend hours per week typing invoice data into DATEV/ERP,
checking totals and chasing price differences. This agent does the boring 80% and explains the 20%
it can't decide.

## Architecture

```
inbox/ ──► 1 Intake ──► 2 Extraction ──► 3 Validation ──► 4 Matching ──► 5 Approval ──► ledger (DB)
                                                                         │
                                                                         └──► human review queue
                                                     6 Reporting dashboard reads from DB
```

| # | Agent | Input | Output | Key checks |
|---|-------|-------|--------|-----------|
| 1 | Intake | email/folder | raw file + metadata | file type, e-invoice vs. PDF vs. scan |
| 2 | Extraction | file | `Invoice` JSON (schema in `src/schema.py`) | confidence per field |
| 3 | Validation | Invoice JSON | issues list | §14 Abs. 4 UStG mandatory fields, line/total arithmetic, VAT rates (19/7/0 %), duplicates, small-amount invoice rules (≤ €250) |
| 4 | Matching | Invoice + POs + delivery notes | match result | 3-way match: PO exists, price within tolerance, quantity ≤ delivered |
| 5 | Approval | all of the above | `auto_approve` / `review` + explanation | routing rules, plain-language reason |
| 6 | Reporting | DB | dashboard | throughput, time saved, error types, payment due dates |

Design principles:
- **Deterministic where possible, LLM where needed.** Arithmetic, VAT and matching are plain Python;
  the LLM does extraction from unstructured documents and writes explanations.
- **Every decision is explainable** – each issue has a code, a severity and a human-readable reason.
- **Measured against ground truth** – `data/ground_truth.json` lists the expected issues per invoice,
  so the pipeline gets a precision/recall score (great for the demo and for the CV).

## Tech stack (proposed)
- Python 3.11, Pydantic for schemas
- Claude API for extraction + explanations (tool use / structured output)
- `pdfplumber` for text PDFs, OCR fallback for scans, `lxml` for XML e-invoices
- DuckDB or Postgres as ledger; dbt models for the reporting layer
- Simple orchestration first (one Python pipeline), Airflow/Prefect later if time permits
- Dashboard: Streamlit or a published web dashboard
- GitHub Actions: tests + evaluation run on every push

## Repo layout
```
invoice-agent/
├── data/
│   ├── invoices/          # 20 sample invoices (PDF, XML, one scan)
│   ├── purchase_orders.csv
│   ├── delivery_notes.csv
│   ├── company.json       # the buyer ("our" company)
│   └── ground_truth.json  # expected extraction + issues per invoice
├── src/                   # agents (built from Week 1)
├── tests/
└── scripts/generate_samples.py
```


## Sample data overview
See `data/ground_truth.json`. The 20 invoices include clean cases and planted problems:
arithmetic errors, wrong VAT rate, missing VAT ID, duplicate invoice, price above PO, quantity above
delivery, missing PO reference, an EU reverse-charge invoice, a small-amount invoice, an English
invoice, a credit note, a scanned/rotated invoice and several XML e-invoices.


