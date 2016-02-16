We used to (pre 0.7.5) have an option on Nodal new for heroku support that both generated a app.json for 1 click deploy as well as added the readme on how to use on heroku.

Using the regular heroku workflow and nodal's standard ``package.json`` works just fine.

## Deploying to Heroku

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