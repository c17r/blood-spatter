# Coming from ASP.NET

Most ideas carry over. This guide says what they are called here and where spatter differs.

| ASP.NET | Spatter |
|---|---|
| `dotnet new webapi` | `spatter new my-shop` |
| `dotnet new webapp --auth Individual` | `spatter new my-site --site`: see [Build a site](site.md) |
| `dotnet watch` | `spatter dev` |
| Controller or Minimal API | a `service` with `@derive(spatter.Api)` |
| `[HttpGet("todos/{id}")]` | `@http.get(path: "/todos/{id}")` |
| `[FromBody]` | `@http.body(todo)` |
| `return NotFound()` | `fail std.NotFound {}` |
| Dependency injection | `needs { .. }` and `provide { .. }` |
| Middleware | a layer that wraps `http.App` |
| `[Authorize]` | `@spatter.auth` |
| `[Authorize(Roles = "admin")]` | `@spatter.auth(role: "admin")` |
| `[Authorize(Policy = "CanEdit")]` | `@spatter.auth(policy: can_edit)` |
| `[AllowAnonymous]` | `public: true` in the route |
| `HttpContext.User` | `spatter.User` |
| Data annotations | types with a rule |
| `ProblemDetails` | the same JSON, for every error |
| `appsettings.json` | `app.toml` |
| `appsettings.Development.json` | `app.development.toml` |
| `ASPNETCORE_ENVIRONMENT` | `SPATTER_ENV` |
| Options pattern | a struct with `@derive(config.Config)` and `spatter.load` |
| User secrets | `.env` |
| Razor Pages, `_Layout.cshtml` | a service with `@derive(spatter.Pages)`, and a function: see [Pages](pages.md) |
| `[BindProperty]`, `ModelState`, tag helpers | `spatter.Form<..>` and `form.field(..)`: see [Forms and sessions](forms.md) |
| `IFormFile`, `PhysicalFile(..)` | `spatter.File` and `spatter.send_file(..)`: see [Files](forms.md#files) |
| Antiforgery | built in. Tokens are optional: `csrf.tokens` |
| `HttpContext.Session` | `spatter.Session` |
| `TempData` | `spatter.Message` |
| `LoginPath` | `auth.sign_in_page` |
| `wwwroot`, `asp-append-version` | `public`, `spatter.asset(..)` |
| `UseExceptionHandler("/Error")` | a layer for `spatter.ErrorPage` |
| `BackgroundService`, Hangfire | a service with `@derive(spatter.Jobs)`: see [Background jobs](jobs.md) |
| SignalR, `TypedResults.ServerSentEvents` | `spatter.Live`: see [Live updates](live.md) |
| Output caching, `[OutputCache]` | `@spatter.cache(seconds: 60)`: see [Response caching](caching.md) |
| `ILogger` | `std.Log` |
| Swagger or OpenAPI | `/docs` and `/openapi.json` |
| Entity Framework migrations | `sql.Migration` |
| `WebApplicationFactory` | `http.call(..)` in a test |

## An endpoint

```csharp
app.MapGet("/todos/{id}", async (long id, TodoDb db) =>
    await db.Todos.FindAsync(id) is Todo todo ? Results.Ok(todo) : Results.NotFound());
```

Here the API and the code behind it are two things:

```blood
@derive(spatter.Api)
pub service Todos {
    /// One todo.
    @http.get(path: "/todos/{id}")
    fn get(id: u64) -> Todo fails { std.NotFound }
}

pub layer Todos.Memory: Todos {
    fn get(id: u64) -> Todo fails { std.NotFound } { .. }
}
```

The service is like an interface, and the layer like a class that implements it. From the service, spatter makes `Todos.Http.App`, which answers requests, and `Todos.Http.Client`, a typed client for tests and other programs.

An endpoint can only answer with what it declares. `fails { std.NotFound }` is why it can be a `404`, and why the API docs say so.

## Things that work differently

### Middleware runs in the opposite order

In ASP.NET, the first `app.Use..` sees the request first. Here **the last layer does**, because each layer wraps the ones before it. That is why `spatter.Defaults` goes last:

```blood
provide {
    spatter.Host, Todos.Memory, Todos.Http.App,     // the app
    spatter.RateLimit, spatter.Auth.Cookie,         // seen third, second
    spatter.Defaults                                // seen first
} { .. }
```

### Dependencies are checked when you build

There is no container and no `IServiceCollection`. If a layer says `needs { sql.Db }` and nothing before it in `provide` offers one, the app doesn't compile. The same goes for an endpoint with `@spatter.auth` in an app without a sign-in layer.

There are no scoped or transient lifetimes either. A layer is created once, when the app starts. What belongs to one request, such as `spatter.User`, is a service you ask for.

### Validation is in the type

Instead of `[StringLength(80)]` on a property, the rule belongs to the type:

```blood
pub type Title = str where self.len() > 0 && self.len() <= 80
```

Every value of type `Title` follows the rule, wherever it goes. There is no `ModelState` to check: an invalid request gets a `422` (ASP.NET uses `400`) before your code runs.

### Errors are values

Blood has no exceptions. A function lists its errors in `fails`, and callers handle them with `catch` or pass them on with `?`. To choose the status of your own error, implement `http.Status` for it:

```blood
pub struct NameTaken {}
impl http.Status for NameTaken { fn status(e: Self) -> u16 { 409 } }
```

A bug, such as an index out of range, is not an error you can catch. It **ends the whole app**, where ASP.NET would answer `500` and go on. Run your app under something that restarts it, as [Running in production](production.md) explains.

### There is no async

Handlers are ordinary functions, without `async`, `await` or `CancellationToken`. A handler that waits, for the database say, holds up its own caller only. Several requests are handled at a time, each by a thread of its own, up to a [number you can set](production.md#how-much-it-can-take).

Two requests can therefore run the same layer at once, as with a singleton in ASP.NET. Keep values that change in a `std.sync.Shared`. A layer that doesn't is refused when you build.

### There is no Entity Framework

You write SQL, and values in it are sent as parameters. See [Database](database.md). Something in the spirit of Entity Framework is an idea for a later version.

### Accounts are code in your app

There is no ASP.NET Identity. `spatter new my-shop --auth` puts simple code for registering and signing in into your app, and `spatter new my-site --site` adds pages for it, and for changing a password. There is no way to reset a forgotten password, no e-mail confirmation and no lockout.

### Pages are functions

[Pages](pages.md) and layouts are functions that return HTML. The HTML can be in [files of its own](pages.md#keep-the-html-in-files), which become functions too. [Forms](forms.md) have the same rules as JSON bodies. [Live updates](live.md) go from server to browser only. There is nothing like SignalR's calls in both directions yet.
