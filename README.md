# MS-Fabric-API-Utilities

A set of python modules used for Microsoft Fabric enviornment, running in python notebook, covering capabilities of error handling, longging manager, concurrent api client, orchestrator and data loader

This repo is **config-driven**: you point it at JSON config files (environment + source + table + watermark), and the notebooks/modules build the ingestion behavior from those configs (endpoints, auth, paging, load mode, target location, watermark column/type, etc.).

## What’s included
- `lib.ipynb`: reusable building blocks (API client, orchestrator, loader, logging, error handling)
- `Bronze_API_Ingestion.ipynb`: example ingestion notebook wiring the modules together
- `Config/etl_config/*.json`: environment + source system config (templates)
- `Config/table_config/*.json`: example table + watermark config

## Key features (brief)
- Config-driven ingestion (no hardcoded endpoints/targets required)
- Auth: OAuth2 client-credentials or API key
- Pagination + retries/backoff for resilient extraction
- Incremental loads via watermark (store/read/update watermark JSON)
- Concurrent extraction via orchestrator (configurable worker counts)
- Structured JSON logging (buffered + flush) for audit/debug
- Load to Delta: `saveAsTable()` or `abfss://...` path

## Typical flow
1. Load configs via ConfigManagers (local JSON or ABFSS via Spark)
2. Extract from API (OAuth2 or API key) with retries + pagination
3. Load to Delta/Lakehouse target (table or ABFSS path)
4. Log structured JSON lines for audit/debug

## Configuration
- Main config: `Config/etl_config/config_main.json`
- API sources: `Config/etl_config/config_api_sources.json`
- Table config example: `Config/table_config/table.json`
- Watermark example: `Config/table_config/watermark.json`

## Security
- Do not commit real secrets/tokens. Use Key Vault / Fabric environment secrets.
- This repo uses placeholders like `***`, `<workspace_name>`, `<workspace>`, and `<lakehouse_name>` for sharing.
