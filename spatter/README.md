# spatter

A web framework for [Blood](https://blood-lang.org), inspired by ASP.NET.

> [!WARNING]
> Spatter is an early pre-alpha, like Blood itself, and will change without backward compatibility. It targets Blood 0.0.26 on macOS and Linux.

```blood
@derive(spatter.Api)
pub service Todos {
    @http.get(path: "/todos/{id}")
    fn get(id: u64) -> Todo fails { std.NotFound }
}

pub fn main() fails { std.sys.IoError, http.RouteConflict } {
    provide { spatter.Host, Todos.Memory, Todos.Http.App, spatter.Defaults } {
        spatter.run()?
    }
}
```

The whole app, with tests, is in [`examples/todo`](../examples/todo/main.blood). New to spatter? Read [Getting started](../docs/getting-started.md) first. This page is the reference.

- **`spatter.Api`** generates `Todos.Http.App`, which answers requests, and `Todos.Http.Client`, a typed client. Routes use Blood's own `@http.*` attributes. `@http.Api(prefix: "/api")` on the service goes in front of all of them.
- **`spatter.Host`** is the machine the app runs on: files, network, clock and a log on stderr. Tests leave it out.
- **`spatter.run()`** reads the settings and serves until Ctrl-C or a termination signal, then lets open requests finish.

## Defaults

`spatter.Defaults` goes last in `provide`, because the last layer listed sees the request first.

| Layer | What it does |
|---|---|
| `spatter.RequestLog` | Logs each request and answers with `X-Request-Id`. Anything a handler logs through `std.Log` carries the same ID |
| `spatter.SecurityHeaders` | Adds `X-Content-Type-Options`, `X-Frame-Options` and `Referrer-Policy` unless the app set them |
| `spatter.ProblemErrors` | Gives errors without a body, such as an unknown path, a JSON body (RFC 9457). Browsers get a [page](../docs/pages.md#errors) |
| `spatter.RequestCookies` | Lets handlers set cookies and [send files](../docs/forms.md#files). [Sessions, messages and tokens in forms](../docs/forms.md) need it |
| `spatter.Health` | Answers `GET /health`, unless the app has exactly that route. One such as `/{id}` doesn't count |
| `spatter.LiveScript` | Serves the script for [live updates](../docs/live.md), and tells you in development when a page forgot it |
| `spatter.Docs` | Answers `/docs` and `/openapi.json` in development. See [API docs](#api-docs) |

To leave one out, list the ones you want instead of `spatter.Defaults`, followed by `spatter.Base`:

```blood
provide { spatter.Host, Todos.Memory, Todos.Http.App, spatter.Health, spatter.RequestLog, spatter.Base } { .. }
```

`spatter.Base` is what spatter's own layers stand on, and holds the plain error page and the silent log that `spatter.Host` builds on. To send the log somewhere else, provide `std.sys.Host`, `spatter.ConsoleControl.None` and your own `std.Log` layer instead of `spatter.Host`.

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

- Blood 0.0.26 can't read a type with a rule inside `Option<..>` or `Vec<..>`. Use a plain type there and check it in the handler.
- [Forms on a page](../docs/forms.md) say the same next to each field. For path and query parameters, and for `@http.form` in an API, Blood stops at the first invalid one.
- In a type that contains itself, the inner ones are reported as a whole.

## Sign-in and permissions

> [!WARNING]
> Sign-in uses Blood's own cryptography, which is unaudited. Blood says not to use it in production.

Endpoints are open unless you mark them:

```blood
@http.get(path: "/me")
@spatter.auth                       // anyone who signed in
fn me() -> str

@http.delete(path: "/todos/{id}")
@spatter.auth(role: "admin")        // only with this role
fn remove(id: u64) -> () fails { std.NotFound }

@http.put(path: "/todos/{id}")
@spatter.auth(policy: can_edit)     // only if your function says so
fn edit(id: u64) -> ()
```

```blood
pub fn can_edit() -> bool needs { spatter.User } { spatter.User.has_role("editor") || spatter.User.has_role("admin") }
```

- `@spatter.auth` on the service covers all its endpoints, except those with `public: true` in their route. An endpoint's own `@spatter.auth` then comes on top.
- Strangers get `401`, and people who may not get `403`, before anything else of the request is read.
- A policy can use `spatter.User` and the service it protects.
- In a handler, `spatter.User` says who is calling: `signed_in()`, `name()` and `has_role(..)`.

Checking passwords is up to your app. Once you have, sign the caller in:

```blood
spatter.Auth.sign_in("ada", ["admin"])            // a cookie, for browsers
let token = spatter.Auth.token("ada", ["admin"])  // for API clients, which send `Authorization: Bearer <token>`
```

`spatter.Auth.sign_out()` removes the cookie. The layer that calls these needs `spatter.Auth.Cookies` or `spatter.Auth.Tokens`.

Then say in `main` what the app accepts: `spatter.Auth.Cookie`, `spatter.Auth.Jwt` or `spatter.Auth.JwtAndCookie`. Without one, an app with `@spatter.auth` doesn't compile.

```blood
provide { spatter.Host, Todos.Memory, Todos.Http.App, spatter.Auth.Cookie, spatter.Defaults } { .. }
```

Set `app.secret` to at least 32 random characters, for example from `openssl rand -hex 32`. Keep it out of your repository. The app doesn't start without it.

In tests, `spatter.Auth.Test` needs no secret:

```blood
provide { Todos.Memory, Todos.Http.App, spatter.Auth.Test, spatter.Defaults } {
    spatter.Auth.sign_in("ada", ["member"])
    assert http.call(.Delete, "/todos/1").status == 403
}
```

Good to know:

- A sign-in is valid until it expires. Taking away a role, or signing out, doesn't end cookies and tokens that were copied elsewhere. Changing `app.secret` ends all of them. With `spatter.sql.SignIns` you can [end cookies early](../docs/forms.md#end-sign-ins-early).
- Pages can send strangers to a [sign-in page](../docs/forms.md#sign-in-pages).
- Cookies are only sent over HTTPS, except when `SPATTER_ENV` is `development`. Other sites can't send them along with a form or a script, but they can with a link, so a `GET` should never change anything.
- Always use `spatter.Api` or `spatter.Pages` with `@spatter.auth`. On a service that derives Blood's plain `http.Api`, it **compiles and protects nothing**.

## Rate limits

```blood
@http.post(path: "/login")
@http.body(login)
@spatter.limit(per_minute: 5)
fn login(login: Login) -> str
```

Add `spatter.RateLimit` before the sign-in layer in `provide`. A caller who asks more often gets `429` with `Retry-After`. `limit.per_minute` sets a limit for the app as a whole, which applies as well.

A limit counts per signed-in caller, and otherwise per address. Blood doesn't tell an app where a request came from, so the address has to come from your proxy: name the header it uses in `limit.address_header`. **Without that, all strangers share one limit**, and one of them can use up your login. Only set it when every request comes through that proxy, because anyone else can make the header up.

A caller may use the whole minute's worth at once. Counts are kept in memory, so they start again with the app.

## Calls from other sites (CORS)

Browsers don't let a page on another site read your API's answers. To allow it, add `spatter.Cors` after the sign-in layer and list the sites:

```toml
[cors]
origins = ["https://app.example.com"]
```

As an environment variable, put commas between them: `CORS__ORIGINS=https://a.example,https://b.example`. `cors.credentials = true` lets those pages use the sign-in cookie, which browsers only send between addresses of the same site, such as `app.example.com` and `api.example.com`. From elsewhere, use tokens.

With everything in place, the order is:

```blood
provide {
    spatter.Host, Todos.Memory, Todos.Http.App,
    spatter.RateLimit, spatter.Auth.Cookie, spatter.Cors, spatter.Defaults
} { .. }
```

## API docs

Run the app with `SPATTER_ENV=development` and open `/docs`. The page lists every endpoint with its inputs, rules, answers and permissions, and can send requests to try them. `/openapi.json` has the same as an OpenAPI 3.1 document, for tools that generate clients or import an API.

Both come from your code. The comment above an endpoint describes it, and its first line is the summary:

```blood
/// Add a todo.
///
/// It goes to the end of the list.
@http.post(path: "/todos", status: 201)
@http.body(todo)
fn add(todo: NewTodo) -> Todo
```

Comments on types and their fields are shown as well, wherever an endpoint uses them:

```blood
/// Something to do.
@derive(std.Json)
pub struct Todo {
    pub id: u64,
    /// What to do, in a few words.
    pub title: str,
}
```

A field without a comment shows its `@spatter.validation(message: "..")`, or else the comment on its rule, such as the one above `type Title = ..`. Only `///` comments count, so use `//` for notes to yourself.

To leave an endpoint out, write `@spatter.docs(hidden: true)`. It still answers requests, so this is no protection.

Outside development both addresses answer `404`. `docs.enabled = true` turns them on there too, and then **anyone who can reach the app can read them**. `docs.enabled = false` turns them off everywhere.

Limits:

- Pages are left out, because the docs are for programs.
- Only services that derive `spatter.Api` are described in full. One that derives `http.Api` is missing, or shows up without its types when another service mounts it.
- Comments on the variants of an enum aren't shown, only the one on the enum itself.
- A rule that isn't a range or a length shows as "Has a rule of its own". Enums whose variants hold something, and fields with a hand-written JSON name (`rename:`), aren't described.
- The page loads nothing from other sites, and keeps a token you enter only until you close it. "Try it" can't set cookies, but sends those the browser already has.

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
| `server.max_body` | `1048576` | Largest request body, in bytes. More is refused with `413`. A form with [files](../docs/forms.md#files) may be larger |
| `server.max_head` | `8192` | Bytes for the address and all headers of a request, cookies included. More is refused with `431`, or `414` when the address alone is too long |
| `server.max_headers` | `32` | Headers in one request. More is refused with `431` |
| `server.workers` | 4 for each processor, at least 8 | How many requests are handled at a time |
| `server.shutdown_ms` | `5000` | How long open requests, and then background jobs, may take to finish |
| `jobs.workers` | `2` | How many background jobs run at a time. `0` leaves them to other copies of the app |
| `app.secret` | | Signs cookies and tokens. Needed for sign-in and for `csrf.tokens` |
| `auth.cookie_days` | `14` | How long a sign-in with a cookie lasts |
| `auth.token_minutes` | `60` | How long a token is accepted |
| `auth.sign_in_page` | | Where strangers go from a page they have to sign in for |
| `csrf.tokens` | `false` | Whether forms need a token as well |
| `session.idle_minutes` | `120` | How long a session lasts without being used |
| `limit.per_minute` | `0` | Requests per caller to the whole app. `0` is no limit |
| `limit.address_header` | | Header your proxy puts the caller's address in |
| `cors.origins` | | Sites whose pages may call the app |
| `cors.credentials` | `false` | Whether those pages may use the sign-in cookie |
| `docs.enabled` | in development | Whether `/docs` and `/openapi.json` answer |
| `docs.title` | `API` | Name of the API in its docs |
| `docs.version` | `1.0.0` | Version of the API in its docs |
| `public.folder` | `public` | Folder that `spatter.PublicFiles` serves |
| `uploads.max_mb` | `10` | Largest file in a form, in MB, unless its field has a limit of its own |
| `uploads.temp` | the system's | Folder in which files are kept while their request is handled |
| `cache.max_mb` | `100` | Memory for [kept answers](../docs/caching.md), in MB. `0` keeps none |
| `cache.max_answer_mb` | `10` | Largest answer that is kept, in MB. One over `cache.max_mb` never is |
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

`spatter.load` explains every problem with the settings on stderr before it fails.

## The `spatter` command

| Command | What it does |
|---|---|
| `spatter new my-shop` | Creates a todo API with SQLite, tests and a `Dockerfile` in the folder `my-shop` |
| `spatter new my-shop --auth` | The same, with accounts |
| `spatter new my-site --site` | Creates a website with accounts: pages and forms instead of an API. See [Build a site](../docs/site.md) |
| `spatter new my-shop --rev dev` | Any of these, with another version of spatter than the release: a commit, a tag or a branch |
| `spatter templates` | Turns the files in `templates` into `views.blood`. `spatter dev` does this by itself. With `--check` it only says whether that is up to date. See [Pages](../docs/pages.md#keep-the-html-in-files) |
| `spatter dev` | Runs the app in this folder in development mode. Builds and restarts it when you save a `.blood` file, a template or `package.lock`. For a `.toml` file or `.env` it only restarts, which is quicker. Pages in the browser refresh themselves |

`spatter dev` watches the folder it runs in, except tests and folders whose name starts with a dot. It doesn't notice changes in packages elsewhere on your machine.

## Running in production

See the [guide](../docs/production.md). In short: put a proxy in front for HTTPS, run the app under something that restarts it, and set `server.workers` if the default number of requests at a time doesn't suit it.

### Pages

`@derive(spatter.Pages)` turns the functions of a service into HTML pages, `spatter.PublicFiles` serves images, styles and scripts, and `spatter.asset(..)` gives their addresses. The HTML can be in template files. See the [guide](../docs/pages.md).

`spatter.Form<..>` takes forms and shows them again with their errors, `spatter.Session` remembers things about a visitor, and `spatter.Message` leaves a message for the next page. Other sites can't send forms to your pages. See the [guide](../docs/forms.md).

### Live updates and caching

`spatter.Live` tells browsers that something changed, and a small script refreshes that part of the page. See the [guide](../docs/live.md).

`@spatter.cache(seconds: 60)` keeps an answer for everyone who asks for the same, and `spatter.Cache.clear(..)` forgets it. See the [guide](../docs/caching.md).

### Background jobs

`@derive(spatter.Jobs)` turns the functions of a service into jobs that run after the response, again when they fail, or on a schedule. See the [guide](../docs/jobs.md).

### Several requests at a time

Each request is handled by a task of its own, and two of them can run the same layer at once.

- **Values that change** go in a `std.sync.Shared`, as in the todo example. Blood refuses to build an app with a layer that isn't safe to share.
- **Two queries that belong together** go in a transaction, because another request can change things in between.
- **`spatter.User` belongs to the request.** A task that a handler starts with `fork` has no caller, and what it logs has no request ID. Ask for the name first, and give it to the task.
- **Routes made with `http.Api` or by hand** run on the thread that looks after connections. Give them `body_plan: .Worker`, or a slow one holds up everyone.
