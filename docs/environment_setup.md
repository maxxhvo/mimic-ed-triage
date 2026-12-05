# Environment and database setup

Python (uv) and R (renv) environments for `triage_omop_study`, and their connection to the OMOP CDM database built by [`dbt_mimic_omop_ed`](https://github.com/maxxhvo/dbt_mimic_omop_ed). R runs the main OHDSI pipeline; Python is used for benchmark comparison and text processing.

> The database is derived from MIMIC-IV and MIMIC-IV-ED (PhysioNet credentialed access). The `.duckdb` file, MIMIC data, Athena vocabularies and `.Renviron` are never committed.

All commands are run from the project root.

## Requirements

| Requirement | Version used | Notes |
|---|---|---|
| OMOP database | built by `dbt_mimic_omop_ed` | `data/mimic_to_omop.duckdb` in the ETL repo (~54 GB) |
| [uv](https://docs.astral.sh/uv/) | any recent | manages Python and the virtual environment |
| Python | 3.12 (`>=3.12,<3.14`) | pinned in `.python-version`; uv installs it if missing |
| R | 4.6.x | matches the R version recorded in `renv.lock` |
| Java JDK | 21 | for `rJava`/`CirceR` (cohort SQL generation); run `R CMD javareconf` after installing |
| GitHub token | via `gh` + `gitcreds` | several OHDSI packages install from GitHub |

## Python environment (uv)

Defined in `pyproject.toml` and pinned in `uv.lock`. duckdb is pinned to 1.4.3, the version the ETL used to write the database.

```bash
uv sync
uv run python -c "import duckdb; print('python ok, duckdb', duckdb.__version__)"   # duckdb 1.4.3

# Jupyter kernel
uv run python -m ipykernel install --user --name triage-omop-study --display-name "triage_omop_study (uv)"
```

## R environment (renv)

`renv.lock` pins about 250 packages, including the HADES stack (DatabaseConnector, SqlRender, Capr, CohortGenerator, FeatureExtraction, PatientLevelPrediction). It was derived from the Biostatistics 218 course lock.

```bash
RENV_CONFIG_INSTALL_TRANSACTIONAL=FALSE R -q -e 'renv::restore(prompt = FALSE)'

R -q -e 'library(DatabaseConnector); cat("R ok, duckdb", as.character(packageVersion("duckdb")), "\n")'   # duckdb 1.5.6
R -q -e 'rJava::.jinit(); library(CirceR); cat("Java ok\n")'
```

The restore is non-transactional because one OHDSI GitHub dependency resolves to a nonexistent package `NULL`. With the default transactional restore, that single failure discards the whole restore. The `NULL` message still prints and can be ignored.

`snapshot.type` is `"all"`. Run `renv::snapshot()` only after the library check passes, since a snapshot of an incomplete library overwrites the lock.

## R kernel for notebooks

Notebooks in `notebooks/` run on an R kernel (`IRkernel`, included in `renv.lock`). Jupyter-based editors start kernels in the notebook's folder, where `.Rprofile` is not found, so the kernel is registered to change into the project root and activate renv first:

```bash
mkdir -p ~/.local/share/jupyter/kernels/triage-omop-r
cat > ~/.local/share/jupyter/kernels/triage-omop-r/kernel.json <<EOF
{
  "argv": ["R", "--slave", "-e", "setwd('$PWD'); source('renv/activate.R'); IRkernel::main()", "--args", "{connection_file}"],
  "display_name": "R (triage_omop_study)",
  "language": "R"
}
EOF
```

`$PWD` fills in the project path when the command runs.

## Database connection

`.Renviron` holds the database path and CDM schema:

```bash
cat > .Renviron <<'EOF'
OMOP_DB=${HOME}/Github/dbt_mimic_omop_ed/data/mimic_to_omop.duckdb
OMOP_SCHEMA=omop_gold
EOF
```

Use `${HOME}` with braces or a full path; `.Renviron` does not expand a bare `$HOME`.

Schemas in the database:

| Schema | Contents |
|---|---|
| `mimic` | raw MIMIC-IV / MIMIC-IV-ED tables |
| `athena` | Athena vocabularies (including `concept_ancestor`) and custom mappings |
| `omop` | dbt seeds |
| `omop_silver` | intermediate ETL models |
| `omop_gold` | OMOP CDM tables |

Queries outside dbt name the schema (`omop_gold.visit_occurrence`). OHDSI functions take `cdmDatabaseSchema = Sys.getenv("OMOP_SCHEMA")`.

## Connection checks

```bash
# R, ED visits: 425011
R -q -e 'con <- DBI::dbConnect(duckdb::duckdb(), Sys.getenv("OMOP_DB"), read_only = TRUE); print(DBI::dbGetQuery(con, "SELECT COUNT(*) n FROM omop_gold.visit_occurrence WHERE visit_concept_id = 9203")); DBI::dbDisconnect(con, shutdown = TRUE)'

# Python, ED visits: 425011
OMOP_DB=$(R -s -e 'cat(Sys.getenv("OMOP_DB"))') uv run python -c "import os, duckdb; c = duckdb.connect(os.environ['OMOP_DB'], read_only=True); print(c.sql('SELECT COUNT(*) FROM omop_gold.visit_occurrence WHERE visit_concept_id = 9203').fetchone()[0])"
```

## Database access rules

- The ETL database is opened read-only. R's duckdb (1.5.6) is newer than the ETL's (1.4.3), and writes from the newer version could make the file unreadable for the ETL.
- Notebooks attach the ETL database read-only inside `data/results.duckdb`; cohorts, features and results are written there.
- DuckDB allows many read-only connections or one writer, so any process writing to the ETL database must be closed first.
