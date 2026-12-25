# spatter

A web framework for [Blood](https://blood-lang.org), inspired by ASP.NET.

> [!WARNING]
> Spatter is an early pre-alpha, like Blood itself, and will change without backward compatibility. It targets Blood 0.0.22 on macOS and Linux.

```blood
@derive(spatter.Api)
pub service Todos {
    @http.get(path: "/todos/{id}")
    fn get(id: u64) -> Todo fails { std.NotFound }
}

pub fn main() fails { std.sys.IoError, http.RouteConflict } {
    provide { spatter.Host, Todos.Memory, Todos.App, spatter.Defaults } {
        spatter.run()?
    }
}
```

The whole app, with tests, is in [`examples/todo`](../examples/todo/main.blood).

- **`spatter.Api`** generates `Todos.App`, which answers requests, and `Todos.Client`, a typed client. Routes use Blood's own `@http.*` attributes.
- **`spatter.Host`** is the machine the app runs on: files, network, clock and a log on stderr. Tests leave it out.
- **`spatter.run()`** reads the settings and serves until Ctrl-C or a termination signal, then lets open requests finish.

## Defaults

`spatter.Defaults` goes last in `provide`, because the last layer listed sees the request first.

| Layer | What it does |
|---|---|
| `spatter.RequestLog` | Logs each request and answers with `X-Request-Id`. Anything a handler logs through `std.Log` carries the same ID |
| `spatter.SecurityHeaders` | Adds `X-Content-Type-Options`, `X-Frame-Options` and `Referrer-Policy` unless the app set them |
| `spatter.ProblemErrors` | Gives errors without a body, such as an unknown path, a JSON body (RFC 9457) |
| `spatter.Health` | Answers `GET /health`, unless the app has that route |

To leave one out, list the ones you want instead of `spatter.Defaults`, followed by `std.Log.Null`:

```blood
provide { spatter.Host, Todos.Memory, Todos.App, spatter.Health, spatter.RequestLog, std.Log.Null } { .. }
```

`std.Log.Null` is the silent log that `spatter.Host` builds on. To send the log somewhere else, provide `std.sys.Host`, `spatter.ConsoleControl.None` and your own `std.Log` layer instead of `spatter.Host`.

Requests that aren't valid HTTP, or whose body is too large, are refused before any layer sees them. They aren't logged and get a plain-text error.

## Your own middleware

Middleware is a layer that wraps `http.App`. The trailing `..` passes everything else through.

```blood
pub layer PoweredBy: http.App needs { http.App } {
    fn handle(mut req: http.Request) -> http.Response {
        http.App.handle(mut req).with_header("X-Powered-By", "spatter")
    }
    ..
}
```

## Settings

Sources, where later ones win and every file is optional:

1. `app.toml`
2. `app.<environment>.toml`, such as `app.development.toml`
3. `.env`
4. environment variables

`SPATTER_ENV` names the environment. It is `production` unless you set it. Files are read from the directory the app starts in.

| Setting | Default | |
|---|---|---|
| `server.port` | `8080` | `PORT` works too |
| `server.address` | `127.0.0.1` | Use `0.0.0.0` in a container |
| `server.max_body` | `1048576` | Bytes |
| `server.shutdown_ms` | `5000` | How long open requests may take to finish |
| `log.level` | `info` | `trace`, `debug`, `info`, `warn` or `error` |
| `log.format` | `auto` | `auto`, `text` or `json` |

In `.env` and environment variables, write two underscores between the parts: `LOG__FORMAT=json`.

Your own settings come from the same places. Add the `config` package and:

```blood
@derive(config.Config)
struct Shop {
    @config.Config(key: "shop.name")
    name: str = "unnamed",
    @config.Config(key: "shop.db", env: "DATABASE_URL")
    db: str = "shop.db",
}

let shop = spatter.load<Shop>()?
```

## Running in production

- Put a proxy such as Caddy or nginx in front for HTTPS.
- Run it under something that restarts it. A bug such as an out-of-range index ends the whole process.
