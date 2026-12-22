# Portable Data Stack with Mage

This application is a containerized Analytics suite for an imaginary company selling postcards. The company sells both directly but also through resellers in the majority of European countries.

## Stack

- Mage
- Docker (docker compose)
- DuckDB
- dbt core
- Superset

## Interested in the data model?

Generation of example data and the underlying dbt-core model is available in the [postcard-company-datamart](https://github.com/cnstlungu/postcard-company-datamart) project  

## For other orchestration options using the same dbt-core model check the below:
- [portable-data-stack-dagster](https://github.com/cnstlungu/portable-data-stack-dagster)
- [portable-data-stack-airflow](https://github.com/cnstlungu/portable-data-stack-airflow)
- [portable-data-stack-sqlmesh](https://github.com/cnstlungu/portable-data-stack-sqlmesh)

Implementations with different tools, not using the dbt-core model:
- [portable-data-stack-bruin](https://github.com/cnstlungu/portable-data-stack-bruin)
- [postcard-company-dataform](https://github.com/cnstlungu/postcard-company-dataform)

### System requirements
* [Docker](https://docs.docker.com/engine/install/)

## Setup

1. Rename `.env.example` file to `.env` and set your desired Superset password. Remember to never commit files containing passwords or any other sensitive information.

   The `SUPERSET_SECRET_KEY` in `.env.example` is a placeholder that every fork
   of this repository shares, and Superset signs session cookies with it.
   Generate your own before the stack is reachable by anyone but you:

   ```bash
   openssl rand -base64 42
   ```

2. With **Docker engine** installed, change directory to the root folder of the project (also the one that contains `docker-compose.yml`) and run

    `docker compose up --build`

3. Once the Docker suite has finished loading, open up [Mage](http://localhost:6789/pipelines?_limit=30), click on the pipeline `grateful flower`, and create a `Run@once` trigger. (Authentication is disabled in this local demo setup, so no Mage login is required.)

![Pipelines](resources/pipelines_overview.png "Pipelines")

![Run@once](resources/run_once_trigger.png "Trigger")

![Done Running](resources/done_running.png "Done Running")

4. When the pipeline completes, `shared/db/datamart.duckdb` is populated and you can open the [Superset interface](http://localhost:8088).


### Demo Credentials

Demo credentials are set in the .env file mentioned above. 

### Ports exposed locally (bound to `127.0.0.1`)
* Mage: 6789
* Superset: 8088

Generated Parquet files are saved in the **shared/parquet** folder.

The data is fictional and automatically generated. Any similarities with existing persons, entities, products or businesses are purely coincidental.

### General flow

1. Generate test data as Parquet files using Python (`generator`)
2. Orchestrate the dbt pipeline (`grateful_flower`) in Mage, running dbt blocks directly against the Parquet files via DuckDB (`dbt-duckdb`):
    - `dbt deps`: installs dbt packages
    - `dbt seed`: seeds the DuckDB warehouse with static data (e.g. geography)
    - `dbt run`: reads Parquet sources into staging and builds the fact and dimension tables in `shared/db/datamart.duckdb`
    - `dbt test`: runs data quality tests against the built models
3. Analyze and visually explore the data using Superset or directly query `shared/db/datamart.duckdb`

For superset, the default credentials are set in the .env file: user = admin, password = admin


## Overview of architecture

The docker process will begin building the application suite. The suite is made up of the following components, each within its own docker container:
* **generator**: a Python script, from the [postcard-company-datamart](https://github.com/cnstlungu/postcard-company-datamart) project, that generates the example data and exports it to parquet files
* **dbt**: copies the data model from the [postcard-company-datamart](https://github.com/cnstlungu/postcard-company-datamart) project into
  `dbt/postcard_company`, where Mage runs it. Edits you make there survive
  restarts; they are replaced only when `DATAMART_REF` moves to a different
  version of the model.
* **mage**: this is the orchestrator tool that will trigger the ETL tasks; its GUI is locally available on port 6789; 
* **superset**: this contains the web-based Business Intelligence application we will use to explore the data; exposed on port 8088; built from the [postcard-company-datamart](https://github.com/cnstlungu/postcard-company-datamart) project, dashboard included.

The generator, the dbt project and Superset with its dashboard are not kept in this
repository. Docker builds them straight from [postcard-company-datamart](https://github.com/cnstlungu/postcard-company-datamart), by git URL, at the tag
set by `DATAMART_REF` in `docker-compose.yml`, so every portable data stack
runs the same model and the same dashboard. To build from a newer tag or a
branch instead:

```bash
DATAMART_REF=main docker compose build
```

Once the docker building process has completed, we may open the Mage GUI (locally: localhost:6789) to view the orchestration of our tasks.


After the DAGs have completed you can either analyze the data using the querying and visualization tools provided by Superset (available locally on port 8088), or query the Data Warehouse (available as a DuckDB Database)

![Apache Superset](resources/superset.png "Superset")


## Credits

Inspired by:
- [Mage documentation](https://docs.mage.ai/getting-started/setup)
