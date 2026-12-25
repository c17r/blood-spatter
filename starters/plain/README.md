# starter_plain

A todo API in [Blood](https://blood-lang.org), built with [spatter](https://github.com/c17r/blood-spatter).

```sh
spatter dev     # run it, and restart it whenever you save a file
blood test      # run the tests
```

Then open http://127.0.0.1:8080/docs to see the API and try it.

| File | What is in it |
|---|---|
| `main.blood` | Settings and startup |
| `todos.blood` | The API, and its queries |
| `database.blood` | The tables |
| `todos_tests.blood` | The tests |
| `app.toml` | Settings |

## With Docker

```sh
docker build -t starter_plain .
docker run -p 8080:8080 -v starter_plain_data:/data starter_plain
```

The guides on [databases](https://github.com/c17r/blood-spatter/blob/dev/docs/database.md), [pages](https://github.com/c17r/blood-spatter/blob/dev/docs/pages.md), [forms](https://github.com/c17r/blood-spatter/blob/dev/docs/forms.md) and [running in production](https://github.com/c17r/blood-spatter/blob/dev/docs/production.md) say what to do next.
