# Macro & Financial Markets Terminal

A browser-based research terminal built with FastAPI to centralise macroeconomic monitoring, central-bank communication, financial news and market analytics in one local interface.

## Proof at a glance

| Component | Implemented scope |
|---|---:|
| Central banks monitored | 8 |
| Financial-news feeds | 11 |
| API routes | 25+ |
| Live transport | WebSocket feed |
| Background workers | 4 supervised workers |
| Persistence | SQLite history |

## What it does

- consolidates central-bank releases and financial-news feeds;
- exposes research data through a FastAPI routing layer;
- streams live updates to the browser through WebSockets;
- runs supervised workers for news, central banks, the economic calendar and IBKR data;
- persists historical observations in SQLite;
- provides health checks for paths, workers and database state;
- supports optional API-key or HTTP Basic authentication.

## Architecture

```mermaid
flowchart LR
    S[Central banks / RSS / calendar / IBKR] --> W[4 supervised workers]
    W --> D[(SQLite + local data)]
    D --> A[FastAPI routes]
    A --> U[Browser terminal]
    W --> X[WebSocket updates]
    X --> U
```

## Quick start

### Requirements

- Python 3.10 or later
- Optional: Trader Workstation or IB Gateway for the IBKR module

```bash
git clone https://github.com/KenaelMartini/macro-financial-markets-terminal.git
cd macro-financial-markets-terminal
python -m venv .venv
```

Activate the environment:

```bash
# Windows
.venv\Scripts\activate

# macOS / Linux
source .venv/bin/activate
```

Install the dependencies and start the terminal:

```bash
python -m pip install -r requirements.txt
python app.py
```

Then open `http://127.0.0.1:8800`.

## Repository map

```text
app.py                  FastAPI application and worker startup
routes.py               HTTP and WebSocket routing layer
config.py               Paths, refresh intervals and authentication settings
workers/                Supervision of recurring background jobs
scrapers/               News, calendar, central-bank and market-data collectors
storage/                SQLite persistence
analysis/               Research and analytics helpers
templates/ + static/    Browser interface
```

## Development approach

This project was developed through an AI-assisted workflow. I directed the functional scope and system requirements, iteratively evaluated and integrated generated code, and remained responsible for source selection, architecture, testing, reliability checks and final implementation.

## Status and limitations

This is an independent research and engineering project, not a production trading platform. Some modules depend on locally configured data paths, external sources or an active IBKR session. Source availability and market-data quality can affect outputs.

## Disclaimer

For educational and independent research purposes only. Nothing in this repository constitutes financial advice, an investment recommendation or a regulated financial service.