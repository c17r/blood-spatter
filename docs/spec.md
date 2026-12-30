# Spatter product spec

Status: **approved**. All of version 1 is built, and version 2 is under way.

Spatter is a web framework for Blood. It takes its ideas from ASP.NET and its style from Blood. It is for anyone building web apps in Blood, and carries the same pre-alpha label as the language. It ends up equally good at JSON APIs and server-rendered sites, and gets there one version at a time.

## Principles

1. **It should feel like Blood.** Apps are services and layers. Spatter adds no container, reflection or hidden startup code.
2. **Build on Blood's own packages.** Spatter adds only what `http`, `html`, `sql`, `config`, `jwt`, `ratelimit` and `otel` don't have.
3. **Batteries included, each one removable.** `spatter.Defaults` is a plain list of layers. To drop one, list the others yourself.
4. **Mistakes fail early and closed.** A bad route, or a permission with no sign-in behind it, should stop the build.
5. **Users are optional.** Endpoints are open unless they say otherwise, as in ASP.NET. An app without sign-in contains no trace of it.
6. **Every app can be tested without a network.**

## What an app looks like

### Without users

This is a whole app. It has no concept of users, and nothing asks it to.

```blood
namespace todo

pub type Title = str where self.len() > 0 && self.len() <= 80
pub type Priority = u8 where 1 <= self && self <= 5

@derive(std.Json, Eq, Show)
pub struct Todo { pub id: u64, pub title: str, pub priority: u8 }

@derive(std.Json)
pub struct NewTodo { pub title: Title, pub priority: Priority }

@derive(spatter.Api)
pub service Todos {
    /// One todo.
    @http.get(path: "/todos/{id}")
    fn get(id: u64) -> Todo fails { std.NotFound }

    /// Add a todo.
    @http.post(path: "/todos", status: 201)
    @http.body(todo)
    fn add(todo: NewTodo) -> Todo

    /// Remove a todo.
    @http.delete(path: "/todos/{id}")
    fn remove(id: u64) -> () fails { std.NotFound }
}

pub layer Todos.Memory: Todos {
    let rows: std.sync.Shared<std.sync.Mutex<Vec<Todo>>> = std.sync.Shared.new_mutex<Vec<Todo>>([])

    fn get(id: u64) -> Todo fails { std.NotFound } {
        let found = std.sync.Shared.with_mutex(rows, { rs => rs.find({ r => r.id == id }) })
        found ?? fail std.NotFound {}
    }

    fn add(todo: NewTodo) -> Todo {
        std.sync.Shared.with_mutex(rows, { mut rs =>
            let made = Todo { id: rs.len() + 1, title: todo.title.clone(), priority: todo.priority }
            rs.push(made.clone())
            made
        })
    }

    fn remove(id: u64) -> () fails { std.NotFound } {
        let gone = std.sync.Shared.with_mutex(rows, { mut rs =>
            let before = rs.len()
            rs.retain({ r => r.id != id })
            rs.len() < before
        })
        if !gone { fail std.NotFound {} }
    }
}

pub fn main() fails { std.sys.IoError, http.RouteConflict } {
    provide { spatter.Host, Todos.Memory, Todos.Http.App, spatter.Defaults } {
        spatter.run()?
    }
}

test "a new todo can be read back" {
    provide { Todos.Memory, Todos.Http.App, spatter.Defaults, http.Call.Loopback } {
        let api = Todos.Http.Client { base: "http://local" }
        let made = api.add(NewTodo { title: Title("milk"), priority: 2 })?
        assert api.get(made.id)? == made
    }
}

test "an invalid todo is refused" {
    provide { Todos.Memory, Todos.Http.App, spatter.Defaults } {
        let bad = http.call(.Post, "/todos", "Content-Type: application/json\r\n", r#"{"title": "", "priority": 9}"#)
        assert bad.status == 422
        let body = std.bytes.to_str(bad.body.as_bytes()) ?? ""
        assert body.contains(r#""errors":{"title":["must be 1 to 80 characters"],"priority":["must be between 1 and 5"]}"#)
    }
}
```

- **`Title` and `Priority`** are the validation. Blood checks the rules when it decodes the request, so a handler never sees a bad value.
- **`service Todos`** is the API. `@derive(spatter.Api)` generates the router and a typed client, using Blood's own `http.Api` underneath.
- **`layer Todos.Memory`** is the implementation. Swap it for one that uses `sql` without touching the API.
- **`provide { .. }`** in `main` is the app setup. It replaces ASP.NET's `builder.Services` and `app.Use...`. The last layer listed sees the request first, so `spatter.Defaults` goes last.

Sending `{"title": "", "priority": 9}` answers `422` and names every invalid field:

```json
{
  "title": "Unprocessable Content",
  "status": 422,
  "errors": {
    "title": ["must be 1 to 80 characters"],
    "priority": ["must be between 1 and 5"]
  }
}
```

The messages come from the rules. To word one yourself, put it on the field:

```blood
@derive(std.Json)
pub struct NewTodo {
    @spatter.validation(message: "Give the todo a title of up to 80 characters") pub title: Title,
    pub priority: Priority,
}
```

### Adding sign-in

Mark the endpoints that need it, and say how people sign in. Everything else stays open.

```blood
@derive(spatter.Api)
pub service Todos {
    /// One todo. Open to everyone.
    @http.get(path: "/todos/{id}")
    fn get(id: u64) -> Todo fails { std.NotFound }

    /// Add a todo. Any signed-in user.
    @http.post(path: "/todos", status: 201)
    @http.body(todo)
    @spatter.auth
    fn add(todo: NewTodo) -> Todo

    /// Remove a todo. Admins only.
    @http.delete(path: "/todos/{id}")
    @spatter.auth(role: "admin")
    fn remove(id: u64) -> () fails { std.NotFound }
}

pub fn main() fails { std.sys.IoError, http.RouteConflict } {
    provide { spatter.Host, Todos.Memory, Todos.Http.App, spatter.Auth.Jwt, spatter.Defaults } {
        spatter.run()?
    }
}

test "only admins can remove a todo" {
    provide { Todos.Memory, Todos.Http.App, spatter.Auth.Test, spatter.Defaults } {
        assert http.call(.Delete, "/todos/1").status == 401

        spatter.Auth.sign_in("ada", ["member"])
        assert http.call(.Delete, "/todos/1").status == 403

        spatter.Auth.sign_in("grace", ["admin"])
        assert http.call(.Delete, "/todos/1").status == 404 // allowed, but there is no todo 1
    }
}
```

If an endpoint has `@spatter.auth` and `main` provides no sign-in layer, the app **doesn't compile**. Handlers that want to know who is calling ask for `needs { spatter.User }`.

The app checks the password itself. Then `spatter.Auth.sign_in("ada", ["admin"])` sets a cookie, and `spatter.Auth.token("ada", ["admin"])` makes a token. `main` says which of them it accepts: `spatter.Auth.Cookie`, `spatter.Auth.Jwt` or `spatter.Auth.JwtAndCookie`.

A policy is a function: `@spatter.auth(policy: can_edit)`. To limit how often one caller may use an endpoint, write `@spatter.limit(per_minute: 5)` and provide `spatter.RateLimit`.

To protect a whole API, put `@spatter.auth` on the service and `public: true` on the exceptions, like `[Authorize]` and `[AllowAnonymous]`.

### For ASP.NET developers

| ASP.NET | Spatter |
|---|---|
| Controller or Minimal API | a `service` with `@derive(spatter.Api)` |
| Dependency injection | `needs { .. }` and `provide { .. }` |
| Middleware | a layer that wraps `http.App` |
| `[Authorize]` | `@spatter.auth` |
| `[Authorize(Roles = "admin")]` | `@spatter.auth(role: "admin")` |
| `[AllowAnonymous]` | `public: true` |
| Data annotations | refined types |
| `HttpContext.User` | `spatter.User` |
| `appsettings.json` | `app.toml` |
| `WebApplicationFactory` | `http.call(..)` in a test |

## Version 1: APIs

| Feature | What you get |
|---|---|
| Defaults | Request logging, request IDs, error responses, security headers, `/health`, graceful shutdown |
| Validation | Refined types on inputs. One `422` response lists every invalid field |
| Errors | One JSON shape for every error (RFC 9457 problem details). Details stay in the log, not the response |
| Config | `app.toml`, then `app.<env>.toml`, then `.env`, then environment variables. Later ones win. Secrets never print |
| Sign-in | JWT bearer tokens and signed cookies. `spatter.User` says who is calling |
| Permissions | Roles and named policies, per endpoint |
| Protection | Rate limits, per endpoint and for the whole app, and CORS. Off until configured |
| API docs | `/openapi.json` and a docs page, on in development and off in production |
| Database | Optional. The starter app uses `sql` with SQLite and migrations |
| Testing | Sign in as anyone and call the app in memory |
| Tools | `spatter new` creates an app. `spatter dev` rebuilds and restarts on save |

**Order of work**

1. Pipeline, defaults, errors, config (**done**)
2. Validation (**done**)
3. Sign-in, permissions, rate limits, CORS (**done**)
4. API docs (**done**)
5. Starter apps, `spatter new`, `spatter dev`, guides (**done**)

**Version 1 is done when** someone new can go from `spatter new` to a tested API with sign-in and a database using only the docs, on macOS and Linux.

## Version 2: sites

Uses Blood's `html` package, which is new in 0.0.23.

| Feature | What you get |
|---|---|
| Pages | Functions that return HTML, with values escaped automatically. A layout is a function that takes a page |
| Template files | An optional extra: HTML files in `templates/`, written like `html".."` in Blood. `spatter templates` turns them into functions such as `Views.home(..)`, so mistakes stop the build |
| Error pages | People get a page that says what is wrong, which the app can replace. APIs keep answering JSON |
| Static files | From `public/`, of any size, cached by browsers. A page at exactly the same address wins, and one with a parameter doesn't. No bundling of CSS or JavaScript |
| Forms | The same rules as JSON. An invalid form comes back with what was typed, except passwords, and a message beside each field |
| CSRF protection | On by default for pages, without anything to add to a form. Tokens on top are a setting. [Details](#forms-and-sessions) |
| Sessions | For temporary data, in the database or in memory. Sign-in stays separate, in its own cookie |
| Sign-in page | Strangers who open a protected page go to it, and back afterwards |
| One-time messages | "Saved!" after a redirect, in a small signed cookie. They don't need sessions |
| Ending sign-ins | An option: the app keeps a list of sign-ins, so one can be ended early, or all of someone's |
| Uploads | Files are fields of a form, with a size limit and allowed types for each. The app decides where they go. [Details](#uploads) |
| Live updates | From server to browser (server-sent events), with a small optional script that refreshes parts of a page. WebSockets come later. [Details](#live-updates) |
| Background jobs | Stored in the database, retried, and on a schedule. They run inside the app, and can run twice after a crash. [Details](#background-jobs) |
| Response caching | Per endpoint, in memory, never for signed-in callers. [Details](#response-caching) |
| Several requests at a time | One slow handler no longer holds up everyone |
| Site starter | `spatter new my-site --site`: pages, forms and accounts. [Details](#site-starter) |

**Order of work**

6. Several requests at a time (**done**), new Blood release (**done**)
7. Pages as code, layouts, static files, template files (**done**)
8. Forms, CSRF protection, sessions (**done**)
9. Background jobs (**done** early, because they don't need the new release), uploads (**done**)
10. Live updates, response caching (**done**)
11. Site starter and guides (**done**)

### Background jobs

A job is a function of a service that derives `spatter.Jobs`:

```blood
/// E-mails we send.
@derive(spatter.Jobs)
pub service Emails {
    @spatter.keep(days: 7)
    fn welcome(name: str) -> () fails { MailFailed }

    /// Every night at 3:00 UTC.
    @spatter.scheduled(cron: "0 3 * * *", if_missed: .Skip)
    fn cleanup() -> () fails { DatabaseFailed }
}

Emails.Queue.welcome(user.name)?
Emails.Queue.after(minutes: 10).welcome(user.name)?
Emails.Queue.in_tx(tx.id()).welcome(user.name)?
```

| Topic | What happens |
|---|---|
| Calling | `Emails.welcome(..)` runs it now. `Emails.Queue.welcome(..)` queues it. Arguments are checked at build time and stored as JSON |
| Transactions | A job queued with `in_tx(tx.id())` only exists if that transaction succeeds |
| Failures | Five tries in total, with waits that grow from 10 seconds to an hour. `@spatter.retry(times: 3)` changes that for one job |
| Giving up | The job stays, with its error, and the log says so. `spatter.Jobs.failed()` lists these jobs and `spatter.Jobs.retry(id)` tries one again. There is no web page for it |
| Crashes | A job that was interrupted runs again, so **a job can run twice**. A try counts from its start, so a job that crashes the app is also given up |
| Schedules | Cron, in UTC. With several copies of the app, one of them runs it. Runs missed while the app was off are made up for once, or not at all with `if_missed: .Skip` |
| Where they run | Inside the app, on threads of their own. `jobs.workers` says how many, 2 unless set |
| Storage | `spatter.sql.Jobs`, for SQLite and PostgreSQL, which makes its own tables. It is in a package of its own, `spatter.sql`, so that apps without a database don't need one. `spatter.Jobs.Memory` forgets jobs on restart |
| Tests | Jobs wait until the test calls `spatter.Jobs.run_all()` |
| Finished jobs | Deleted at once. `@spatter.keep(days: 7)`, on a job or a whole service, keeps them for `spatter.Jobs.finished()`. Failed ones stay until removed. **Kept jobs include their arguments**, which may be personal data |

An app without jobs gets no table, no threads and no database dependency. No starter has jobs, and a guide covers them.

Not included: priorities, named queues, chains of jobs, a dashboard, and a separate program that runs jobs.

### Forms and sessions

```blood
@http.get(path: "/new")
fn new_todo() -> html.Html

@http.post(path: "/new")
@http.form(form)
fn add(form: spatter.Form<NewTodo>) -> http.Response

fn new_todo() -> html.Html { Views.new_todo(spatter.Form.empty<NewTodo>()) }

fn add(form: spatter.Form<NewTodo>) -> http.Response {
    let .Some(todo) = form.value else { return spatter.page(Views.new_todo(form), status: 422) }
    ..
    spatter.redirect("/")
}
```

| Topic | What happens |
|---|---|
| Rules | The same types as for JSON, with one more derive: `@derive(std.Json, spatter.FormFields)`. Without it, an empty form couldn't know its choices, checkboxes and lengths. An invalid form has no `value`, and an error for every invalid field |
| Own errors | `form.with_error("name", "That name is taken")` |
| Editing | `spatter.Form.of(todo)` starts with the values of `todo` |
| Fields | `form.field("title", label: "Title")` writes a label, the input, what was typed and the error, and lets the browser check what it can. It adds no styling. `form.text("title")` and `form.error("title")` are for HTML of your own. Passwords are never put back |
| CSRF | Browsers say whether a request comes from the site itself. Spatter refuses the others with `403`, for everything in `spatter.Pages` that changes something. A few browsers from before 2020 don't say, and are let through. `@spatter.from_other_sites` exempts a route |
| CSRF tokens | Off unless `csrf.tokens = true`, and then needed as well. `spatter.csrf_token()` puts one in a form, and writes nothing while they are off. Scripts send it as `X-CSRF-Token`. A request without one gets `403`, and the log says which route |
| Sessions | `spatter.Session.set("cart", cart)` and `spatter.Session.get<Cart>("cart")`, kept by `spatter.sql.Sessions` or `spatter.Session.Memory`. There is no cookie until something is stored. A session ends after `session.idle_minutes` without use, 120 unless set |
| One-time messages | `spatter.Message.set("Saved!")` before a redirect, `spatter.Message.take()` on the next page |
| Sign-in page | `auth.sign_in_page = "/sign-in"` sends strangers there from a protected page. `spatter.redirect_back("/")` returns them, only within the site. APIs keep answering `401` |
| Ending sign-ins | With `spatter.sql.SignIns`, `spatter.Auth.sign_ins("ada")` lists the cookie sign-ins of a person, and `spatter.Auth.sign_out_everywhere("ada")` ends them. It costs a query per signed-in request. Tokens aren't covered |
| The secret | `app.secret` signs sign-ins and tokens in forms. It was called `auth.secret`. One-time messages use it too, and otherwise a random key that is new every time the app starts |

Not included: forms with data inside data.

### Uploads

A file is a field of a form, and a plain `<input type="file">` is enough to send it:

```blood
@derive(std.Json, spatter.FormFields)
pub struct NewProfile {
    pub name: Name,
    @spatter.file(max_mb: 5, types: "image/*")
    pub photo: spatter.File,
}
```

| Topic | What happens |
|---|---|
| Fields | `Option<spatter.File>` may stay empty, and `Vec<spatter.File>` holds up to 20. `form.field("photo")` writes the input. After an error, people choose the file again |
| Size | 10 MB for each file, unless `max_mb` or `uploads.max_mb` says otherwise. Files go straight to disk. Routes without files accept as little as before |
| Types | Told from the start of the file, not from its name or what the browser claims. Without `types`, any file is fine |
| Temporary files | In a private folder, in the system's temporary one or in `uploads.temp`. Files nobody saved go when the request ends. Those a crash left go at the next start and every hour |
| Final place | The app decides, as in ASP.NET. `photo.save(path)` never replaces a file, `photo.read()` gives the bytes, and `photo.random_name()` a name nobody can guess |
| Sending them | `spatter.send_file(folder, name)` in a route of the app. It refuses names that lead out of the folder, and has everything downloaded that could run as part of the site |
| APIs | The same, with a JSON `422`. The generated client can't send files |
| Access | Strangers are refused before their files are read |
| Many at once | At most half of the workers take files at a time. Others get `503` |
| Tests | `spatter.Base` keeps files in memory, and `spatter.Host` puts the disk on top |

Not included: resizing images, looking for viruses, storage services such as S3, and sending a file in pieces with JavaScript.

### Live updates

```blood
@http.get(path: "/orders/{id}/live")
@spatter.auth
fn follow(id: u64) -> http.Response

fn follow(id: u64) -> http.Response { spatter.Live.on("order-$id") }

// in a handler or a background job, after the change
spatter.Live.send("order-$id", "shipped")
```

| Topic | What happens |
|---|---|
| Access | A stream is an ordinary route, so `@spatter.auth` and the app's own checks decide who may listen. They run when the browser connects. A stream ends after 30 minutes, and the browser connects again and is checked again |
| In a page | `<div id="status" data-live="/orders/7/live">` is refreshed when a message arrives. The script fetches the page again, as the same visitor, and swaps the element with that `id`. Without JavaScript, the page shows the state from when it was loaded |
| The script | The app puts `${spatter.live_script()}` in its layout. Spatter never adds it by itself. In development, the log warns about a page that has `data-live` and no script |
| Own scripts and programs | The stream itself, with `new EventSource(..)` |
| Missed messages | Aren't kept. The script notices when it may have missed one, and refreshes |
| Hidden tabs | The script disconnects while a tab is hidden. Browsers allow only six connections to a site at a time without HTTP/2 |
| Several copies of the app | A message only reaches browsers connected to the copy that sent it |
| Cost | A connection, but no worker. All connections together are limited to 10,000 |

Not included: WebSockets, and messages between copies of the app.

### Response caching

```blood
@http.get(path: "/products")
@spatter.cache(seconds: 60, tag: "products")
fn products(page: Option<u64>) -> html.Html

// after a change
spatter.Cache.clear("products")
```

| Topic | What happens |
|---|---|
| What is kept | Only answers of functions that ask for it, with `@http.get` and status `200` |
| Never kept | Answers that set a cookie, use the session, show a one-time message or a form token, or say `Cache-Control: private` or `no-store`. Files and live streams aren't either |
| Signed-in callers | Always get a fresh answer. `@spatter.cache` together with `@spatter.auth` doesn't compile |
| The same request | The same host, path, and parameters that the function declares. Others, such as `?utm_source=..`, are ignored. With `@http.query_struct` the whole query counts. `vary: "Accept-Language"` adds a header |
| Many at once | The function runs once, and the others wait for its answer |
| Size | `cache.max_mb`, 100 unless set, for all answers together. Those not used for longest go first. An answer over `cache.max_answer_mb`, 10 unless set, isn't kept, and the log says so in development. `0` turns caching off |
| Browsers | Ask every time, and get a short `304` when nothing changed, so `clear` works at once |
| Several copies of the app | Each has a cache of its own, and `clear` only reaches one. A restart empties it |

### Site starter

`spatter new my-site --site` makes the todo list of `--auth` as a website.

| Topic | What it does |
|---|---|
| Pages | Home, register, sign in, your todos, and your account. Error pages look like the rest |
| Accounts | A name and a password, as with `--auth`. There are no e-mail addresses, so a forgotten password can't be reset, and the README says so |
| Changing a password | Signs out the other devices. This uses `spatter.sql.SignIns`, which costs a query per signed-in request |
| HTML | In `templates/` |
| Styles | One short `public/site.css` without a framework, for light and dark mode and for phones |
| JavaScript | None |
| `--site --auth` | The same as `--site`. There is no site without accounts |

Not included: an API, uploads, jobs, live updates and caching. The README links to their guides.

### Not in version 2

Sign-in with Google, Microsoft and GitHub, sending e-mail, translations and an admin panel.

## Later versions

| Version | Scope |
|---|---|
| 3: stretch | An ORM in the spirit of Entity Framework |
| 4: maybe | Accounts in the spirit of ASP.NET Identity: registration, password reset, user storage. With it, sign-in with Google, Microsoft and GitHub, as a package of its own that also works without accounts |

Not planned: a Blazor-style UI.

## Limits to be honest about

- **Security code is unaudited.** Blood says not to use its crypto and TLS in production. Spatter's sign-in depends on that crypto, even behind a proxy, so its docs must repeat the warning.
- **A crash takes down the server.** A bug such as an out-of-range index exits the whole process instead of returning a `500`. The [production guide](production.md) shows how to run it under something that restarts it.
- **HTTPS** goes through a proxy such as Caddy or nginx in production. Built-in HTTPS is experimental.
- **Upgrades will break things.** Each Spatter release targets one Blood release, now 0.0.28. Blood 0.0.23 renamed `Todos.App` to `Todos.Http.App`, for example, and Blood refuses projects made for an older release.
- **Rules can't be used everywhere yet.** Blood 0.0.28 can't read a type with a rule, such as `Title`, inside `Option<..>` or `Vec<..>` in a JSON body.
- **External sign-in may need work.** Many providers sign tokens with RSA, which Blood's `jwt` doesn't include.
- **Waiting costs a thread.** Several requests are handled at a time, 4 for each processor unless set otherwise. When that many handlers are busy, further requests wait.
- **An upload costs a thread as well**, for as long as it takes to arrive, and its connection closes afterwards. Someone whose file is refused while they still send it may see a connection error in place of the answer.
- **Only `spatter.Api` endpoints and `spatter.Pages` run side by side.** Routes made with `http.Api` or by hand are handled on the thread that looks after connections, so a slow one still holds up everyone.
- **Live messages and kept answers belong to one copy of the app.** With several copies, a message doesn't reach browsers connected to another one, and clearing the cache doesn't either.
- **Background jobs share the app's fate.** A bug in a job ends the whole app, and a job that is interrupted can run twice.
- **Blood doesn't pass on the client's address.** Rate limits get it from a header the proxy sets. Without one, all anonymous callers share a limit.

## Decisions made

1. **Endpoints are open by default**, as in ASP.NET. Sign-in is something an app adds.
2. **Middleware runs in Blood's order.** The last layer listed sees the request first. ASP.NET is the reverse, so the "Coming from ASP.NET" guide covers it.
3. **Validation reports every invalid field at once**, with readable messages generated from the rules. `@spatter.validation(message: "..")` replaces the message of one field. Blood alone stops at the first.
4. **Protection is part of `spatter.Api` and `spatter.Pages`.** An earlier draft had a separate `spatter.Guard`. Forgetting it left a protected endpoint open with no warning, so the checks now live inside `Todos.Http.App`.
5. **`main` provides `spatter.Host` instead of `std.sys.Host`.** It is the same thing plus a log on stderr. Tests don't provide it, so they need no clock or terminal.
6. **Sign-ins are self-contained**, for 14 days in a cookie or 1 hour in a token. Nothing is stored on the server, so one can't be ended early except by changing `app.secret`, or with `spatter.sql.SignIns`.
7. **The docs page is spatter's own**, at `/docs`. It is part of the app and loads nothing from other sites. Swagger UI is more complete, but large.
8. **Docs are on in development only.** `docs.enabled = true` turns them on elsewhere, for anyone. `@spatter.docs(hidden: true)` leaves out an endpoint.
9. **Three starters, no questions.** `spatter new` makes a todo API with SQLite. `--auth` adds accounts, as code that belongs to the app. `--site` makes a website with accounts. PostgreSQL is explained in a guide.
10. **`spatter dev` keeps the last working version running** when a build fails. Changes to settings only restart the app, without a build. Pages in the browser refresh themselves.
11. **New apps get spatter from GitHub by version tag**, and the command is built from the same repository. `spatter new --rev` takes a commit, a tag or a branch instead. Ready-made downloads come later.
12. **Templates are compiled**, not read when the app starts, so that a mistake in one stops the build. They use the syntax Blood has for HTML instead of one of their own. The price is a generated file, `views.blood`, that belongs in git.

## What has been checked

On Blood 0.0.28, on Linux (Ubuntu, x86-64) only: all tests of the framework, the command, the example and the three starters, apps made by `spatter new` with `--auth`, `--site` and neither, `spatter dev` through a change, a mistake, a fix and Ctrl-C, the `Dockerfile` with an API with accounts, a site with public files and response caching on a running server, and the starter API moved to PostgreSQL 18 with the guide to databases.

On Blood 0.0.26, on Linux (Ubuntu, x86-64) only: all tests of the framework, the command, the example and the three starters, apps made by `spatter new` with `--auth` and without, `spatter dev` through a change, a mistake, a fix and Ctrl-C, and on running servers a site with accounts, public files and response caching.

On Blood 0.0.25, on Linux (Ubuntu, x86-64): all tests of the framework, the command, the example and both starters, and the starter with accounts on a running server. Blood's standard library and packages are the same as in 0.0.24. Only the compiler changed.

On Blood 0.0.25, on macOS 15 (Apple silicon) and Linux (Ubuntu, x86-64), at commit `06c804b`:

- installing the command from GitHub, all tests of the framework, the command, the example and the three starters, and `spatter new --rev` with `--site`, `--auth` and neither
- a new site on a running server, with `curl`: accounts on two devices, a form from another site, a live message, caching, and uploads of 50 MB and over the limit
- `spatter dev` through a change, a mistake, a fix and Ctrl-C
- memory with files of 300 MB, also four at once: less than 10 MB for the whole app

On Blood 0.0.25, on Linux (Ubuntu, x86-64) only:

- live updates on a running server, with `curl` and with the script in Chrome 159: messages, 21 at once, a hidden tab, going back, a restart, and a proxy that answers `502` meanwhile. The end after 30 minutes was only tested with the clock moved forward
- memory over 30,000 pages and 4,000 uploads, which stops growing after the first few
- response caching on a running server: six requests at once, `304` and clearing
- the site starter in Chrome 159 with JavaScript turned off: every page and form, two browsers at once, light and dark mode, and the width of a phone
- `spatter new` with `--site`, `--auth` and neither, but with the packages from a local copy, before the first release
- the steps of the guides to getting started, sites, pages, forms, background jobs, live updates and caching. The one to sites with `spatter dev`
- the `Dockerfile` with a new site, with the packages from a local copy: signing in, public files, stopping, and data that outlives the container
- moving a new API and a new site to PostgreSQL 18 with the guide to databases

On Blood 0.0.24, on macOS (Apple silicon) and Linux (Debian 13, arm64):

- all tests of the framework, the command, the example and both starters

On Blood 0.0.24, on macOS only:

- `spatter new`, with and without accounts, and `spatter dev` through a mistake, a fix and Ctrl-C
- forms, sessions and sign-in on a running server, through restarts and with 24 visitors at once

On Blood 0.0.24, on Linux (Ubuntu, x86-64): all tests of the framework, the command, the example and both starters, and uploads on a running server: 300 MB in both directions with less than 5 MB of memory, one that took 73 seconds, a crash and a stop in the middle, and saving to another disk. They were sent with `curl`, not with a browser.

On Blood 0.0.24, on Linux only: background jobs with PostgreSQL 18, through crashes, restarts and with up to six copies of the app.

On Blood 0.0.23 only:

- the `Dockerfile` of a new app, and `spatter new` and `spatter dev` on Linux
- pages, public files, also of 300 MB, and template files on a running server
- on macOS, the steps of the guides to getting started, pages and background jobs
- background jobs with SQLite, through crashes and restarts

On Blood 0.0.22 only: data that outlives a container and, on macOS, the steps of the other guides, a new app moved to PostgreSQL 18 with and without accounts, and a backup of SQLite while the app runs.

**Known gap:** `@spatter.auth` on a service that derives Blood's plain `http.Api` compiles and does nothing. Blood gives spatter no way to notice this, so the README warns about it.

Not yet tried: the systemd, Caddy and nginx examples in the production guide.
