# Rails application for field service teams

[`app`](app) · [`db`](db) · [`test`](test) · [`.github/workflows/ci.yml`](.github/workflows/ci.yml)

## Verification

```sh
bundle exec rails test
```

Use a disposable test database. Exercise the transition from inquiry to job and make sure records are isolated across accounts. Check CI before changing dependency versions.

Optional skill `gh-fix-ci`. Report what you ran, the result and any checks still pending.
