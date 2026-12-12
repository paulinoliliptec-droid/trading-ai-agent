# Trading AI Agent

Quantitative research and autonomous **paper trading** for Forex (EUR/USD) and crypto (BTC/USD), in Python.

> **Simulation only.** There is no path in the code that sends real orders: the only executor is the virtual
> account (`PaperAccount`), and the engine refuses any other. Nothing here is financial advice.

**Status (22/10/2026):** the research and operations infrastructure is ready and tested; the phase 2 research
**found no net statistical edge** in any configuration, so no model is approved and the agent runs in observation
mode. Details in [RELATORIO.md](RELATORIO.md) (in Portuguese).

## What it does

1. **Real data** with verified quality: EUR/USD from Dukascopy (hourly candles with bid and ask), BTC/USD from
   Coinbase (1 h and 15 min); resampling to 4 h and 1 d without inventing candles.
2. **Features without information leakage** (v1 and v2: regimes, realised volatility, liquidity, cost in ATR) and
   **triple-barrier** labels.
3. **Comparable experiments**: models A (rules), B (XGBoost), C (GRU) and D (validated ensemble), in walk-forward
   with training, validation, calibration and test separated by an embargo; pre-registered selection only on the
   development period; the final test is only reported; block bootstrap, Monte Carlo and per-regime analysis.
4. **Chronological backtest**, candle by candle, through the SAME virtual account used in operation (costs, gaps,
   margin).
5. **Persistent agent**: price → last closed candle → inference with a versioned model → risk → simulated order
   → position management → logs → notifications; recovers from failures and does not duplicate after restarts.
6. **Independent risk layer** that has the final say, and a kill switch shared between the agent, the API and
   Telegram.

## Getting started

The script options are in Portuguese (for example `--so` means "only", `--btc-desde` "BTC since", `--experiencia` "experiment",
`--dias` "days").

```bash
python3 -m venv .venv && . .venv/bin/activate
pip install -e ".[dev,nn]"
cp .env.example .env                                   # nothing is required for research
python scripts/fetch_data.py                           # EUR/USD (Dukascopy) and BTC/USD (Coinbase), 1 h
python scripts/fetch_data.py --so BTC/USD --timeframe 15m --btc-desde 2024-10-01
python scripts/run_experiments.py                      # full grid (about 45 min on 4 CPUs)
python scripts/report_fase2.py                         # tables in docs/research-results-fase2-tabelas.md
python scripts/train_model.py --experiencia BTCUSD_4h_h12_tp2_sl1_v2   # saves the model with its approval status
python scripts/run_agent.py --symbol BTC/USD           # continuous agent (observation if the model is not approved)
python scripts/capital_check.py                        # is €100 enough for each market?
pytest -q
uvicorn apps.api.main:app --port 8080                  # API and dashboard
```

### Observation mode with Atlas and Telegram (personal operation)

```bash
atlas auth login && scripts/atlas_setup.sh             # readWrite@trading_agent user and MONGODB_URI in .env
python scripts/mongo_init.py && python scripts/tenant_init.py
python scripts/run_agent.py --symbol BTC/USD           # observation by default: decides and logs, opens no positions
python scripts/run_telegram_bot.py                     # ONE instance per bot; exits if there is a webhook or another consumer
docker compose --profile telegram up -d                # the same in containers, with Atlas (no local MongoDB)
python scripts/observation_report.py --dias 5          # report of the five-day test (docs/observacao-5-dias.md)
```

## Documentation

The documents below are in Portuguese.

| Document | Contents |
|---|---|
| [RELATORIO_FASE3.md](RELATORIO_FASE3.md) | **Phase 3 report: integration, hypotheses H1, H2 and H3, conclusions and recommendations** |
| [RELATORIO.md](RELATORIO.md) | Phase 2 report: problems, fixes, tests, results, status and next steps |
| [ARCHITECTURE.md](ARCHITECTURE.md) | Layers, training/inference flow, rules enforced by the tests |
| [REQUIREMENTS.md](REQUIREMENTS.md) | Requirements and status |
| [ROADMAP.md](ROADMAP.md) | Phases, next hypotheses and dependencies |
| [SECURITY.md](SECURITY.md) | Security principles |
| [SAAS_ARCHITECTURE.md](SAAS_ARCHITECTURE.md) | Multi-tenant, business models, regulatory framework to validate |
| [docs/research-results-fase2.md](docs/research-results-fase2.md) | Reading of the phase 2 results |
| [docs/research-results-fase2-tabelas.md](docs/research-results-fase2-tabelas.md) | All tables (generated) |
| [docs/mongodb.md](docs/mongodb.md) | Collections, indexes and what is missing for Atlas |
| [docs/data-sources.md](docs/data-sources.md) | Verified data sources and brokers |
| [docs/gcp-costs.md](docs/gcp-costs.md) | GCP architecture and costs per scenario (personal operation in the Serafy project) |
| [docs/fase3-integracao.md](docs/fase3-integracao.md) | Phase 3 summary: Atlas, Telegram, GCP, status and open items |
| [docs/research-results-h3.md](docs/research-results-h3.md) | Hypothesis 3 (volatility): pre-registration, results and reading |
| [docs/observacao-5-dias.md](docs/observacao-5-dias.md) | Programme of the five-day observation test |
| [docs/adr/](docs/adr/) | Architecture decisions |
