# Snowflake + dbt Project: MovieLens Analytics Pipeline

An end-to-end analytics engineering project on the MovieLens dataset. Raw files stored in AWS S3 are loaded into Snowflake and transformed with dbt into tested, documented models.

![Pipeline architecture](docs/pipeline.png)

## Architecture

| Stage | Tool | What happens |
|---|---|---|
| Storage | AWS S3 | Raw MovieLens files |
| Warehouse | Snowflake | Raw tables in `MOVIELENS.RAW` |
| Transformation | dbt | Staging, dimension and fact models, snapshots, seeds and tests |

## dbt lineage

![dbt lineage graph](docs/lineage.png)

## What this project covers

**Snowflake**
- Databases and schemas: `RAW`, `DEV` and `SNAPSHOTS`
- A data mart for analysis-ready tables
- Roles and access control
- Virtual warehouses and compute credits

**dbt**
- Sources and staging models (`src_*`) for movies, ratings, tags, links, genome scores and genome tags
- Dimension and fact tables, including an incremental model (`fct_ratings`)
- Snapshots (SCD Type 2) with `snap_tags`
- Seeds with `seed_movie_release_dates.csv`
- Data tests (`not_null`, `unique`) in `schema.yml`
- Generated documentation and lineage with `dbt docs`

## Project structure

```
netflix/
  models/
    staging/     src_* models built from the raw tables
    dim/         dimension tables
    fact/        fact tables
    mart/        reporting-ready models
    sources.yml  raw source definitions
    schema.yml   descriptions and tests
  seeds/         seed_movie_release_dates.csv
  snapshots/     snap_tags.sql
  analyses/      movie_analysis.sql
  dbt_project.yml
  packages.yml
```

## Getting started

**Requirements:** Python 3.12, Git, and a Snowflake account with a role that can read `MOVIELENS.RAW` and create objects in `MOVIELENS.DEV`.

```powershell
# 1. Clone the repo and open the dbt project
git clone https://github.com/SnehalG24/Snowflake-Dbt-Project.git
cd Snowflake-Dbt-Project/netflix

# 2. Create and activate a virtual environment
py -3.12 -m venv venv
.\venv\Scripts\Activate.ps1

# 3. Install dbt
python -m pip install --upgrade pip
pip install dbt-snowflake==1.9.0

# 4. Install dbt packages
dbt deps
```

### Configure your Snowflake connection

Create `~/.dbt/profiles.yml` (on Windows, `C:\Users\<you>\.dbt\profiles.yml`). This file stays outside the repo, so never commit it.

```yaml
netflix:
  target: dev
  outputs:
    dev:
      type: snowflake
      account: <your_account_identifier>
      user: <your_user>
      password: "{{ env_var('SNOWFLAKE_PASSWORD') }}"
      role: TRANSFORM
      database: MOVIELENS
      warehouse: COMPUTE_WH
      schema: DEV
      threads: 4
```

Set the password in your terminal session before running dbt:

```powershell
$env:SNOWFLAKE_PASSWORD = "<your_password>"
```

### Run it

```powershell
dbt debug      # check the connection
dbt seed       # load seed files
dbt run        # build models
dbt snapshot   # capture snapshot history
dbt test       # run data tests
dbt docs generate
dbt docs serve # browse docs and lineage at http://localhost:8080
```

Or run everything in dependency order with `dbt build`.

## Key learnings

- Keep dbt outputs (`DEV`) separate from raw data (`RAW`).
- Run dbt commands from the folder that contains `dbt_project.yml`.
- YAML is indentation-sensitive, so many configuration errors are spacing problems.
- Warehouses use credits, so set a short auto-suspend and watch trial limits.
- Incremental models need a unique key when late or duplicate timestamps are possible.

## Acknowledgements

- Built while following Darshil Parmar's data engineering tutorial. Original project: https://github.com/darshilparmar/dbt-databuildtool--masterclass-netflix-project
- Dataset: MovieLens, from GroupLens Research.
