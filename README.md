# CPA Automation Tool

An AI audit layer for QuickBooks Online. It checks how transactions are categorized, looks for matching receipts in Outlook, and flags likely mistakes with a suggested category and the reasoning behind it.

## Features

- **Transaction audits:** pulls bank and credit card transactions from QuickBooks Online and checks each category against the client's chart of accounts.
- **Receipt evidence:** searches Outlook for matching receipts and records which emails supported each decision.
- **Review before writing:** the web app only flags changes; nothing is written to QuickBooks until you apply it.
- **Excel audits:** upload a bank export and get it back with suggested categories, payees and reasoning.
- **Chrome extension:** shows suggested categories next to transactions on QuickBooks' For Review page.
- **Audit history:** every decision is logged with its reasoning.

## How it works

1. Transactions are pulled from QuickBooks and stored in SQLite as `pending`.
2. An LLM compares each one with the chart of accounts and any receipt emails, and returns a structured decision. Suggested categories must exactly match an account in the chart.
3. Correct transactions are marked `verified`. Flagged ones wait for review, and are marked `corrected` once applied.

Receipts are found in one of two ways. If `RECEIPTS_FROM` is set, recent emails from that one address are used. Otherwise, the tool searches the mailbox by amount and lets the model run up to three more searches.

Only QuickBooks `Purchase` transactions can be updated. Deposits and transfers are audited but not changed.

## Project structure

```
├── src/          # Core logic and command-line tool
│   ├── auditor.py    # Prompts, model calls and decision validation
│   ├── qbo.py        # QuickBooks Online: sign-in, transactions, updates
│   ├── outlook.py    # Outlook: sign-in and email search
│   ├── db.py         # SQLite schema
│   ├── models.py     # Decision model
│   ├── config.py     # Environment variables
│   └── cli.py        # Command-line tool
├── backend/      # FastAPI API used by the web app and extension
├── frontend/     # Next.js web app (Clerk sign-in, Tailwind)
├── extension/    # Chrome extension
└── docs/         # Privacy policy and EULA (GitHub Pages)
```

## Setup

Requires Python 3.11+ and Node.js. You also need developer credentials for QuickBooks Online, Microsoft Graph, Clerk and the LLM API.

```bash
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt -r backend/requirements.txt
cp .env.example .env    # then fill in your credentials
```

### Web app

```bash
uvicorn backend.main:app --reload --port 8001
```

Then follow [frontend/README.md](frontend/README.md) to start the frontend, and [extension/README.md](extension/README.md) to load the Chrome extension.

### Command line

```bash
python -m src.cli init-db
python -m src.cli add-client --firm-name "Acme LLC"     # prints the client ID
python -m src.cli qbo-connect --client-id 1
python -m src.cli outlook-connect --client-id 1
python -m src.cli qbo-sync-categories --client-id 1

python -m src.cli run --client-id 1 --dry-run           # audit without changing QuickBooks
python -m src.cli audit-excel --client-id 1 --file export.xlsx
```

> **Warning:** `run` without `--dry-run` writes corrections straight to QuickBooks, and without `--client-id` it runs for every client.

## Deployment

The backend runs on Fly.io and the frontend on Vercel. See [DEPLOY.md](DEPLOY.md). Pushing to `main` deploys both.
