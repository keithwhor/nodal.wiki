## Setup
Set up your test database by running `nodal db:create --env test` and `nodal db:bootstrap --env test`.

You can add seed data to the test db in the `config/seed.json` file.  Here's an example.

```json
{

  "development": {},

  "test": {
    "Code": [
      {
        "code": "abc123",
        "type": "lyft",
        "available": "true"
      },
      {
        "code": "abc124",
        "type": "lyft",
        "available": "true"
      },
      {
        "code": "abc125",
        "type": "lyft",
        "available": "true"
      }
    ]
  },

  "production": {}

}
```

You'll need to re-run `nodal db:seed --env test` every time you want to update the seed file.

There are example tests in the `test/tests` directory.

## Run Your Tests
Run tests with `npm run test`.