# Systematic trading platform for Indian markets

A live, fully automated trading system that I designed, built and run every market day.
TradingView strategies send signals; a Python engine on AWS turns them into positions,
checks risk and margin, and places the orders with Zerodha and Angel One across index
options, index futures, MCX and NCDEX commodity futures, and equity momentum.

This repository is the write-up: how the system works and the problems it had to solve.
The code itself is private; this write-up explains how it works.

---

## What it trades

| Book | Instruments | Style |
|---|---|---|
| Options selling | Nifty, Bank Nifty and Sensex options | Rule-based short options with volatility-scaled size, stop safety and a weekend rule |
| Index futures | Nifty and Bank Nifty futures | Daily trend rules |
| Commodity futures | MCX metals and energy, NCDEX agri contracts | Trend and moving-average rules, sized by volatility |
| Equity momentum | Nifty stocks | Monthly Clenow-style momentum ranking |
| Hedges | Monthly index puts | Spread across Midcap, Nifty and Bank Nifty |

About 46 TradingView systems feed the engine, across several broker accounts.

## Architecture

```mermaid
flowchart LR
    TV["TradingView<br/>Pine Script strategies"] -- "webhook (JSON)" --> IN["Webhook ingress<br/>TradingView-only"]
    IN --> API["Flask webhook server<br/>AWS EC2"]
    API --> ORC["Forecast orchestrator<br/>combine signals, size by volatility"]
    ORC <--> DB[("SQLite state")]
    ORC --> RISK["Pre-trade checks<br/>margin, limits, duplicate guard"]
    RISK --> EX["Execution<br/>limit-order chasing"]
    EX --> Z["Zerodha<br/>Kite Connect"]
    EX --> A["Angel One<br/>SmartAPI"]
    EX --> W["Windows worker<br/>broker web terminal"]
    EX --> MAIL["Order mails and<br/>daily P&L report"]
    WD["Watchdog"] -. "health and tunnel probes" .-> API
    REC["Reconciliation"] -. "broker positions" .-> ORC
```

## How a signal becomes an order

1. A TradingView strategy fires and posts a small JSON message: system, instrument, desired direction, volatility (ATR) and last price.
2. The webhook server answers at once and hands the message to a worker thread, so TradingView never times out.
3. The orchestrator combines every subsystem trading that instrument into one target position, sized by volatility against the capital pool it belongs to.
4. It compares the target with what the account holds and works out the difference to trade.
5. Pre-trade checks run: broker margin for the whole basket, position limits, and a guard against sending the same order twice.
6. The execution layer works the order as a limit order and follows it until it fills or is cancelled.
7. Every attempt sends an email (filled, or failed with the reason), and the state is saved for the next signal.

## Problems worth solving

**One position engine for many signals.** Several systems often trade the same contract.
Instead of each placing its own orders, each posts a forecast and the orchestrator nets them
into one target, so a scale-in from a second system is never mistaken for a duplicate and
opposite signals cancel instead of paying costs twice.

**Execution in thin markets.** NCDEX and some MCX contracts trade thinly. Orders are limit
only: they start passively, step towards the market in small moves, and never go further
than a set distance from the last traded price. A babysitter follows resting orders through
the session and handles exchange price bands and circuit limits.

**When the broker API is not enough.** One broker's API refuses NCDEX orders for the
account, so a Windows worker places those orders through the broker's own web terminal.
It sits behind an authenticated internal endpoint, checks its session before each order
and logs in again on its own when the session drops.

**Margin-aware sizing.** Before an order that adds lots, the engine asks the broker what
the whole basket needs, keeps a cash buffer free, cuts the order to the lots that fit and
sends a mail when nothing fits, instead of letting the broker reject it at the open.

**Trust the broker, not the log.** An order log that says "success" is not a fill. Fills
are confirmed against the broker's order book, positions are reconciled with the broker
after each session, and mismatches are mailed rather than silently corrected.

**Running unattended.** Logins with two-factor codes run every morning. A watchdog checks
the server and the public webhook every few minutes and restarts them with a cap. An
exchange holiday calendar, contract rollovers inside each contract's delivery window and a
daily P&L report keep the books right without manual steps.

**Tests for every incident.** The code base has 141 pytest files. Each live incident gets a
regression test before its fix goes to the server.

## How size is decided

- **Futures** are sized by volatility. The system's ATR and the contract's point value turn a
  target risk from its capital pool into a number of lots, and systems on the same contract are
  netted before anything is sent.
- **Capital moves with results.** Each pool's sizing capital follows its booked and open P&L,
  so positions grow and shrink with the account instead of staying fixed.
- **Options** go through a ladder of limits: free margin, a worst-case gap budget for each book
  and for the books together, an implied-volatility jump scenario with a separate weekend rule,
  and a VIX add-on that ramps smoothly instead of in steps. New rungs log in shadow for weeks
  before they are enforced.

## Incidents and what changed

| When | What happened | What changed |
|---|---|---|
| May 2026 | A config mistake made the engine close a castor position it should have kept | Config fixed, and guards that refuse an unintended flatten |
| Jul 2026 | The monthly in-the-money call roll went wrong over two days | Run locks and quarantine of bad state, then the same hardening copied to the put roll |
| Jul 2026 | That hardening deploy quietly removed a feature from the put roll | Feature restored; master is now synced with the live files after every deploy |
| Aug 2026 | A broker rejection silently killed one instrument's worker thread, so its signals stopped | A rejection can no longer end the thread |
| Oct 2026 | The tunnel died right after the morning start while the server looked healthy | A watchdog probes the public URL and restarts after two failures |
| Nov 2026 | The tunnel's log went to a pipe nobody read; after ~500 requests it filled and froze the tunnel | The log goes to a file |
| Dec 2026 | A resting NCDEX order was sent a second time and doubled a sale | The engine never re-sends its own resting order, and names and repairs a double |

## Timeline

| | |
|---|---|
| 2022 | First version: TradingView webhooks through ngrok to a Flask server on AWS, orders through Kite Connect |
| 2023 | Angel One added as a second broker |
| 2024–25 | Intraday and options scripts |
| Apr 2026 | Accounts moved to static IPs for SEBI's API rules; a monthly put-buying roll |
| Jun–Jul 2026 | Smooth VIX ramp, a capital model that handles deposits and withdrawals, NCDEX on a stateful engine, rate-limit hardening for Angel One |
| Aug 2026 | Resting-order babysitter, a rebuilt daily P&L report, truthful capital books, a lost-signal audit for every chart |
| Sep 2026 | The options sizing ladder enforced after its shadow run; an MCX night-roll plan; an NCDEX delivery sweep in alert-only mode |
| Oct 2026 | The NCDEX browser worker with self-healing logins; the tunnel watchdog |
| Nov 2026 | Stop safety on timed exits, margin checks before entries, the weekend rule, metals rolling four days out, an account fallback |
| Dec 2026 | Puts spread across three indices, a double-order guard, margin checks for futures on the second broker |

## Research behind the rules

Rules go live only after a backtest with realistic costs, and plenty do not make it.

- [unholy-grails-momentum](https://github.com/ekansh111/unholy-grails-momentum): Nick Radge's
  eight *Unholy Grails* momentum strategies on the S&P 500 and Nifty 500, compared with
  Clenow's *Stocks on the Move* on the same survivorship-aware data.
- Where MCX profits come from: overnight gaps, the first hours, or the rest of the day.
- Pairs trading on NSE futures: did not survive realistic costs, so it was never traded.
- Execution study of NCDEX limit orders: passive-first orders kept after measuring slippage.

## Tools

Python (pandas, NumPy, Flask, Selenium, pytest) · TradingView Pine Script ·
Zerodha Kite Connect · Angel One SmartAPI · SQLite · AWS EC2 (Ubuntu) · Windows worker ·
ngrok · cron · Gmail SMTP

---

*A personal project, shared to show how the system is built. Nothing here is investment advice.*
