# AllRatesToday → dlt pipeline

Load live market exchange rates **and official central-bank / tax-authority rates
([135 central banks and 66 tax and customs authorities](https://allratestoday.com/central-bank-rates-api/institutions/))** from [AllRatesToday](https://allratestoday.com) into DuckDB,
Postgres, BigQuery, Snowflake or any other [dlt](https://dlthub.com) destination.

Built on dlt's `rest_api` source, so there is no custom client code to maintain.

## What gets loaded

| Table | Endpoint | Data selector | Notes |
|---|---|---|---|
| `currencies` | `GET /api/v1/symbols` | `currencies` | 160+ supported currencies |
| `market_rates` | `GET /api/v1/rates?source=&target=` | `$` | Mid-market rate for one pair, refreshed every minute (append) |
| `central_banks` | `GET /api/v1/central-banks` | `banks` | Catalogue of every official source ([135 central banks and 66 tax and customs authorities](https://allratestoday.com/central-bank-rates-api/institutions/) + composite), home currency, history depth |
| `official_rates` | `GET /api/v1/central-bank/{bank}/latest` | `rates` | Latest official table per bank (merge on bank + date + pair + type) |
| `official_rates_by_bank` | `GET /api/v1/central-banks/rates?source=&target=` | `banks` | Every bank's official rate for one pair, with min/max/median |

Dated tables (`/api/v1/central-bank/{bank}/{date}`) and time series
(`/api/v1/central-bank/{bank}/history?source=&target=&from=&to=`) follow the same
shape; add them as extra resources when you need backfills. They need a
[paid plan](https://allratestoday.com/pricing): free and trial keys get `403`
(as does market history, `/api/v1/rates` with `time` or `from`/`to`).

## Tested output

```
currencies               160 rows
central_banks            125 rows
official_rates           133 rows  (ecb 29, boe 23, rbi 6, cbuae 75 — one row per base/quote/type)
official_rates_by_bank   111 rows  (USD→EUR across every bank, with min/max/median)
market_rates               1 row   (appends one mid-market observation per run)
```

## Quick start

```bash
uv init && uv add "dlt[duckdb]"          # or: pip install "dlt[duckdb]"
cp .dlt/secrets.toml.example .dlt/secrets.toml   # paste your key
python allratestoday_pipeline.py
```

Get a free key at <https://allratestoday.com/register> (free, no card),
or self-issue a 100-call trial key with no account:

```bash
curl -X POST https://allratestoday.com/api/agent/keys \
  -H 'Content-Type: application/json' -d '{"agent":"dlt"}'
```

## Query the data

```python
import duckdb
con = duckdb.connect("allratestoday.duckdb")
print(con.sql("SELECT bank, rate_date, base, quote, value FROM allratestoday_data.official_rates LIMIT 5"))
```

```sql
SELECT bank, rate_date, base, quote, value
FROM allratestoday_data.official_rates
WHERE quote = 'USD'
ORDER BY rate_date DESC;
```

## Keyless alternative

The open endpoints need no key and are free to use with visible attribution linking to allratestoday.com (only the downloadable GitHub/Hugging Face/Kaggle dataset is CC BY-NC 4.0, non-commercial):
`/api/open/central-banks`, `/api/open/central-bank/{bank}` (selector `rates`),
`/api/open/reference-rate` (selector `rates`), and the Frankfurter / fixer /
exchangeratesapi compatible shapes under `/api/compat/{provider}/latest`.
Drop the `auth` block from the client config to use them.

## Links

- Docs: <https://allratestoday.com/docs>
- OpenAPI: <https://allratestoday.com/openapi.json>
- Central bank coverage: <https://allratestoday.com/central-bank-rates-api/>
- MCP server (for AI agents): <https://allratestoday.com/api/mcp>
- [Register (Free)](https://allratestoday.com/register)
- [Dashboard](https://allratestoday.com/profile)
- [Status](https://allratestoday.com/status)
- [Postman collection](https://allratestoday.com/postman/)
- [ChatGPT app](https://chatgpt.com/plugins/plugin_asdk_app_6ae1e76098f48191a285ac3f5ab7a83b) — ask ChatGPT for live and official central bank rates
- [OpenAPI reference on Bump.sh](https://bump.sh/allratestoday/doc/allratestoday-api) — also on [SwaggerHub](https://app.swaggerhub.com/apis-docs/allratestoday/allratestoday-exchange-rate-central-bank-rates-api/2.2.0)
- [Bank Exchange Rate API](https://allratestoday.com/bank-exchange-rate-api/) — live buy and sell rates from 1,200+ commercial banks in 120+ countries · [npm](https://www.npmjs.com/package/bank-exchange-rates) · [GitHub](https://github.com/AllRates-Today/bank-exchange-rates)
- [GitHub](https://github.com/AllRates-Today/allratestoday-dlt)

MIT licensed. Rates data is subject to the [AllRatesToday terms](https://allratestoday.com/terms/).
