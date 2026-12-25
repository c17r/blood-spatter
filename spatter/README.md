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

- **`spatter.Api`** generates `Todos.App`, which answers requests, and `Todos.Client`, a typed client. Routes use Blood's own `@http.*` attributes. `@http.api(prefix: "/api")` on the service goes in front of all of them.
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

## Validation

Put the rules in the types of the request body. A handler then never sees a value that breaks one.

```blood
pub type Title = str where self.len() > 0 && self.len() <= 80
pub type Priority = u8 where 1 <= self && self <= 5

@derive(std.Json)
pub struct NewTodo {
    @spatter.validation(message: "Give the todo a title of up to 80 characters") pub title: Title,
    pub priority: Priority,
}
```

A body that breaks a rule is answered with `422` and every invalid field at once:

```json
{
  "title": "Unprocessable Content",
  "status": 422,
  "errors": {
    "title": ["Give the todo a title of up to 80 characters"],
    "priority": ["must be between 1 and 5"]
  }
}
```

- `@spatter.validation` is optional. Without it the message comes from the rule: ranges, lengths, enum names, types and missing fields all have one. A rule spatter can't put into words, such as `self.starts_with("@")`, gives `is not valid`, so write a message for those.
- Fields go by their JSON names, and nested ones by their path: `address.city`, `stops[2].name`.
- A field is required unless it is an `Option` or has a default (`pub pinned: bool = false`).
- Answers never repeat the value that was sent. At most 100 fields are listed.
- `self.len()` counts bytes, so `é` counts as 2. The message says so when that is why a text is too long.

Limits:

- Blood 0.0.22 can't read a type with a rule inside `Option<..>` or `Vec<..>`. Use a plain type there and check it in the handler.
- Only JSON bodies are explained this way. For forms, and for path and query parameters, Blood stops at the first invalid one.
- In a type that contains itself, the inner ones are reported as a whole.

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
