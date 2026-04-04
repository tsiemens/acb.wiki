Generating ACB-compatible CSV files can be tedious to do by hand, even with the aid of spreadsheet programs.

This repository provides a few tools that can help generate your spreadsheets more quickly.

## tx-export-convert

This tool converts your institution's transaction export spreadsheet/format to the ACB CSV format.

It can also track your foreign currency exchanges (USD only currently. Each cent is counted as one share).

### Currently supported platforms:
- **Questrade** — Excel/XLSX activity export files (.xlsx, .xls)
- **RBC Direct Investing** — CSV activity export files (.csv)

The broker format is auto-detected from the file contents.

### Features:
- Account filtering (regex-based)
- Security/symbol filtering (regex-based)
- FX transaction filtering (`--no-fx`)
- USD exchange rate override
- Year-based filtering
- Pretty/text output or CSV output

### Availability
- Rust CLI binary (`tx-export-convert`)
- Web UI ("Broker Activity Convert" tab)

## etrade-plan-pdf-tx-extract

This is a tool for users who have employee stock plans with E\*TRADE. It will generate ACB CSV files from a collection of E\*TRADE stock plan PDFs and benefit history spreadsheets.

### Supported input formats:
- **E\*TRADE Stock Plan PDFs** — Release Confirmations, Exercise Confirmations, ESPP confirmations
- **E\*TRADE Trade Confirmation PDFs** — both pre-Microsoft and post-Microsoft Morgan Stanley formats
- **E\*TRADE Benefit History Excel** — XLSX files with "ESPP" or "Restricted Stock" sheets

### Features:
- Extracts benefit entries (RSU releases, ESPP, restricted stock) and manual trades
- Generates sell-to-cover transactions
- Optional extract-only mode (raw data output)
- FX transaction generation for manual trades
- Date filtering by year

### Availability
- Rust CLI binary (`etrade-plan-pdf-tx-extract`)
- Web UI ("Broker Activity Convert" tab)