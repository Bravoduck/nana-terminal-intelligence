# Nana Terminal Intelligence

A secure trading terminal for Gold, Bitcoin and Oil. Live market data, graded signals, event outlooks and a measured track record, available wherever you sign in.

Nana Terminal Intelligence is a private, login-gated market terminal that covers three instruments only: XAUUSD (Gold), BTC (Bitcoin) and OIL (WTI crude). It combines live market monitoring, a structured signal workflow with deterministic risk validation, and a pre-release event outlook system whose calls are frozen before each release and scored against the market's actual first reaction.

## Features

- **Market overview**: live prices, session context and the day's dominant price drivers for Gold, Bitcoin and Oil in a single view.
- **What Moves the Price**: a cause detector that links significant price moves to the headlines and data releases behind them, measured after the fact rather than guessed in advance.
- **Release Radar**: the economic calendar that matters for these three instruments, with release history and measured surprise context.
- **Event Outlook**: directional calls written and frozen before major releases (nonfarm payrolls, CPI, FOMC, ISM, EIA and others), then scored on the market's first five-minute reaction. Every scored call stays on the record, hits and misses alike.
- **Live Signals**: graded trade plans with a precise entry, stop and targets. A plan is published only after it passes a separate deterministic risk engine; the analysis proposes, the engine decides.
- **Key Levels**: the levels that matter per instrument, with live distance from price.
- **Performance Intelligence**: a complete, append-only scorebook of issued signals and outlook calls, with outcomes reported against the original plan.
- **Manual Plans**: a planning workspace for discretionary trades, with live charting and position sizing from account equity and a fixed risk percentage.
- **Analysis Engine**: a multi-stage analysis pipeline (analyst views, bull versus bear debate, trader proposal, risk review, final decision) that feeds the signal workflow.
- **First-Source Data**: market, fundamental and positioning data collected from primary public sources. The system runs with no paid data subscriptions.
- **Ask Nana**: an in-terminal assistant that answers questions from the terminal's own live state: open plans, outlooks, levels, track record and system status.

## Live demo

**[Open the public demo](https://bravoduck.github.io/nana-terminal-intelligence/)**

The demo is the production interface running on a frozen snapshot: every section, panel and control works exactly as in the terminal, but the data behind it was captured once and never updates. The header is marked DEMO, it requires no account, and it is not connected to the production service.

## Access

The production terminal is private. Every data route requires an authenticated session, sign-in is rate-limited, and accounts are provisioned by the owner. There is no public sign-up.

A public demo is available in the [`demo/`](demo/) directory and hosted via the link above. The demo runs the real interface on snapshot data: it is not connected to the production service and its data never updates.

## Architecture

See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for the high-level design: a static terminal front end, an authenticated state service, a scheduled analysis pipeline, and a deterministic risk engine that validates every plan before publication.

## Repository structure

```
.
├── README.md               Product overview (this file)
├── docs/
│   └── ARCHITECTURE.md     High-level system design
├── demo/                   Public demo (frozen snapshot of the interface)
├── assets/                 Screenshots and walkthrough media
├── SECURITY.md             Security model and disclosure
└── LICENSE
```

The production services behind the terminal (state service, analysis pipeline and risk engine) are operated privately and are not part of this repository.

## Security

Authentication is required for all terminal data. Sessions are issued by the state service, sign-in attempts are rate-limited, and the front end is served with strict transport and framing headers. See [SECURITY.md](SECURITY.md).

## License

Released under the MIT License. See [LICENSE](LICENSE).
