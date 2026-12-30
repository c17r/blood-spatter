# Database

New apps keep their data in SQLite, a database in a single file that needs no server. Spatter adds nothing of its own here: the app uses Blood's `sql` package directly.

A database is optional. An app without one leaves out `sql` and everything in `database.blood`.

## Tables

Tables are made by migrations, in `database.blood`:

```blood
pub fn migrations() -> Vec<sql.Migration> {
    [
        sql.Migration { version: 1, name: "create_todos", up: "CREATE TABLE todos(..)" },
        sql.Migration { version: 2, name: "add_priority", up: "ALTER TABLE todos ADD COLUMN priority INTEGER NOT NULL DEFAULT 3" },
    ]
}
```

The app runs the new ones when it starts, through `sql.migrate(migrations())` in `main`, and remembers which it ran. Add yours at the end with the next number. **Never edit one that already ran** somewhere else than on your own machine.

## Queries

```blood
@derive(sql.Row)
pub struct Todo { pub id: u64, pub title: str, pub done: bool }

let all = sql"SELECT id, title, done FROM todos ORDER BY id".query_as<Todo>()?
let one = sql"SELECT id, title, done FROM todos WHERE id = $id".query_opt<Todo>()?
```

What you put in with `$id` or `${user.name}` is sent apart from the text. Nothing a caller sends can become SQL, as long as you write queries as `sql".."`.

| Method | Gives |
|---|---|
| `query_as<T>()` | a list of rows |
| `query_one<T>()` | one row, or an error |
| `query_opt<T>()` | one row or `None` |
| `scalar<T>()` | one value, such as a `count(*)` |
| `returning_one<T>()`, `returning_opt<T>()` | the row an `INSERT`, `UPDATE` or `DELETE` with `RETURNING` changed |
| `exec()` | how many rows changed |

Columns are matched to fields by name.

## Errors

A failed query is a bug or an outage, and callers should not see details of either. The `database_failed` function in `database.blood` logs the error and turns it into a plain `500`.

Some errors mean something, for example that a name is taken. Catch those by name:

```blood
let _ = sql"INSERT INTO users(name, password) VALUES($name, $hash)".exec() catch {
    sql.Error.UniqueViolation => fail NameTaken {},
    e => fail database_failed(e),
}
```

## Transactions

When several changes belong together, make them in a transaction. If anything in it fails, none of them happen:

```blood
fn finish_all(ids: Vec<u64>) needs { sql.Db } fails { sql.Error } {
    sql.tx_write({ tx =>
        for id in ids {
            let changed = tx.exec(sql"UPDATE todos SET done = 1 WHERE id = $id")?
            if changed == 0 { fail sql.Error.NotFound }
        }
    })?
}
```

Inside it, use the methods of `tx`. A plain `sql"..".exec()` is not part of the transaction, and with SQLite it waits for it and then fails.

## Tests

`sql.sqlite.MemoryWith(migrations: migrations())` gives a test an empty database in memory, so tests don't affect each other or your data.

## Where the file is

`database.path` in `app.toml` says where. `DATABASE__PATH=/data/shop.db` in the environment wins over it. SQLite keeps two more files next to it while the app runs, ending in `-wal` and `-shm`. Leave them there.

To start over in development, stop the app and delete all three.

## PostgreSQL

SQLite is enough for one server. If you run several, or other programs use the data too, use PostgreSQL. To move a new app over:

1. In `package.blood`, replace the `sql.sqlite` dependency and the `bsqlite` grant:

   ```blood
   Dep { name: "sql.pg", source: .Blood, caps: [.Clock, .Fs, .Net, .Random] }
   Dep { name: "crypto", source: .Blood }
   Dep { name: "tls", source: .Blood, caps: [.Fs] }
   ```

   ```blood
   Grant { source: .Blood, via: ["sql.pg", "pg"], caps: [.Clock, .Fs, .Net, .Random] }
   ```

   Remove the grant for `via: ["http", "tls"]`, because `tls` is now a dependency of your own. Then run `blood pkg lock`.

2. In `main.blood`, replace the setting and open a pool of connections:

   ```blood
   @derive(config.Config)
   pub struct Settings {
       /// Such as `postgres://user:password@host:5432/name`.
       @config.Config(key: "database.url")
       pub database: std.Redacted<str>,
   }
   ```

   ```blood
   provide { std.sys.Host, crypto.Unaudited, tls.Unaudited } {
       let settings = spatter.load<Settings>()?
       let pool = sql.pg.Pool.open_url(settings.database.expose())?
       defer pool.close()
       provide {
           spatter.Host, sql.pg.Pooled(pool),
           Todos.Database, Todos.Http.App, spatter.Defaults
       } { .. }
   }
   ```

   The layers `crypto.Unaudited` and `tls.Unaudited` do the signing in to PostgreSQL and the encryption of the connection.

   Remove `path` from `app.toml`. The address contains a password, so put it in `.env` as `DATABASE__URL=..`.

3. In `database.blood`, write the tables for PostgreSQL. The queries can stay as they are, except for the one about names below.

   | SQLite | PostgreSQL |
   |---|---|
   | `id INTEGER PRIMARY KEY` | `id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY` |
   | `done INTEGER NOT NULL DEFAULT 0` | `done BOOLEAN NOT NULL DEFAULT false` |
   | `name TEXT NOT NULL COLLATE NOCASE UNIQUE` | `name TEXT NOT NULL UNIQUE` |

   Apps with accounts treat `Ada` and `ada` as the same name. In PostgreSQL that takes another migration, `CREATE UNIQUE INDEX users_by_lower_name ON users(lower(name))`, and `WHERE lower(name) = lower(..)` in the query that looks for an account: in `login` in `users.blood`, or in `check` in `accounts.blood` for a site.

4. Tests need a PostgreSQL database too, which must not be the one with your data. Empty the tables at the start of each test. Tests that share a database can get in each other's way, so give each file of tests its own:

   ```blood
   test "a todo can be added" {
       provide { std.sys.Host, crypto.Unaudited, tls.Unaudited } {
           let pool = sql.pg.Pool.open_url("postgres://postgres:pw@127.0.0.1:5432/shop_test")?
           defer pool.close()
           provide { sql.pg.Pooled(pool), Todos.Database, Todos.Http.App, spatter.Defaults, http.Call.Loopback } {
               sql.migrate(migrations())?
               let _ = sql"TRUNCATE todos RESTART IDENTITY".exec()?
               ..
           }
       }
   }
   ```

> [!WARNING]
> Signing in to PostgreSQL, and encrypting the connection, use Blood's own cryptography, which is unaudited. Keep the database on the same machine or a private network.
