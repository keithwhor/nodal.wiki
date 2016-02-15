Nodal works with Heroku and Postgres out of the box

## Setting up Postgres on Heroku

Start by making sure you've [added a Postgres database to your Heroku app](https://devcenter.heroku.com/articles/heroku-postgresql).

This will add an environment variable to your Heroku app labeled DATABASE_URL, which is also what ``db.json`` has set for connectionString by default for your production database entry.

You can also login to [Heroku's postgres management tool](https://postgres.heroku.com/databases) to find out more info, or to get all the connection details in order to connect to the database remotely with a database management tool.

## Running nodal db commands on Heroku

TO DO: some help? How do I run `db:prepare` / `db:migrate` / `db:seed` on heroku?