# Pages

Pages are what people see in a browser. You write them in Blood, and spatter sends them as HTML.

This guide adds pages to an app made with `spatter new my-list`. For something that is a website from the start, see [Build a site](site.md). To let people send something, go on with [Forms and sessions](forms.md).

## Write a page

Add Blood's `html` package to `deps` in `package.blood`, and run `blood pkg lock`:

```blood
Dep { name: "html", source: .Blood }
```

Pages are the functions of a service that derives `spatter.Pages`. Put this in a new file, `pages.blood`:

```blood
/// What people see.
namespace my_list

@derive(spatter.Pages)
pub service Site {
    @http.get(path: "/")
    fn home() -> html.Html fails { DatabaseFailed }

    @http.get(path: "/list/{id}")
    fn one(id: u64) -> html.Html fails { std.NotFound, DatabaseFailed }

    /// The API keeps working, now under `/api`.
    @http.mount(path: "/api")
    fn api(mut r: http.At<Todos.Http.Routes>) -> http.Response
}

/// What every page has around it.
priv fn layout(title: str, body: html.Html) -> html.Html needs { spatter.Assets } {
    html"""
    <!DOCTYPE html>
    <html lang="en">
    <head>
      <meta charset="utf-8">
      <meta name="viewport" content="width=device-width, initial-scale=1">
      <title>$title</title>
      <link rel="stylesheet" href="${spatter.asset("/site.css")}">
    </head>
    <body><h1>$title</h1>$body</body>
    </html>
    """
}

pub layer Site.Real: Site needs { Todos, spatter.Assets } {
    fn home() -> html.Html fails { DatabaseFailed } {
        let rows = [html"<li><a href='/list/${t.id}'>${t.title}</a></li>" for t in Todos.all()?]
        layout("Things to do", html"<ul>$rows</ul>")
    }

    fn one(id: u64) -> html.Html fails { std.NotFound, DatabaseFailed } {
        let todo = Todos.get(id)?
        layout(todo.title, html"<p>${if todo.done { "Done" } else { "Not done yet" }}</p>")
    }

    fn api(mut r: http.At<Todos.Http.Routes>) -> http.Response { Todos.Http.handle(mut r) }
}
```

- **Values are escaped.** A todo called `<script>` shows up as that text and does nothing.
- **A layout is an ordinary function** that takes a page and puts something around it. So is any part you use more than once.
- **Attributes** in `html".."` take single quotes. In `html""".."""`, which starts on a new line, both work.

An app answers through one service, and that one mounts the others. In `main.blood`, `Site` therefore takes the place of `Todos.Http.App`:

```blood
Todos.Database, Site.Real, Site.Http.App, spatter.PublicFiles, spatter.Defaults
```

Put some CSS in `public/site.css`, run `spatter dev`, and open http://127.0.0.1:8080. When you save a file, the browser shows the new version by itself.

## Keep the HTML in files

HTML can also live in files of its own, in the folder `templates`. Each file becomes a function: `templates/list.html` is `Views.list(..)`, and `templates/users/row.html` is `Views.users.row(..)`.

What you write in them is what goes inside `html"""` in Blood. The first line says what the template takes. Leave it out when that is nothing.

`templates/layout.html`:

```html
<!-- (title: str, body: html.Html) needs { spatter.Assets } -->
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <title>$title</title>
  <link rel="stylesheet" href="${spatter.asset("/site.css")}">
</head>
<body><h1>$title</h1>$body</body>
</html>
```

`templates/list.html`, which uses another template for each todo:

```html
<!-- (todos: Vec<Todo>) -->
<ul>
  ${[Views.row(t) for t in todos]}
</ul>
```

`templates/row.html`:

```html
<!-- (todo: Todo) -->
<li>${if todo.done { html"<s>${todo.title}</s>" } else { html"<a href='/list/${todo.id}'>${todo.title}</a>" }}</li>
```

A page then puts them together:

```blood
fn home() -> html.Html fails { DatabaseFailed } { Views.layout("Things to do", Views.list(Todos.all()?)) }
```

`spatter dev` turns the files into `views.blood` whenever you save one. Without it, run `spatter templates`.

- **Keep `views.blood` in git**, because `blood build` and `blood test` need it and don't make it themselves. `spatter templates --check` fails when it is out of date, which is useful before a release.
- **Mistakes stop the build**, like any other in Blood. The message names `views.blood`, where the line looks the same as in your template.
- **"`todo` is not bound"**, or `todo.done`, usually means that the first line is missing or doesn't name `todo`.
- **You can mix files and `html".."`.** Both give `html.Html`, so a page can call a template, and a template can call your own functions.
- `$name` puts in a value, and `${..}` any Blood expression. Write `$$` for a `$` right before a name or `{`, for example in JavaScript, and `\\` for a `\`.
- A name is made of lowercase letters, digits and `_`.

## What a page can answer

| Return | For |
|---|---|
| `html.Html` | A page |
| `http.With<html.Html>` | A page with a status or headers of its own |
| `http.Response` | Anything else: `spatter.redirect("/")`, or `spatter.page(html, status: 422)` for a page with a status |

`@spatter.auth`, `@spatter.limit` and `prefix:` work as in an API. Pages aren't in `/docs`.

## Errors

When a page fails, people get a page that says what is wrong, in plain words and without details. The same goes for a browser that opens an address that doesn't exist. APIs keep answering JSON.

To have your own, write a layer for `spatter.ErrorPage`. It can leave what it doesn't cover to the one below:

```blood
pub layer Site.Errors: spatter.ErrorPage needs { spatter.ErrorPage } {
    fn render(status: u16) -> html.Html {
        if status == 404 { html"<h1>Nothing here</h1><p><a href='/'>Back to the list</a></p>" } else { spatter.ErrorPage.render(status) }
    }
}
```

List it last in `provide`, after `spatter.Defaults`.

## Public files

`spatter.PublicFiles` serves the images, styles, scripts and videos in the folder `public`: `public/site.css` is at `/site.css`.

- **Everything in that folder can be read by anyone**, signed in or not. Files and folders whose name starts with a dot are left out, except `.well-known`.
- A page of yours at exactly the same address wins. One with a parameter doesn't: with a page at `/{id}`, `/favicon.ico` still gives the file. The same goes for spatter's own addresses, such as `/health` and `/docs`.
- Blood wants parameters at the same place in an address to have the same name. `/{id}` and `/{id}/{month}` work together, `/{id}` and `/{year}/{month}` stop the app at startup.
- Files can have any size. One larger than 1 MB is sent in pieces, so the app never holds it in memory as a whole. The browser then can't tell how much is left of a download. Asking for a part of a file works, so people can skip ahead in a video.
- `public.folder` in the settings names another folder.

`spatter.asset("/site.css")` gives the address with a version, such as `/site.css?v=3f9a1c20b7de`. Browsers keep the file for a year, and still get a new one at once, because its address changes. Files at their plain address are kept too, but browsers ask each time whether they changed.

When there is no such file, you get the plain address back and the log says so.

The files stay next to the program and aren't part of it. The `Dockerfile` of a new app copies them. Without Docker, copy the folder along with the program.

## Test a page

```blood
test "the list shows what there is to do" {
    provide {
        std.sys.Clock.Live, std.sys.Random.Live, std.sys.MemFs(), sql.sqlite.MemoryWith(migrations: migrations()),
        Todos.Database, Site.Real, Site.Http.App, spatter.PublicFiles, spatter.Defaults
    } {
        let _ = Todos.add(NewTodo { title: Title("Buy <milk>") })?
        let page = http.call(.Get, "/")
        assert page.status == 200
        assert (std.bytes.to_str(page.body.as_bytes()) ?? "").contains("Buy &lt;milk&gt;")
    }
}
```

`std.sys.MemFs()` is an empty disk in memory, because public files need one.

## Good to know

- `spatter dev` adds a small script to your pages that refreshes them. It is never there otherwise. A page whose `Content-Security-Policy` forbids scripts isn't refreshed. `SPATTER_REFRESH=0` turns it off.
- Public files aren't compressed or bundled. A proxy can compress them.
