# starter_site

A website with accounts in [Blood](https://blood-lang.org), built with [spatter](https://github.com/c17r/blood-spatter). Everyone who registers has a list of things to do.

```sh
spatter dev     # run it, and restart it whenever you save a file
blood test      # run the tests
```

Then open http://127.0.0.1:8080. While `spatter dev` runs, the browser shows every change by itself.

| File | What is in it |
|---|---|
| `main.blood` | Settings and startup |
| `site.blood` | The home page, which pages are where, and the error pages |
| `todo_pages.blood` | The pages with todos |
| `todos.blood` | The todos, and their queries |
| `account_pages.blood` | Registering, signing in and out, and changing a password |
| `accounts.blood` | Accounts, and their queries |
| `passwords.blood` | How passwords are stored |
| `database.blood` | The tables |
| `templates/` | The HTML. `templates/layout.html` is around every page |
| `views.blood` | Made from `templates/`. Keep it in git, but don't change it |
| `public/` | Files that everyone can read, such as the styles in `site.css` |
| `site_tests.blood` | The tests |
| `app.toml` | Settings |
| `.env` | The secret that signs cookies. Git ignores it |

The site doesn't start without `APP__SECRET`. If you don't have a `.env`, for example after cloning, make one:

```sh
echo "APP__SECRET=$(openssl rand -hex 32)" > .env
```

> [!WARNING]
> Sign-in uses Blood's own cryptography, which is unaudited. Blood says not to use it in production.

People sign in with a name and a password. The site has no e-mail addresses, so there is no "forgot password": **someone who forgets it can't get back into their account**.

## With Docker

```sh
docker build -t starter_site .
docker run -p 8080:8080 -v starter_site_data:/data --env-file .env starter_site
```

Outside development, browsers only get the sign-in cookie over HTTPS, so put a proxy in front.

## What next

- [Build a site](https://github.com/c17r/blood-spatter/blob/dev/docs/site.md) adds a page, a field and a test to this site.
- [Pages](https://github.com/c17r/blood-spatter/blob/dev/docs/pages.md) also shows how to offer an API next to the pages.
- [Forms and sessions](https://github.com/c17r/blood-spatter/blob/dev/docs/forms.md) covers more kinds of fields, and files that people send.
- [Background jobs](https://github.com/c17r/blood-spatter/blob/dev/docs/jobs.md), [live updates](https://github.com/c17r/blood-spatter/blob/dev/docs/live.md) and [response caching](https://github.com/c17r/blood-spatter/blob/dev/docs/caching.md)
- [Running in production](https://github.com/c17r/blood-spatter/blob/dev/docs/production.md)
