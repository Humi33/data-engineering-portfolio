# data-engineering-portfolio

My practice project for learning **dbt** with **DuckDB** as the local database.

## What this is (and isn't)

The dbt project in [`jaffle_shop_3/`](jaffle_shop_3/) is **dbt Labs' Jaffle Shop tutorial project**, the sample
project that `dbt init` creates. The models, seeds, macro and tests were written by dbt Labs, not by me.
I used it to learn how a dbt project is laid out and how to run it against DuckDB.

What I did myself:

- Set up dbt and connected it to a local DuckDB database (my profile is named `jaffle_shop_duckdb`).
- Installed the `dbt_utils` package (the pinned version is in `package-lock.yml`).
- Ran the seeds, staging models and mart models with `dbt build`.

The `ingestion/`, `sql/`, `docker-compose.yml` and `requirements.txt` files are empty placeholders for a
planned next step: loading my own data into DuckDB before dbt models it. They contain no code yet.

For my own dbt + DuckDB work, see [RemovalTrail](https://github.com/Humi33/removaltrail).

## Project layout

```
jaffle_shop_3/
  seeds/      raw CSV data for a fictional cafe (customers, orders, items, products, stores, supplies)
  models/
    staging/  one cleaned view per raw table (stg_*)
    marts/    business tables: customers, orders, order_items, products, locations, supplies
  macros/     cents_to_dollars
```

## How to run it

1. Install dbt with the DuckDB adapter: `pip install dbt-duckdb`
2. Add a profile called `jaffle_shop_duckdb` to `~/.dbt/profiles.yml`, for example:

   ```yaml
   jaffle_shop_duckdb:
     target: dev
     outputs:
       dev:
         type: duckdb
         path: jaffle_shop.duckdb
   ```

3. From inside `jaffle_shop_3/`, run:

   ```
   dbt deps
   dbt build
   ```

The DuckDB file, `target/` and `logs/` are created locally and are not committed.

## Credits and licence

The Jaffle Shop project and its data are by [dbt Labs](https://github.com/dbt-labs), from their
public tutorial repositories (for example [jaffle-shop](https://github.com/dbt-labs/jaffle-shop)).
All rights in those files stay with dbt Labs, under the terms of their original repository.
This repo adds no licence of its own because it has no original code of mine yet.
