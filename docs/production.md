# Running in production

> [!WARNING]
> Spatter and Blood are early pre-alphas. Blood's cryptography, which sign-in uses, is unaudited, and Blood says not to use it in production. This guide is for when you decide to anyway, or for things that don't matter much.

## Checklist

- Leave `SPATTER_ENV` unset, or set it to `production`. In development mode, the API docs are public and cookies work without HTTPS.
- Put a proxy in front for HTTPS.
- Run the app under something that restarts it.
- Set `APP__SECRET` if the app has accounts, uses `csrf.tokens`, or runs in several copies that show [messages](forms.md#messages), and use a different one than on your own machine.
- Tell spatter which header your proxy puts the caller's address in, if you use rate limits.
- Back up the database, and the files people send.

## Build it

```sh
blood build -o my-shop
```

The result is one program that doesn't need Blood to run. It reads `app.toml` from the folder it starts in, so copy that along, and the folder `public` if the app has public files. It only runs on the system it was built on: build it on Linux for Linux. For processors that are older than Blood expects, set `BLOOD_CPU=generic` when you build.

## Docker

Every new app comes with a `Dockerfile` that builds it on Linux:

```sh
docker build -t my-shop .
docker run -d --restart always -p 127.0.0.1:8080:8080 -v my-shop-data:/data --env-file .env.production my-shop
```

- `--restart always` starts the app again when it ends.
- `127.0.0.1:` in front of the port keeps others from going around your proxy.
- The database is in `/data`. Without the volume (`-v`), you lose it with the container.
- `.env.production` is a file of yours with settings for this server, such as `APP__SECRET=..`. Git and Docker leave out every file whose name starts with `.env`.

## Without Docker

On Linux, systemd can run and restart it. In `/etc/systemd/system/my-shop.service`:

```ini
[Unit]
Description=my-shop
After=network.target

[Service]
User=my-shop
WorkingDirectory=/opt/my-shop
ExecStart=/opt/my-shop/my-shop
EnvironmentFile=/etc/my-shop.env
Restart=always
RestartSec=1

[Install]
WantedBy=multi-user.target
```

Then run `systemctl enable --now my-shop`. The user needs to be able to write in the folder of the database, and nobody else should be able to read `/etc/my-shop.env`.

## Why it has to be restarted

An error your code declares, such as `std.NotFound`, is an ordinary answer. A bug, such as an index out of range, ends the whole program, and the requests in progress with it. With a restart, that costs you about a second.

When you stop the app, with Ctrl-C or the signal that Docker and systemd send, it takes no new requests and gives open ones 5 seconds to finish. `server.shutdown_ms` changes that. [Background jobs](jobs.md) that are running then get as long again. Docker ends a container after 10 seconds, so raise its limit together with this one.

`GET /health` answers `200` while the app runs, for monitoring. It doesn't look at the database.

## HTTPS

A proxy handles HTTPS and passes requests on. With [Caddy](https://caddyserver.com), which gets certificates by itself, this is the whole `Caddyfile`:

```
shop.example.com {
    reverse_proxy 127.0.0.1:8080
}
```

The sign-in cookie only works over HTTPS outside development, so without a proxy nobody can stay signed in from a browser.

### Whose request is it?

Rate limits count per signed-in caller, and otherwise per address. The app only sees the address of the proxy, so tell it where to find the real one:

```toml
[limit]
address_header = "X-Forwarded-For"
```

Caddy sets that header. With nginx, set one yourself:

```nginx
location / {
    proxy_pass http://127.0.0.1:8080;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
}
```

and use `address_header = "X-Real-IP"`.

Only do this when every request comes through the proxy. Anyone who reaches the app directly can write whatever they like in that header. Without the setting, all strangers share one limit, and one of them can keep everyone else from signing in.

## How much it can take

The app handles several requests at a time: 4 for each processor, and at least 8. More than that wait their turn. Change the number with `SERVER__WORKERS`. More helps when handlers mostly wait for something else, such as another website. There is a ceiling, usually around 190. If you ask for more, the app says so when it starts and uses the ceiling.

A request may have 32 headers, and 8 KiB for its address and headers together. Some proxies add many headers, and cookies count too. If callers get `431`, raise `server.max_headers` or `server.max_head`. Your proxy has limits of its own.

Someone who sends a [file](forms.md#files) over a slow connection keeps a worker busy all that time. So at most half of the workers take files at once, and further ones get `503`. If people send large files often, raise `SERVER__WORKERS`. An upload ends when nothing arrives for a minute, or less than 240 bytes per second on average.

Files wait in the system's temporary folder until your app saves them, so there has to be room. `UPLOADS__TEMP` names another folder. On the same disk as the final place, saving takes no time, because nothing is copied. Your proxy has a limit too: nginx refuses more than 1 MB unless you set `client_max_body_size`.

Blood's server keeps at most 10,000 connections open, and closes any beyond that without an answer. Spatter has no setting for it. Each open page with [live updates](live.md) has one. The operating system's limit on open files (`ulimit -n`) counts too, and is often lower: 1,024 on many Linux servers. With systemd, raise it with `LimitNOFILE=20000` under `[Service]`.

Checking a password takes about 0.2 seconds of a processor's time on purpose, so many people signing in at once still slow everyone down. Do slow work such as sending e-mail in a [background job](jobs.md).

SQLite lets many requests read at once and one write at a time. The others wait up to 5 seconds, and then get a `500`.

With PostgreSQL you can run several copies of the app behind the proxy. With SQLite, run one. Rate limits count per copy, [kept answers](caching.md) belong to one copy, and [live messages](live.md) only reach browsers connected to the copy that sent them.

## Backups

Don't copy the file of a SQLite database while the app runs, because the copy can be broken. Use the `sqlite3` program:

```sh
sqlite3 shop.db ".backup backup.db"
```

For PostgreSQL, use `pg_dump`.

## Logs

The app logs to stderr, one line per request. Set `LOG__FORMAT=json` if a program reads them. Each answer has an `X-Request-Id`, which is also in the log, so you can find a request that someone asks about. Your own messages through `std.Log` carry it too.

## Changing the secret

A new `APP__SECRET` signs everyone out, at once. Without a [list of sign-ins](forms.md#end-sign-ins-early), that is also the only way to end one that was stolen.

Forms that are open at that moment have to be reloaded if `csrf.tokens` is on. Sessions go on.
