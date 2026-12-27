# Background jobs

A background job is work that the caller doesn't wait for: sending an e-mail, making a report, cleaning up at night. Jobs run inside your app, next to the requests. There is nothing else to install or start.

This guide adds jobs to an app made with `spatter new`.

## Add the storage

Waiting jobs are kept in your database, so a restart doesn't lose them. In `package.blood`, add this under `deps`:

```blood
Dep { name: "spatter.sql", source: .Git { url: "https://github.com/c17r/blood-spatter", tag: "v0.1.0", path: "spatter-sql" }, caps: [.Clock, .Env, .Fs, .Net, .Process, .Random, .Scheduler, .Stdio] }
```

Use the same `tag` or `rev` as for `spatter`, and run `blood pkg lock`.

## Write a job

Jobs are the functions of a service that derives `spatter.Jobs`. Put this in a new file, `emails.blood`, and use your app's name in the first line:

```blood
/// E-mails we send.
namespace my_list

pub struct MailFailed { pub reason: str }

@derive(spatter.Jobs)
pub service Emails {
    /// Says that a todo was added.
    fn added(title: str) -> () fails { MailFailed }

    /// Every night at 3:00 UTC.
    @spatter.scheduled(cron: "0 3 * * *")
    fn summary() -> () fails { MailFailed }
}

pub layer Emails.Log: Emails needs { std.Log } {
    fn added(title: str) -> () fails { MailFailed } {
        std.Log.log(.Info, "my_list", "would send: '$title' was added", [])
    }

    fn summary() -> () fails { MailFailed } {
        std.Log.log(.Info, "my_list", "would send the summary", [])
    }
}
```

The derive makes two more things: `Emails.Queue`, which queues a job, and `Emails.Jobs`, the layer that lets your app run them. List them in `main.blood`, after the database:

```blood
provide {
    spatter.Host, sql.sqlite.Open(settings.database, readers: 4),
    spatter.sql.Jobs, Emails.Log, Emails.Jobs,
    Todos.Database, Todos.Http.App, spatter.Defaults
} { .. }
```

`spatter.sql.Jobs` works with SQLite and PostgreSQL. It makes its own tables, `spatter_jobs` and `spatter_schedules`, so you don't need a migration.

## Queue it

```blood
Emails.added("milk")?                               // runs now, and the caller waits
Emails.Queue.added("milk")?                         // runs as soon as a worker is free
Emails.Queue.after(minutes: 10).added("milk")?      // also seconds, hours and days
```

A layer that queues jobs says so with `needs { spatter.Jobs.Store }`. Queueing fails with `spatter.Jobs.Error` when the database doesn't work.

A job's arguments can be anything that goes in a JSON body, and Blood checks them when you build. Give a job an ID rather than a whole record, so that it sees the record as it is when the job runs.

### In a transaction

When a job belongs to a change in the database, queue it in the same transaction. If the transaction fails, there is no job either:

```blood
sql.tx_write({ tx =>
    let _ = tx.exec(sql"INSERT INTO todos(title) VALUES($title)")?
    Emails.Queue.in_tx(tx.id()).added(title)?
})?
```

`in_tx` is what makes it part of the transaction, just as `tx.exec` does for a query. Without it:

- on PostgreSQL, the job is queued on its own, so it runs even if the transaction fails
- on SQLite, queueing waits for the transaction to end, and fails after 5 seconds

## When a job fails

It is tried again after 10 seconds, a minute, 10 minutes and an hour. After five tries in total it is given up, and the log has an error. For another number of tries:

```blood
@spatter.retry(times: 3)
fn added(title: str) -> () fails { MailFailed }
```

`times: 1` never tries again. Jobs that were given up stay in the database with their error:

```blood
for job in spatter.Jobs.failed()? { .. }    // job.id, .name, .args, .tries, .error, .queued_at, .ended_at
spatter.Jobs.retry(id)?                     // try again, from the start
spatter.Jobs.remove(id)?                    // forget it
```

There is no page for this. `spatter.Job` can be returned from an endpoint, so you can make one, for administrators only.

> [!IMPORTANT]
> **A job can run twice.** When the app stops in the middle of a job, nobody knows how far it got, so it starts again, about a minute later. Write jobs so that this does no harm: for example, note in the database that the e-mail was sent, and check that first.

A bug such as an index out of range ends the whole app, also when it happens in a job. Something has to [restart the app](production.md). A try counts from its start, so a job that keeps crashing the app is given up like any other.

## On a schedule

`cron` has five parts: minute, hour, day of the month, month, and day of the week. All times are UTC.

| `cron` | When |
|---|---|
| `0 3 * * *` | every night at 3:00 |
| `*/15 * * * *` | every 15 minutes |
| `0 9 * * MON-FRI` | at 9:00 on weekdays |
| `0 0 1 * *` | on the first of each month |

Such a job has no parameters. When several copies of your app share the database, one of them runs it.

If the app was off at that time, the job runs once when the app starts again, however many times it missed. To wait for the next time instead:

```blood
@spatter.scheduled(cron: "0 3 * * *", if_missed: .Skip)
```

A job that takes longer than the time until the next one overlaps with it.

## Finished jobs

They are deleted at once. To keep them for a while, put this on a job, or on the service for all of its jobs:

```blood
@spatter.keep(days: 7)
```

`spatter.Jobs.finished()` then lists them.

> [!CAUTION]
> Jobs that are kept, and those that were given up, include their arguments. If those are personal data, such as an e-mail address, they stay in your database for that long too.

## How many at a time

Two jobs run at a time, on threads of their own, so they don't take any from the requests. `jobs.workers` in `app.toml` changes that. With `0` a copy of the app runs no jobs and leaves them to the others.

When the app stops, it starts no more jobs. Those that are running get as long to finish as `server.shutdown_ms` says, 5 seconds unless you changed it. A job that takes longer is cut off and starts over when the app is back.

## Tests

In a test, nothing runs by itself. `spatter.Jobs.run_all()` runs everything that waits, including jobs with a delay, and doesn't wait between tries:

```blood
test "adding a todo sends an e-mail" {
    provide { spatter.Jobs.Memory, Emails.Log, Emails.Jobs, spatter.Base } {
        Emails.Queue.after(minutes: 10).added("milk")?
        assert spatter.Jobs.run_all()? == 1
        assert spatter.Jobs.failed()?.is_empty()
    }
}
```

`spatter.Base` is what jobs need from spatter. A test that also sends requests lists `spatter.Defaults` at the end instead, which includes it.

`spatter.Jobs.Memory` keeps jobs in memory. It is good for tests, and for apps without a database that can afford to lose jobs in a restart. It comes with `spatter` itself.
