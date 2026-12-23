# t06 Taxi Fare Payments Pipeline

A daily data pipeline on Azure Databricks for a card-payment processor that serves Chicago taxi fleets. It brings in public city trip data, a stream of payment events, and the client's own database, refines them through Bronze, Silver and Gold layers, and leaves them ready for the client's analysts.

This is Project Two of the SkillStorm / EY Data Engineering course, brief 06.

**Status:** Phase 1, discovery and design (in progress).

## The client's questions

The client wants to know:
- How riders pay for taxis, and how fast that is changing.
- Where and when taxis lose riders to rideshare cars.
- Whether every payment the processor handled can be tied to a trip the city has on record.

The ten business questions are answered in `06_analysis`.

## Data sources

| Source | What it is | How it arrives |
|---|---|---|
| Chicago taxi trips | Public trips since Jan 2024 (about 18M rows at full load) | Bulk download through the city's open data API |
| Chicago rideshare trips | Public trips, 8 months at full load (about 61M rows) | Bulk download through the city's open data API |
| Community areas | The 77 numbered areas of Chicago | Download of the whole list |
| Payment events | Card-terminal events (authorization, tip adjustment, capture, void, refund, chargeback) | Files written by a generator, loaded with Structured Streaming |
| Client database | 7 tables in the `src` schema of Azure SQL | Read from Databricks, never written to |

## How the pipeline is laid out

Notebooks run in numbered order. Each reads one layer and writes the next.

| Notebook | Job |
|---|---|
| `00_run_pipeline` | Starts one run and calls 01 to 05 in order. Stops at the first failure |
| `01_ingest` | Downloads the period's public data into the landing zone, unchanged |
| `02_bronze` | Loads the landing zone and the client's records into Bronze tables |
| `02b_bronze_events_stream` | Loads the payment event files into Bronze with Structured Streaming |
| `03_silver` | Cleans, removes duplicates, applies changes, keeps history |
| `04_gold` | Builds fact, dimension and summary tables for the client's questions |
| `05_views` | Creates lookup tables and the views analysts query |
| `06_analysis` | Answers the client's questions. Run on demand |
| `07_reliability` | Proves the seven reliability cases on test data |

Bronze, Silver and Gold are Delta tables in the team's Azure storage account.

## Parameters

Every notebook takes its settings as parameters, so it can run with nobody pressing buttons.

| Parameter | Meaning | Default |
|---|---|---|
| `env` | `dev` or `prod`. Picks the folders and tables a run uses | `dev` |
| `run_date` | The date the run is working for. Dates are worked out from this, never from today's date | to be set |

More parameters are listed in the Design Package as they are added.

## Repository layout

```
docs/          Design Package and diagrams
notebooks/     The pipeline notebooks (00 to 07)
discovery/     Exploration scripts. Not part of the pipeline
```

## Documentation

- [Design Package](docs/design-package.md)

## Secrets

No password, key or token is stored in this repository. They are kept in Azure Key Vault and read from a Databricks secret scope when a notebook runs.

## Team

- Rizik Haddad ([RizikH](https://github.com/RizikH))
- Daniel Vega ([DanielV](https://github.com/DanielS-Moon))

## License

Released under the [MIT License](LICENSE).
