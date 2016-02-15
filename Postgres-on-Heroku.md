Nodal works with Heroku and Postgres out of the box

## Setting up Postgres on Heroku

Start by making sure you've [added a Postgres database to your Heroku app](https://devcenter.heroku.com/articles/heroku-postgresql).

This will add an environment variable to your Heroku app labeled DATABASE_URL, which is also what ``db.json`` has set for connectionString by default for your production database entry.

You can also login to [Heroku's postgres management tool](https://postgres.heroku.com/databases) to find out more info, or to get all the connection details in order to connect to the database remotely with a database management tool.

## Running nodal db commands on Heroku

TO DO: some help? How do I run `db:prepare` / `db:migrate` / `db:seed` on heroku?


## ^^ LEAVING YOUR ABOVE UNCHANGED FOR NOW 

We used to (pre 0.7.5) have an option on Nodal new for heroku support that both generated a app.json for 1 click deploy as well as added the readme on how to use on heroku. I will post those below

Note: the button in the readme will do an auto-deploy to Heroku if added to your readme

**was in readme.md**

## Deploying to Heroku

Make sure you have the [Heroku Toolbelt](https://toolbelt.heroku.com/) installed.

```
heroku create
git push heroku master
heroku addons:create heroku-postgresql:hobby-dev
heroku run nodal db:prepare
heroku open
```

Alternatively, you can deploy your own copy of the app using the web-based flow:

[![Deploy to Heroku](https://www.herokucdn.com/deploy/button.png)](https://heroku.com/deploy)


## app.json example

```json
{
  "name": "My Nodal App",
  "description": "A Nodal Application",
  "logo": "https://raw.githubusercontent.com/keithwhor/nodal/master/nodal.png",
  "keywords": [
    "node",
    "nodal"
  ],
  "scripts": {
    "postdeploy": "nodal db:prepare"
  },
  "env": {
    "NODE_ENV": "production"
  },
   "addons": ["heroku-postgresql"]
}
```

