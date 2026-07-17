# dbt Learning Sandbox

This is a practice dbt project I use to build hands-on dbt skills while following official dbt learning resources. The project is based on the classic Jaffle Shop learning dataset and runs locally with dbt Core, VS Code, and BigQuery.

The goal of this repo is to practice core dbt concepts:

- dbt project structure
- BigQuery connection setup
- sources and staging models
- marts models
- generic and singular tests
- source freshness
- dbt documentation

## Project Structure

- `models/staging/` contains source-cleaning models.
- `models/marts/` contains final business-facing models.
- `tests/` contains singular data tests.
- `dbt_project.yml` defines the dbt project configuration.
- `profiles.example.yml` shows the expected BigQuery profile shape.
- `profiles.yml` is intentionally ignored because it contains local connection settings.

## Setup

1. Create and activate a Python virtual environment.
2. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```
3. Move your Google service account JSON outside this project folder.
4. Set local environment variables:

   ```bash
   export DBT_PROFILES_DIR="$PWD"
   export DBT_BIGQUERY_PROJECT="jaffle-shop-502020"
   export DBT_BIGQUERY_DATASET="dbt_ruby_dev"
   export DBT_BIGQUERY_KEYFILE="/absolute/path/to/service-account.json"
   export DBT_BIGQUERY_LOCATION="US"
   ```
5. In BigQuery, create or confirm these source tables:

   - `jaffle_shop.customers` from `pdmvwt5vvoxo-jaffle_shop_customers.csv`
   - `jaffle_shop.orders` from `2c6zaeunjgb6-jaffle_shop_orders.csv`
   - `stripe.payment` from `yd89s4l0gnwd-stripe_payments.csv`
6. Validate and build:

   ```bash
   dbt debug
   dbt parse
   dbt build
   dbt docs generate
   dbt docs serve
   ```

## BigQuery Notes

BigQuery uses this structure:

```text
project -> dataset -> table
```

For this project:

- raw source data lives in `jaffle_shop` and `stripe`
- dbt-built models are created in `dbt_ruby_dev`

No Google Cloud Storage bucket is required for this practice project because the CSV files are small and can be loaded directly into BigQuery tables.

## Credential Safety

Do not commit Google service account JSON files. The key file should live outside the project folder, such as:

```text
/Users/ruby/.dbt/keys/
```

The local `profiles.yml` should read the key path from `DBT_BIGQUERY_KEYFILE`.

## VS Code

Recommended extensions:

- Python
- YAML
- dbt Power User
- SQLFluff

Set the VS Code Python interpreter to your project virtual environment.
