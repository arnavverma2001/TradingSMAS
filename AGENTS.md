# AGENTS.md

## Cursor Cloud specific instructions

This repo is a single Python 3 script, `TrackingSMA:EMA.py` (note the colon in the
filename — always quote it). There are no services, tests, or build step. It:
1. Logs into Robinhood (`r.login()`) and exports holdings to `stocks.xlsx`.
2. Pulls intraday price + SMA + EMA for a hardcoded ticker from Alpha Vantage and plots it.

### Running
- Run: `python3 "TrackingSMA:EMA.py"` from the repo root.
- Dependencies are installed by the startup update script (`pip install -r requirements.txt`).

### Non-obvious caveats
- `pandas` must stay `< 3.0`. The script calls `to_excel("stocks.xlsx", "StockHoldings")`
  with a positional sheet name; pandas 3.0 made that argument keyword-only, so newer
  pandas raises `TypeError`. `requirements.txt` pins this.
- Running the script end-to-end needs external credentials that are NOT in the repo/env:
  - Alpha Vantage API key — hardcoded as empty `key = ""` on line 8; must be filled in.
  - Robinhood login — `r.login()` prompts interactively for username/password/MFA and will
    block a non-interactive shell. Do not run the raw script in an unattended terminal.
- `plt.show()` (last line) needs a display. In headless contexts set a non-interactive
  backend first, e.g. `MPLBACKEND=Agg`, or the script will error / hang on the plot window.
- `yfinance` is imported but unused (dead import); it does not affect running.
