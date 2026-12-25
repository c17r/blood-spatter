# starter_auth

A todo API with accounts in [Blood](https://blood-lang.org), built with [spatter](https://github.com/c17r/blood-spatter).

```sh
spatter dev     # run it, and restart it whenever you save a file
blood test      # run the tests
```

Then open http://127.0.0.1:8080/docs to see the API and try it.

| File | What is in it |
|---|---|
| `main.blood` | Settings and startup |
| `api.blood` | Which part of the API is where |
| `users.blood` | Registering, signing in and out |
| `passwords.blood` | How passwords are stored |
| `todos.blood` | The todos, and their queries |
| `database.blood` | The tables |
| `app_tests.blood` | The tests |
| `app.toml` | Settings |
| `.env` | The secret that signs cookies. Git ignores it |

The app doesn't start without `APP__SECRET`. If you don't have a `.env`, for example after cloning, make one:

```sh
echo "APP__SECRET=$(openssl rand -hex 32)" > .env
```

> [!WARNING]
> Sign-in uses Blood's own cryptography, which is unaudited. Blood says not to use it in production.

## With Docker

```sh
docker build -t starter_auth .
docker run -p 8080:8080 -v starter_auth_data:/data --env-file .env starter_auth
```

Outside development, browsers only get the sign-in cookie over HTTPS, so put a proxy in front.

The guides on [databases](https://github.com/c17r/blood-spatter/blob/dev/docs/database.md), [pages](https://github.com/c17r/blood-spatter/blob/dev/docs/pages.md), [forms](https://github.com/c17r/blood-spatter/blob/dev/docs/forms.md) and [running in production](https://github.com/c17r/blood-spatter/blob/dev/docs/production.md) say what to do next.
