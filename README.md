# GIS KPI database deployment

This is a database deployment/configuration repository, **not** a Python package or Airflow provider. Do not run `pip install .` or build a wheel here.

The separate [gis-kpi-metric-data-service](https://github.com/sljelic/gis-kpi-metric-data-service) library owns models, schemas and services. Run the application migrations from the root of [gis-kpi-metric-jobs](https://github.com/sljelic/gis-kpi-metric-jobs), using its `alembic.ini` and `migrations/`.

Configure the internal Python index and read credentials as documented in [REGISTRY.md](REGISTRY.md). Database credentials stay in the deployment environment. The application database is separate from Airflow's metadata database.

Revision `0001` and existing database revision state are preserved. This repository's CI validates dependency installation and documentation.


## Unified Python registry

Use ordinary pip package versions through the configured single internal index. This deployment repository is not built or uploaded as a package. See [REGISTRY.md](REGISTRY.md) for endpoint configuration, read credentials and container netrc secrets.

## Working-date metric rollout (2026-11-30)

Install data-service 1.3.1. Jobs requires interval 1.2.0 and calculator 1.3.0 as well.
For a jobs-managed database run jobs `alembic upgrade head` to the merged
20261130_workdays revision before deploying calculations/reports. It adds nullable
integer metrics.working_days and seeds the 2024–2027 holiday table without overriding
existing title/year dates. Existing metrics need recalculation; do not infer their
day counts by dividing seconds. Open tickets use the calculation timestamp as end.
Workdays count distinct local dates with any remaining counted working time.

The service package also ships a separate CLI history for service-only installations;
do not mix that history with jobs Alembic on the same database. This repository stays
deployment-only and publishes no Python distribution. Refresh the Power BI Import
model only after the upgraded calculation succeeds.

## ADMS incident ID migration (data-service 1.3.1)

ADMS incident_id is an opaque string (for example I000000XXINCD); it is not the
numeric Accelo issue_id. Install data-service 1.3.1 and migrate the application
PostgreSQL database before resuming ingestion:

```bash
# Pause the ADMS ingestion DAG while upgrading its schema and worker package.
python -m alembic -c alembic.ini upgrade head
```

Jobs revision `20261207_incident_id_text` changes incident_id from bigint to VARCHAR
using `incident_id::text`, removes the numeric sequence default, and preserves
existing rows/linkage. New IDs and leading zeroes are preserved without parsing.
The Oracle SQL, transfer column ordering and ON CONFLICT(title) behavior are unchanged.
The separate issue_id, type/status/class IDs and epoch values remain numeric.
A downgrade refuses non-canonical bigint strings (including leading zeroes), rather
than losing data. Use the jobs history for this database; the library's separate
service-only history is an alternative, not an additional migration stream.
