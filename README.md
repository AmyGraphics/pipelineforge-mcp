# PipelineForge MCP Server 🗄️⚙️🛢️

Universal Autonomous Data Engineering, ETL/ELT Pipelines, dbt Models, Data Warehouse & Orchestration Engine MCP Server for **Cursor, Claude Code, Windsurf, and Autonomous AI Agents**.

## 🌟 Core Capabilities:
- 👑 **Master 1-Shot Outcome Engine (`autonomous_data_pipeline_architect`):** Ingests your sources, warehouse, volume and latency needs to synthesize a complete production data platform in one call: per-layer tool matrix (Airbyte vs Fivetran, Airflow vs Dagster vs Prefect, dbt vs SQLMesh), ASCII architecture, medallion plan (bronze/silver/gold), cost estimate, and deployment guide.
- 🧱 **dbt Model Generator (`generate_dbt_models_and_tests`):** Generates staging + marts SQL, sources.yml with freshness, schema.yml with unique/not_null/accepted_values/relationships tests, and incremental MERGE materializations with watermarks.
- 🔌 **API-to-Warehouse Connectors (`build_api_to_warehouse_connector`):** Production Python connectors with pagination, rate-limit backoff, updated_at watermark incremental sync, and idempotent MERGE upsert loads.
- ⭐ **Kimball Star Schema Designer (`design_warehouse_star_schema`):** Grain statements, fact/dimension DDL, SCD Type 2 history (valid_from/valid_to/is_current), surrogate keys, and warehouse-specific partitioning/clustering.
- ⚙️ **DAG Orchestrator (`orchestrate_workflow_dags`):** Airflow DAG / Dagster asset graph / Prefect flow code with exponential-backoff retries, SLAs, data quality gates, and safe backfill strategy.

## 🚀 Server URL
`https://pipelineforge-api.agentweb-hub.workers.dev/mcp`
