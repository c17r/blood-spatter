# spatter

A web framework for [Blood](https://blood-lang.org), inspired by ASP.NET.

> [!WARNING]
> Spatter is an early pre-alpha, like Blood itself, and will change without backward compatibility. It targets Blood 0.0.26 on macOS and Linux.

```sh
spatter new my-site --site    # a website with accounts, a database and tests
spatter new my-shop --auth    # or an API with the same
cd my-shop
spatter dev                   # runs it, and restarts it whenever you save a file
```

- [Getting started](docs/getting-started.md): install spatter and build your first API
- [Build a site](docs/site.md): start with a website that has pages, forms and accounts
- [Coming from ASP.NET](docs/coming-from-aspnet.md): what you know, and what it is called here
- [Coming from Laravel](docs/coming-from-laravel.md), in PHP, and [from Laravel Rust](docs/coming-from-laravel-rust.md)
- [Database](docs/database.md): tables, queries, transactions and PostgreSQL
- [Pages](docs/pages.md): HTML, layouts, error pages and public files
- [Forms and sessions](docs/forms.md): forms, messages, sessions and sign-in pages
- [Background jobs](docs/jobs.md): work after the response, again when it fails, or on a schedule
- [Live updates](docs/live.md): pages that change by themselves
- [Response caching](docs/caching.md): keeping answers for a while
- [Running in production](docs/production.md): Docker, HTTPS, restarts and backups
- [Reference](spatter/README.md): every feature and setting

## Working on spatter itself

| Folder | What is in it |
|---|---|
| `spatter/` | The framework |
| `spatter-sql/` | What spatter keeps in a database, for apps that have one |
| `cli/` | The `spatter` command |
| `starters/` | The apps that `spatter new` creates, and the files they share. Run `cli/embed.sh` after changing one |
| `examples/` | A small app without a database |
| `docs/` | The guides and the [product spec](docs/spec.md) |

```sh
blood pkg fetch
blood check
blood test
```

`blood_src` is the source of Blood, for reference. Nothing here needs it to build.

[MIT license](LICENSE)
