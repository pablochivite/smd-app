# smd-app

Personal finance ledger for the command line: balances, spending and monthly reports from a CSV file.

## Run it

    uv run ledger balance
    uv run ledger spending

## Run it with Docker

The API, a PostgreSQL database and the web page, each in its own container.

1. Copy `.env.example` to `.env`, and in `.env` choose a password of your own for the database. `.env` is never committed.

        cp .env.example .env

2. Start everything:

        docker compose up --build

3. Open the page at http://localhost:8080. The API is at http://localhost:8000/api, with its documentation at http://localhost:8000/docs.

4. The database starts empty. To load the CSV file, run the command line on your computer against the database of Compose, with the password of `.env`:

        DATABASE_URL=postgresql://ledger:<password>@localhost:5432/ledger uv run ledger import

`docker compose down` stops the application and keeps the data in the volume `pgdata`; `docker compose down -v` deletes it too.

## Roadmap

- Monthly report of income and spending
- A database instead of a CSV file
- A web API and a dashboard

## Author

pablochivite
