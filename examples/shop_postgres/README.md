# The shop, with PostgreSQL

The routes of `examples/shop`, with the data in a database through
[Zypg](https://github.com/zysu-lang/zypg).

It needs a PostgreSQL server that asks for passwords with `scram-sha-256`, and an empty
database. Create the tables, and start the shop with the same variables that `psql` uses:

    export PGHOST=localhost PGPORT=5432 PGUSER=shop PGPASSWORD=secret PGDATABASE=shop
    psql -f tables.sql
    zysu run

http://localhost:8080/docs has the routes. The connection does not use TLS: see
`src/settings.sz` before you use a server on another machine.

| File | |
|---|---|
| `src/list_users.sz`, `src/take_stock.sz` and others | one question each, with `@Zypg.query` |
| `src/database.sz` | the pool, the transaction of a request, and what a failure means |
| `src/users.sz`, `src/orders.sz`, `src/logins.sz` | the routes |

- The stock never goes below zero, even with many orders at once.
- A 201 is sent only after the commit. A route that fails undoes what it did.
- `GET /orders/all.csv` is written in parts while the rows arrive.
- While the database is away the answers are 503, and the shop recovers by itself.
- With `OTEL_EXPORTER_OTLP_ENDPOINT` each request sends a trace.
