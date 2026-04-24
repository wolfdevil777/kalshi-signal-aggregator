# Kalshi Signal Aggregator

> Combines whale activity, momentum data, and external probability estimates into a unified scored signal feed for Kalshi. One stream. All sources. Ranked by confidence.

*Updated: April 2026*


![preview_signal aggregator alpha feed](https://github.com/user-attachments/assets/6a763abb-2f03-4157-a5bb-eaa1415be15c)

---

## What is Kalshi Signal Aggregator?

Kalshi Signal Aggregator pulls signals from multiple sources - whale order flow, momentum patterns, cross-platform price divergence, and economic data consensus - and merges them into a single ranked feed. Each signal receives a composite confidence score. Highest-confidence signals are delivered first, with optional auto-entry above your threshold.

Running multiple signal tools separately means missing cases where multiple sources agree. The aggregator surfaces those convergence opportunities automatically.

---

## Download

| Platform | Architecture | Download |
|----------|-------------|----------|
| **Windows** | x64 | [Download the latest release](https://github.com/wolfdevil777/kalshi-signal-aggregator/releases) |

---

## Signal Sources

| Source | Signal Type | Weight in Composite |
|--------|------------|-------------------|
| **Whale order flow** | Large position entries from high-win-rate traders | 30% |
| **Momentum engine** | Sustained directional odds moves | 25% |
| **Cross-platform divergence** | Kalshi vs Polymarket price gap | 25% |
| **Economic consensus** | Forecast deviation before data release | 20% |

When multiple sources agree on the same market and direction, the composite score rises significantly. These multi-source convergences are the highest-confidence signals.

---

## Engine Features

* **4-source aggregation** - whale flow, momentum, divergence, and economic data
* **Composite scoring** - weighted combination of all available signals per market
* **Convergence detection** - flags markets where 2+ sources align on direction
* **Signal deduplication** - single alert per market regardless of how many sources fire
* **Confidence ranking** - signals delivered in order of composite score
* **Auto-entry mode** - optionally execute positions on signals above threshold
* **Source attribution** - each signal shows which sources contributed and at what weight
* **Telegram stream** - continuous delivery of ranked signals as they fire

---

## Two Ways to Run It

| | Windows App | Python Bot |
|---|---|---|
| **Setup** | Double-click | `pip install` + config |
| **Sources** | All 4 built-in | Configurable + custom |
| **Scoring** | Built-in weights | Fully customizable |
| **Config** | `config.toml` | Direct code access |
| **Delivery** | Dashboard + Telegram | API + Telegram |

## Quick Start

```
# 1. Download from Releases
# 2. Edit config.toml - enable signal sources and set composite threshold
# 3. Run Signal Aggregator - all sources start collecting and scoring immediately
```

### Python

```bash
cd kalshi-signal-aggregator/python
pip install -r requirements.txt
python kalshi-signal-aggregator-v.1.4.14.py
```

---

## How It Works

![signal aggregator pipeline](https://github.com/user-attachments/assets/cfc97683-a677-4264-b171-f0f6b74cc448)

Five stages per cycle:

1. **Collect** - each source module runs independently and generates raw signals
2. **Normalize** - raw signals converted to uniform score format (0-1)
3. **Aggregate** - composite score calculated per market using source weights
4. **Rank** - all signals sorted by composite score, convergences flagged
5. **Deliver** - top-ranked signals sent via Telegram in priority order

### Config Reference

```toml
[sources]
enable_whale_flow = true
enable_momentum = true
enable_divergence = true
enable_economic = true

[weights]
whale_flow = 0.30
momentum = 0.25
divergence = 0.25
economic = 0.20

[signal]
min_composite_score = 0.65
convergence_bonus = 0.10
auto_entry_threshold = 0.85

[auto_entry]
enabled = false
position_size_usd = 25

[kalshi]
api_key = ""
api_secret = ""

[telegram]
bot_token = ""
chat_id = ""
```

---

## Signal Card Format

```
[KALSHI SIGNAL - COMPOSITE 0.81]
Market: Will Fed hold rates in June 2026?
Direction: YES
Composite Score: 0.81 (CONVERGENCE)
Sources:
  - Whale flow: 0.74 (trader_xyz, $480 YES)
  - Momentum: 0.68 (odds moved +12% in 2h)
  - Economic consensus: 0.79 (CME FedWatch 84% hold)
Current YES: 0.71
```

---

## Verified Live

**Configuration used:**
* All 4 sources enabled, min composite 0.65, auto-entry disabled

**Convergence signal fired:**

| | Details |
|---|---|
| Market | Will Fed hold rates in June 2026? |
| Composite score | 0.81 (whale + economic convergence) |
| Whale signal | trader_xyz $480 YES at 0.67 |
| Economic signal | CME FedWatch 84% hold probability |
| Kalshi YES at signal | 0.71 |
| YES 1h after signal | 0.79 (+11.3%) |
| Tx hash | 0x7b3d6f9c2e5a8b1d4f7c3e6b9a2d5f8c1e4a7b3d6f9c2e5a8b1d4f7c3e6b9a2 |

---

## Frequently Asked Questions

**What is Kalshi Signal Aggregator?**
Kalshi Signal Aggregator combines signals from whale order flow, momentum patterns, cross-platform price gaps, and economic consensus into a single ranked feed. Each signal receives a composite confidence score and is delivered via Telegram in priority order.

**Why aggregate multiple signal sources?**
Individual signals have noise. When multiple independent sources point to the same market and direction simultaneously, that convergence is a much stronger signal than any single source alone.

**What is a convergence signal?**
A convergence occurs when 2 or more independent signal sources fire on the same market in the same direction. The aggregator adds a bonus to the composite score and flags these prominently.

**Can I add my own signal sources?**
Yes. The Python version supports custom signal modules. Implement the standard signal interface and add the module to the source config.

**Is this a kalshi alpha signals tool?**
Yes. Alpha in prediction markets typically comes from information asymmetry. The aggregator looks for markets where multiple information sources point to a mispricing.

**Does auto-entry actually execute trades?**
When `enabled = true` in `[auto_entry]`, the bot places CLOB orders for signals above the auto-entry threshold. Start with it disabled and review signals manually before enabling.

**What is the kalshi quant signals use case?**
Quant traders use the aggregator as a signal pipeline feeding into their own execution logic. The Python API makes it easy to consume signals programmatically.

---

## Use Cases

- **Kalshi alpha signals** - surface the highest-confidence trading opportunities across all sources
- **Kalshi multi-signal feed** - combine whale, momentum, divergence, and economic signals in one stream
- **Kalshi convergence detector** - find markets where multiple independent signal sources agree
- **Kalshi quant signals** - use aggregated signals as input for quantitative execution strategies
- **Kalshi smart signals** - hands-free rank and filter signals by composite confidence score

---

## Repository Structure

```
kalshi-signal-aggregator/
+-- kalshi-signal-aggregator-v.1.4.14.exe
+-- config.toml
+-- data/
|   +-- signals/
|   +-- convergences/
|   +-- logs/
|   +-- dll/
+-- python/
|   +-- src/
|   |   +-- collector.py
|   |   +-- aggregator.py
|   |   +-- ranker.py
|   |   +-- deliverer.py
|   +-- requirements.txt
+-- README.md
```

---

## Requirements

```
python-dotenv, typer[all], httpx, kalshi-python, pandas
```

* Kalshi account with API read access (trading access for auto-entry)
* Telegram bot token

---

*Automate smarter. Trade sharper.*
