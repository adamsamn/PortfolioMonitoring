# Portfolio Dashboard

Interactive Streamlit dashboard for tracking a personal investment portfolio
sourced from a Google Sheet. Pulls live data via the Google Sheets API,
cleans and categorizes positions, and renders breakdown charts and a
time-series chart using Plotly. A second page updates the sheet from the
Trading 212 API, and two command-line scripts add transactions to it.

## Features

- Syncs with a Google Sheet via service-account API access.
- Charts total portfolio value over time from the "History" tab, which a
  weekly Google Apps Script fills (the app never writes to that tab).
- Cleans raw text and currency strings into numeric values, filters out sold
  positions, and groups holdings by Provider, Asset Class, and ISA status.
- Pie charts for asset-class allocation, ISA vs. non-ISA split, equity
  weights, and a line chart for total value over time.
- Target vs actual allocation table, with the amount needed to reach each
  target and the expected return of the portfolio.
- Trading 212 update page: previews changes from the API, and writes them to
  the sheet only when you click the button.

## Project structure

```
PortfolioMonitoring/
├── Googlesheets.py                  # Streamlit app (entry point)
├── pages/
│   └── T212_update.py               # Streamlit page: update from Trading 212
├── t212_api.py                      # Trading 212 API code used by that page
├── import_t212.py                   # Imports Trading 212 CSV exports
├── add_transactions.py              # Adds rows from broker documents
├── requirements.txt                 # Python dependencies
├── README.md
├── CLAUDE.md                        # Project notes for AI assistants
├── .claude/skills/                  # Step-by-step procedures for AI assistants
├── .gitignore
└── .streamlit/
    └── secrets.toml.example         # Template — copy to secrets.toml
```

## Setup

### 1. Install dependencies

```bash
pip install -r requirements.txt
```

### 2. Create a Google Cloud service account

1. Go to <https://console.cloud.google.com/>, create a project (or pick an
   existing one).
2. Enable the **Google Sheets API** for the project.
3. Under *IAM & Admin → Service Accounts*, create a new service account.
4. Open the service account, go to *Keys → Add Key → Create new key →
   JSON*. A JSON file will download — keep it private.

### 3. Share your sheet with the service account

Open your Google Sheet, click **Share**, and add the service account's
`client_email` (it looks like
`name@your-project.iam.gserviceaccount.com`) as an Editor.

### 4. Configure secrets

Copy the template:

```bash
cp .streamlit/secrets.toml.example .streamlit/secrets.toml
```

Open `.streamlit/secrets.toml` and fill in the values from the JSON file
you downloaded in step 2 — every field maps 1:1. Also set `sheet_id` to
the long string in your sheet's URL between `/d/` and `/edit`.

For the Trading 212 update page, also fill in `[t212_gia]` (general account)
and `[t212_isa]` (ISA) with an API key and secret for each account, created in
Trading 212's API settings. The page only reads from Trading 212, so don't give
the keys permission to place orders. The dashboard itself works without them.

The real `secrets.toml` is gitignored, so it is never pushed to GitHub. If the
project is in a synced folder (OneDrive, Dropbox), the file may be copied to
that cloud service.

## Running

```bash
streamlit run Googlesheets.py
```

Streamlit will open the dashboard at `http://localhost:8501`. The Trading 212
update page is in the sidebar.

## Sheet schema expectations

The Holdings tab must be the first tab in the spreadsheet (the dashboard opens
the first tab, whatever its name). It should have these columns at minimum:

| Column | Notes |
| --- | --- |
| Provider | Broker / platform name (e.g. T212, Vanguard) |
| Asset Class | Stocks, Cash, Fixed income, etc. |
| Company | Position name (used for the equities pie chart) |
| Initial Cost | Numeric (or currency string — gets cleaned) |
| Current Value | Numeric |
| P/L £ | Numeric |
| Weight | Percentage (e.g. "12.5%") |
| Date Sold | Blank for active positions |
| # of Shares | Numeric |
| Price bought £ | Numeric |

A second tab named `History` holds the weekly total values (columns `Date`
and `Total Value`). It is written by a Google Apps Script in the sheet; the
app only reads it for the chart.

The allocation table reads targets from a tab named `Portfolio`: a cell in
column A reading `Target Allocation`, then a row of column titles, then one row
per asset class (asset class, weight, amount, expected return) ending at the
first blank row. Asset class names must match those in the Holdings tab.

The Trading 212 page and the scripts below add rows to a tab named
`Transactions`.

## Security notes

- `credentials.json` and `.streamlit/secrets.toml` are gitignored. They
  must never be committed.
- If you ever expose a service-account key in a public repo, revoke it
  immediately in Google Cloud Console (*IAM → Service Accounts → Keys*)
  and generate a fresh one.
- Don't add screenshots of the dashboard with real values to the repo.
- If you add Jupyter notebooks, clear cell outputs before committing —
  outputs may contain real portfolio numbers.

## Updating from the Trading 212 API

Open the Trading 212 update page from the sidebar. It covers both accounts
(general and ISA).

1. **Check Trading 212** reads the API and the sheet, and shows what would
   change. Nothing is written.
2. **Write to the sheet** applies those changes: new trades, splits and
   dividends in the **Transactions** tab; cash, and units and average cost
   where the units changed, in the **Holdings** tab.

New positions, closed positions and sales missing from the Sold section are only
listed, for you to handle in Holdings. Deposits, withdrawals, card payments and
interest are not covered.

## Importing Trading 212 CSV exports

`import_t212.py` adds a Trading 212 CSV export to the **Transactions** tab.
It is a backup for the API page; both use the same IDs, so rows are not duplicated.

```
python import_t212.py "T212 ISA" path/to/export.csv --dry-run   # preview, writes nothing
python import_t212.py "T212 ISA" path/to/export.csv             # write new rows
```

Use `"T212"` for the general account. Rows already on the sheet are skipped (matched on ID),
so overlapping exports are safe. The script stops without writing if the CSV is missing a
column it needs or contains an action type it doesn't know.

## Adding rows from broker documents

`add_transactions.py` adds rows prepared from contract notes, tax certificates or statements
(II, II ISA, M&G, IE, Equiniti) to the **Transactions** tab. It checks each row (account, type,
date, signs), skips duplicates, and sorts the tab by date after writing.

```
python add_transactions.py rows.csv --dry-run
python add_transactions.py rows.csv            # add --update to overwrite rows whose ID exists
```
