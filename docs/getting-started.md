# Getting started

This guide takes you from nothing to a tested API with a database. To make a website, do the first step here and go on with [Build a site](site.md).

> [!WARNING]
> Spatter and Blood are early pre-alphas. Their security code is unaudited, and Blood says not to use it in production.

## Install

1. Install [Blood](https://github.com/anomalyco/blood#get-started) 0.0.25. On Linux it also needs Clang 16 or newer.
2. Build the `spatter` command:

```sh
git clone --depth 1 --branch v0.1.0 https://github.com/c17r/blood-spatter
cd blood-spatter
blood pkg fetch
blood build spatter_cli.main -o ~/.blood/bin/spatter
```

That puts it next to `blood`, so your shell finds both. `spatter --version` should now say `0.1.0`. You can delete the `blood-spatter` folder.

### Before the first release

> [!NOTE]
> Version 0.1.0 isn't released yet, so the tag `v0.1.0` doesn't exist. Until then, leave out `--branch v0.1.0` above, and add `--rev dev` to every `spatter new` in these guides:

```sh
spatter new my-list --rev dev
```

`--rev` says which version of spatter an app uses: a branch, a tag, or a commit with all of its 40 characters. The app stays at what that was when you created it. `blood pkg update` gets a newer one.

## Create an app

There are three to start from. All of them have a database and tests:

| Command | What you get |
|---|---|
| `spatter new my-list` | An API with a list of things to do |
| `spatter new my-shop --auth` | The same, with accounts |
| `spatter new my-site --site` | A website with accounts: pages and forms instead of an API |

This guide uses the first one:

```sh
spatter new my-list
cd my-list
spatter dev
```

The first build takes a little longer than the ones after it. Then open http://127.0.0.1:8080/docs, which lists what the API can do and lets you try it. Or use the terminal:

```sh
curl -H 'Content-Type: application/json' -d '{"title": "milk"}' http://127.0.0.1:8080/todos
curl http://127.0.0.1:8080/todos
```

Leave `spatter dev` running. When you save a file, it builds the app and restarts it. When there is a mistake in your code, it shows the error and the last version that worked keeps running. Ctrl-C stops it.

## Look around

Open `todos.blood`. It has three parts.

**The types** say what goes in and out. `Title` carries a rule, and spatter refuses requests that break it, with a message for every invalid field:

```blood
pub type Title = str where self.len() > 0 && self.len() <= 80
```

**The service** is the API. Each function is an endpoint, and `fails` lists what can go wrong. `std.NotFound` becomes a `404`:

```blood
@derive(spatter.Api)
pub service Todos {
    /// One todo.
    @http.get(path: "/todos/{id}")
    fn get(id: u64) -> Todo fails { std.NotFound, DatabaseFailed }
    ..
}
```

**The layer** does the work. `needs` says what it uses: here a database and a log.

```blood
pub layer Todos.Database: Todos needs { sql.Db, std.Log } { .. }
```

`main.blood` puts the parts together. What the todos need comes from the layers listed before them, and the last layer sees each request first:

```blood
provide {
    spatter.Host, sql.sqlite.Open(settings.database, readers: 4),
    Todos.Database, Todos.Http.App, spatter.Defaults
} { .. }
```

## Add something

Let's give todos a priority from 1 to 5.

1. In `database.blood`, add a migration at the end of the list. The app runs it at the next start:

   ```blood
   sql.Migration { version: 2, name: "add_priority", up: "ALTER TABLE todos ADD COLUMN priority INTEGER NOT NULL DEFAULT 3" },
   ```

2. In `todos.blood`, add the type, and the field in `Todo` and `NewTodo`. The default makes it optional in a request:

   ```blood
   pub type Priority = u8 where 1 <= self && self <= 5

   pub struct Todo { pub id: u64, pub title: str, pub done: bool, pub priority: u8 }

   pub struct NewTodo { pub title: Title, pub priority: Priority = Priority(3) }
   ```

3. In every query there, change `id, title, done` to `id, title, done, priority`. Then store the value in `add`:

   ```blood
   fn add(todo: NewTodo) -> Todo fails { DatabaseFailed } {
       let title: str = todo.title.clone()
       let priority: u8 = todo.priority
       sql"INSERT INTO todos(title, priority) VALUES($title, $priority) RETURNING id, title, done, priority".returning_one<Todo>() catch { e => fail database_failed(e) }
   }
   ```

Save, and `/docs` shows the new field with its rule.

## Test it

Tests run the whole app in memory, each with an empty database of its own. Add one to `todos_tests.blood`:

```blood
test "a priority is from 1 to 5" {
    provide {
        std.sys.Clock.Live, sql.sqlite.MemoryWith(migrations: migrations()),
        Todos.Database, Todos.Http.App, spatter.Defaults
    } {
        let good = http.call(.Post, "/todos", "Content-Type: application/json\r\n", r#"{"title": "milk", "priority": 1}"#)
        assert good.status == 201
        let bad = http.call(.Post, "/todos", "Content-Type: application/json\r\n", r#"{"title": "milk", "priority": 9}"#)
        assert bad.status == 422
    }
}
```

The first test in that file compares a whole todo, so it needs the new field too: `Todo { id: made.id, title: "milk", done: false, priority: 3 }`. Then run `blood test`.

## Add accounts

`spatter new my-shop --auth` creates the same API with accounts, where everyone has todos of their own. The code for registering, signing in and storing passwords is in your app, for you to change.

`spatter new` also puts a random secret for signing cookies in `.env`. Git ignores that file, so whoever clones your app has to make one. The app's README says how.

Users are optional. An app created without `--auth` knows nothing about them.

## Next

- [Build a site](site.md): start with a website instead of an API
- [Database](database.md): more about queries and migrations, and how to use PostgreSQL
- [Pages](pages.md): HTML for people, with images and styles
- [Forms and sessions](forms.md): forms with errors, messages and sign-in pages
- [Background jobs](jobs.md): work after the response, or on a schedule
- [Live updates](live.md) and [response caching](caching.md)
- [Running in production](production.md)
- [Reference](../spatter/README.md): sign-in, permissions, rate limits, CORS, API docs and every setting
