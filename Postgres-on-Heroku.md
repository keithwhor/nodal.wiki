Nodal works with Heroku and Postgres out of the box

## Setting up Postgres on Heroku

Make sure you have the [Heroku Toolbelt](https://toolbelt.heroku.com/) installed locally on your machine.

Start by making sure you've [added a Postgres database to your Heroku app](https://devcenter.heroku.com/articles/heroku-postgresql), which you can also run on the command line as:

``heroku addons:create heroku-postgresql:hobby-dev``

This will add an environment variable to your Heroku app labeled DATABASE_URL, which is also what ``db.json`` has set for connectionString by default for your production database entry.

You can also login to [Heroku's postgres management tool](https://postgres.heroku.com/databases) to find out more info, or to get all the connection details in order to connect to the database remotely with a database management tool.

## Running nodal db commands on Heroku

You can run commands on heroku remotely using the ``heroku run`` command.

So, all the standard Nodal db commands can be run:

``heroku run nodal db:prepare``

