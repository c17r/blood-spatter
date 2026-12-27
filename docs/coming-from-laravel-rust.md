# Coming from Laravel Rust

This guide says what you know from [Laravel Rust](https://laravel.com/rust/docs/installation) is called here, and where spatter differs. It was written in December 2026, when Laravel Rust was in beta, so details there may have changed. Coming from Laravel in PHP? There is [a guide for that](coming-from-laravel.md) too.

Both are compiled, typed and deployed as one program. Spatter is much smaller. It does JSON APIs and [pages](pages.md), with nothing like Inertia, workflows, mail or a cache for your own data.

| Laravel Rust | Spatter |
|---|---|
| `laravel new my-shop --rust` | `spatter new my-shop`, or `spatter new my-site --site` for [a website](site.md) |
| `laravel dev` | `spatter dev` |
| `cargo test` | `blood test` |
| `laravel route:list` | `/docs` in the browser |
| `src/routes/api.rs` and handlers | a `service` with `@derive(spatter.Api)` |
| `route.get("/todos/{id}", ..)` | `@http.get(path: "/todos/{id}")` |
| `#[laravel::input]` with `#[validate(..)]` | a struct whose types carry the rules |
| `required.message("..")` | `@spatter.validation(message: "..")` |
| `Valid<StoreTodo>` | `@http.body(todo)` |
| `laravel::Result<T>` | `-> T fails { .. }` |
| `laravel::abort!(404)` | `fail std.NotFound {}` |
| `Inject<Stripe>` | `needs { Stripe }` |
| `src/app.rs` | `provide { .. }` in `main.blood` |
| `#[middleware]` | a layer that wraps `http.App` |
| `Authenticate` | `@spatter.auth` |
| `Auth<User>` | `spatter.User` |
| `#[policy]` | `@spatter.auth(policy: can_edit)` |
| `Throttle::per_minute(60)` | `@spatter.limit(per_minute: 60)` |
| `#[derive(Section)]` | a struct with `@derive(config.Config)` and `spatter.load` |
| `APP_ENV` | `SPATTER_ENV` |
| `APP_KEY` | `APP__SECRET` |
| `database/migrations/` | `sql.Migration`, run when the app starts |
| `#[model]` | SQL, with rows as structs |
| `db::query!("..{id}")` | `sql"..$id"` |
| Pages with Inertia | functions that return HTML, or files in `templates/`: see [Pages](pages.md) |
| Forms and CSRF protection | `spatter.Form<..>`, with protection built in: see [Forms and sessions](forms.md) |
| Queued jobs and the scheduler | a service with `@derive(spatter.Jobs)`: see [Background jobs](jobs.md) |
| `app.get("/todos").await` in a test | `http.call(.Get, "/todos")` |
| `/up` | `/health` |

## An endpoint

```rust
#[laravel::input(fills = Todo)]
#[validate(anyone)]
pub struct StoreTodo {
    #[validate(required, max_length = 80)]
    pub title: String,
}

pub async fn store(Valid(input): Valid<StoreTodo>) -> laravel::Result<Json<Todo>> {
    Ok(Json(create!(Todo { ..input }).await?))
}

route.post("/todos", todos::store);
```

The route, the rules and the answer are all in the declaration here:

```blood
pub type Title = str where self.len() > 0 && self.len() <= 80

@derive(std.Json)
pub struct NewTodo { pub title: Title }

@derive(spatter.Api)
pub service Todos {
    /// Add a todo.
    @http.post(path: "/todos", status: 201)
    @http.body(todo)
    fn add(todo: NewTodo) -> Todo fails { DatabaseFailed }
}

pub layer Todos.Database: Todos needs { sql.Db, std.Log } {
    fn add(todo: NewTodo) -> Todo fails { DatabaseFailed } { .. }
}
```

The service is like a trait, and the layer like a type that implements it. From the service, spatter also makes a typed client and the API docs.

## Things that work differently

### Errors have types all the way out

`laravel::Result` can hold any error, and one without a status becomes a `500`. Here `fails` names each error an endpoint can answer with, and the compiler checks that the list is complete. To choose the status of your own error:

```blood
pub struct NameTaken {}
impl http.Status for NameTaken { fn status(e: Self) -> u16 { 409 } }
```

### There is no async

Handlers are ordinary functions, without `async` or `.await`. Several requests are handled at a time, each by a thread of its own, so a handler that waits for the database holds up its own caller only. A waiting handler does keep its thread, so there is a [number you can set](production.md#how-much-it-can-take) instead of thousands of tasks.

As in Rust, what several threads use has to be safe to share. Keep values that change in a `std.sync.Shared`. A layer that doesn't is refused when you build.

### A panic is the end

Laravel Rust catches a panic, answers `500` and goes on. Here a bug, such as an index out of range, **ends the whole app**. Run it under something that restarts it, as [Running in production](production.md) explains.

### Services are checked when you build

In Laravel Rust, a handler asks the container for a service with `Inject`. Here a layer says `needs { Stripe }`, and if nothing before it in `provide` offers one, the app doesn't compile. In a test, provide a different layer instead of swapping a service.

### Rules belong to the type

`#[validate(max_length = 80)]` is on a field and is checked when a request comes in. `Title` above is a type, and every value of it follows the rule, wherever it goes.

Rules only look at the value itself. There is no `unique(..)`: let the database refuse it, and turn that into an answer, as [Database](database.md#errors) shows.

Invalid requests get a `422` with every invalid field, as you are used to. The body has `title` and `status` instead of `message`. `errors` has the same shape.

### Endpoints are open unless you close them

Every input struct in Laravel Rust has to say who may send it. Here an endpoint without `@spatter.auth` is open to everyone, and nothing reminds you. To protect a whole API, put `@spatter.auth` on the service and `public: true` in the routes that should stay open.

### Middleware runs in the opposite order

In Laravel Rust, middleware runs in the order you add it. Here **the last layer sees the request first**, because each layer wraps the ones before it. That is why `spatter.Defaults` goes last:

```blood
provide {
    spatter.Host, sql.sqlite.Open(settings.database, readers: 4),
    Todos.Database, Todos.Http.App,
    spatter.RateLimit, spatter.Auth.Cookie, spatter.Defaults
} { .. }
```

### There are no models

You write SQL. The values in it are sent as parameters, as with `db::query!`, but column names and types are checked when the query runs, not when you build. Your tests catch those mistakes if they run the query.

There are no relationships, factories or schema builder. New migrations run when the app starts. See [Database](database.md). An ORM is an idea for a later version.

### Memory

Blood has no garbage collector either, and also checks who owns a value. You will recognize moves and borrows, but there are no lifetimes to write, because the compiler works out where a borrowed value came from. `blood guide ownership` explains it.
