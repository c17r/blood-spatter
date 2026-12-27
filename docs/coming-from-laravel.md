# Coming from Laravel (PHP)

This guide says what you know from Laravel is called here, and where spatter differs. Coming from Laravel Rust? There is [a guide for that](coming-from-laravel-rust.md) too.

Spatter is much smaller than Laravel. It does JSON APIs and [pages](pages.md), with nothing like mail or a cache for your own data.

| Laravel | Spatter |
|---|---|
| `laravel new my-shop` | `spatter new my-shop` |
| A starter kit with Blade | `spatter new my-site --site`: see [Build a site](site.md) |
| `composer run dev` | `spatter dev` |
| `php artisan test` | `blood test` |
| `php artisan route:list` | `/docs` in the browser |
| `routes/api.php` and controllers | a `service` with `@derive(spatter.Api)` |
| `Route::get('/todos/{id}', ..)` | `@http.get(path: "/todos/{id}")` |
| Form request with `rules()` | a struct whose types carry the rules |
| `messages()` | `@spatter.validation(message: "..")` |
| `abort(404)` | `fail std.NotFound {}` |
| Service container | `needs { .. }` and `provide { .. }` |
| Middleware | a layer that wraps `http.App` |
| `auth` middleware | `@spatter.auth` |
| `auth()->user()` | `spatter.User` |
| Gates and policies | `@spatter.auth(policy: can_edit)` |
| Sanctum tokens | `spatter.Auth.token(..)` |
| `throttle:60,1` | `@spatter.limit(per_minute: 60)` |
| `config/cors.php` | `cors.origins` in the settings |
| `config/*.php` and `.env` | `app.toml` and `.env` |
| `APP_ENV` | `SPATTER_ENV` |
| `APP_KEY` | `APP__SECRET` |
| Migrations | `sql.Migration`, run when the app starts |
| Eloquent | SQL, with rows as structs |
| Blade views and layouts | functions that return HTML, or files in `templates/`: see [Pages](pages.md) |
| `$errors`, `old('title')`, `@error` | `form.field("title")`, or `form.error(..)` and `form.text(..)`: see [Forms and sessions](forms.md) |
| `$request->file('photo')->store(..)` | `photo.save(..)`, in a folder you choose: see [Files](forms.md#files) |
| `@csrf` | built in. Tokens are optional: `csrf.tokens` |
| `session(['cart' => $cart])` | `spatter.Session.set("cart", cart)` |
| `->with('status', 'Saved!')` | `spatter.Message.set("Saved!")` |
| `redirect()->intended('/')` | `spatter.redirect_back("/")` |
| `public/`, `Vite::asset(..)` | `public/`, `spatter.asset(..)`, without bundling |
| Broadcasting, Echo, `wire:poll` | `spatter.Live` and `data-live`: see [Live updates](live.md) |
| Caching a whole response | `@spatter.cache(seconds: 60)`: see [Response caching](caching.md) |
| `errors/404.blade.php` | a layer for `spatter.ErrorPage` |
| A job class and `SendWelcome::dispatch($name)` | a function of a service with `@derive(spatter.Jobs)`, and `Emails.Queue.welcome(name)` |
| `->delay(now()->addMinutes(10))` | `Emails.Queue.after(minutes: 10)` |
| `$tries` | `@spatter.retry(times: 3)` |
| `Schedule::job(..)->cron(..)` | `@spatter.scheduled(cron: "..")` |
| `queue:work` and `schedule:run` | nothing to run, because jobs run inside the app |
| `queue:failed` and `queue:retry` | `spatter.Jobs.failed()` and `spatter.Jobs.retry(id)` |
| `Log::info(..)` | `std.Log.log(.Info, ..)` |
| `$this->getJson('/todos')` | `http.call(.Get, "/todos")` |
| `$this->actingAs($user)` | `spatter.Auth.sign_in("ada", [])` in a test |
| `/up` | `/health` |

## An endpoint

```php
class StoreTodoRequest extends FormRequest
{
    public function rules(): array
    {
        return ['title' => ['required', 'string', 'max:80']];
    }
}

class TodoController extends Controller
{
    public function store(StoreTodoRequest $request)
    {
        return Todo::create($request->validated());
    }
}

Route::post('/todos', [TodoController::class, 'store']);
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

The service is what callers see, and the layer is the code behind it. An endpoint can only answer with what it declares, which is also what `/docs` shows.

## Things that work differently

### The app is one program that keeps running

PHP starts afresh for every request. Here the app starts once and stays, as with Laravel Octane. A layer's own values live as long as the app, so don't keep anything about one caller in them.

That has two consequences:

- Several requests are handled at a time, as with the workers of PHP-FPM, but they **share the same layers**. Keep values that change in a `std.sync.Shared`. A layer that doesn't is refused when you build. How many requests at a time is [a setting](production.md#how-much-it-can-take).
- A bug, such as an index out of range, **ends the whole app** instead of one request. Run it under something that restarts it, as [Running in production](production.md) explains.

You deploy one compiled file, `app.toml` and `public`, if you have it. There is no PHP, Composer or `vendor` folder on the server.

### Mistakes show up when you build

Blood is compiled and typed. A layer that needs a database in an app without one, or `@spatter.auth` in an app without sign-in, doesn't compile. There are no facades and nothing is looked up by name while the app runs.

### Middleware runs in the opposite order

In Laravel, the first middleware you list sees the request first. Here **the last layer does**, because each layer wraps the ones before it. That is why `spatter.Defaults` goes last:

```blood
provide {
    spatter.Host, sql.sqlite.Open(settings.database, readers: 4),
    Todos.Database, Todos.Http.App,
    spatter.RateLimit, spatter.Auth.Cookie, spatter.Defaults
} { .. }
```

### Validation

Invalid JSON requests get a `422` with every invalid field, as you are used to. The body is slightly different: `title` and `status` instead of `message`. `errors` has the same shape.

A field is required unless it is an `Option` or has a default. Rules only look at the value itself. There is no `unique:users`: let the database refuse it, and turn that into an answer, as [Database](database.md#errors) shows.

### There is no Eloquent

You write SQL, and the values in it are sent as parameters:

```blood
let open = sql"SELECT id, title, done FROM todos WHERE done = $done".query_as<Todo>()?
```

There are no relationships, scopes, factories or model events, and no `php artisan migrate`: new migrations run when the app starts. They have no `down`. See [Database](database.md). An ORM is an idea for a later version.

### Errors are values

Blood has no exceptions. A function lists what can go wrong in `fails`, and callers handle it with `catch` or pass it on with `?`. To choose the status of your own error:

```blood
pub struct NameTaken {}
impl http.Status for NameTaken { fn status(e: Self) -> u16 { 409 } }
```

### Accounts are code in your app

`spatter new my-shop --auth` puts code for registering and signing in into your app. `spatter new my-site --site` adds pages for it, like a very small starter kit. There is no way to reset a forgotten password, and no e-mail verification.

Without `--site`, sign-ins aren't stored anywhere, unlike Laravel's sessions and Sanctum tokens. To end someone's sign-ins early, like `logoutOtherDevices`, add [`spatter.sql.SignIns`](forms.md#end-sign-ins-early).
