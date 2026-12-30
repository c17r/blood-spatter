# Forms and sessions

A form lets people send something. A session remembers something about them until their next visit.

This guide goes on with the app from [Pages](pages.md), which shows a list of things to do.

## Write a form

A form is a struct, with the same rules as a JSON body. Add `spatter.FormFields` to the `NewTodo` and `TodoChange` in `todos.blood`:

```blood
@derive(std.Json, spatter.FormFields)
pub struct NewTodo { pub title: Title }

@derive(std.Json, spatter.FormFields)
pub struct TodoChange { pub title: Title, pub done: bool }
```

One function shows the form and another takes it. Put this in a new file, `editor.blood`:

```blood
/// The forms.
namespace my_list

@derive(spatter.Pages)
pub service Editor {
    @http.get(path: "/")
    fn new_todo() -> html.Html

    @http.post(path: "/")
    @http.form(form)
    fn add(form: spatter.Form<NewTodo>) -> http.Response fails { DatabaseFailed }

    @http.get(path: "/{id}")
    fn edit(id: u64) -> html.Html fails { std.NotFound, DatabaseFailed }

    @http.post(path: "/{id}")
    @http.form(form)
    fn save(id: u64, form: spatter.Form<TodoChange>) -> http.Response fails { std.NotFound, DatabaseFailed }
}

priv fn new_page(form: spatter.Form<NewTodo>) -> html.Html needs { spatter.Assets, spatter.Csrf } {
    layout("New todo", html"""
    <form method="post">
      ${spatter.csrf_token()}
      ${form.field("title", label: "What do you have to do?")}
      <button>Add</button>
    </form>
    """)
}

priv fn edit_page(form: spatter.Form<TodoChange>) -> html.Html needs { spatter.Assets, spatter.Csrf } {
    layout("Change todo", html"""
    <form method="post">
      ${spatter.csrf_token()}
      ${form.field("title")}
      ${form.field("done")}
      <button>Save</button>
    </form>
    """)
}

pub layer Editor.Real: Editor needs { Todos, spatter.Assets, spatter.Csrf, spatter.Message } {
    fn new_todo() -> html.Html { new_page(spatter.Form.empty<NewTodo>()) }

    fn add(form: spatter.Form<NewTodo>) -> http.Response fails { DatabaseFailed } {
        let .Some(todo) = form.value else { return spatter.page(new_page(form), status: 422) }
        if Todos.all()?.any({ t => t.title == todo.title }) {
            return spatter.page(new_page(form.with_error("title", "That is on the list already")), status: 422)
        }
        let _ = Todos.add(todo)?
        spatter.Message.set("Added!")
        spatter.redirect("/")
    }

    fn edit(id: u64) -> html.Html fails { std.NotFound, DatabaseFailed } {
        let todo = Todos.get(id)?
        edit_page(spatter.Form.of(TodoChange { title: Title(todo.title), done: todo.done }))
    }

    fn save(id: u64, form: spatter.Form<TodoChange>) -> http.Response fails { std.NotFound, DatabaseFailed } {
        let .Some(change) = form.value else { return spatter.page(edit_page(form), status: 422) }
        let _ = Todos.change(id, change)?
        spatter.Message.set("Saved!")
        spatter.redirect("/")
    }
}
```

`Site` in `pages.blood` shows it under `/edit`. Add this to the service:

```blood
    @http.mount(path: "/edit")
    fn editor(mut r: http.At<Editor.Http.Routes>) -> http.Response
```

And to `Site.Real`, which now also needs `Editor`, `spatter.Csrf` and `spatter.Message`:

```blood
    fn editor(mut r: http.At<Editor.Http.Routes>) -> http.Response { Editor.Http.handle(mut r) }
```

Last, list `Editor.Real` before `Site.Real` in `main.blood`.

- **`form.value`** is there when everything is valid. Otherwise show the page again with `status: 422`: what was typed is still there, with an error at every field that is wrong.
- **`form.with_error("title", "..")`** adds an error that only your code can know about. With `""` as the name, it is about the form as a whole, and `form.error("")` gives it.
- **`spatter.Form.of(..)`** starts a form with what there is, for editing.
- **`spatter.redirect(..)`** after saving keeps a reload from sending the form again.

## Fields

`form.field("title")` writes a label, the input and the error:

```html
<div class="field">
  <label for="field-title">Title</label>
  <input id="field-title" name="title" required maxlength="80" type="text" value="">
  <p class="error" id="field-title-error">This is required</p>
</div>
```

There is no styling. Use the classes `field` and `error` in your own CSS.

| Type of the field | Input |
|---|---|
| `str` | Text. A password when the name contains `password` |
| A number | A number, with the smallest and largest one from its rule |
| `bool` | A checkbox |
| An enum of plain names | A list to choose from |
| `Option<..>` | The same, and it may stay empty |
| `Vec<..>` of an enum | A list to choose several from |
| `spatter.File` | A [file](#files) to choose. A `Vec` of them takes several |

Three things can follow the name:

| | |
|---|---|
| `label: "Due date"` | Without it, the name of the field in words |
| `input: "date"` | Another input, such as `email`, `password` or `textarea` |
| `attrs: html.Attrs.new().set("placeholder", "Milk")` | More attributes |

To write the HTML yourself, use `form.text("title")` for what was typed and `form.error("title")` for the error. For a `bool`, the text is `true` or empty or `false`, and a checkbox needs `value="true"`. `form.texts("tags")` gives everything chosen in a list.

- The browser checks what it can before it sends a form. Your app always checks everything again.
- Errors read "This must be 1 to 80 characters". `@spatter.validation(message: "Give it a title")` on the field says it your way.
- Passwords are never sent back to the browser. This goes by the name of the field, or by `input: "password"`.
- A required field that was left empty is an error, unless it is a `str` without a rule. An empty number or choice counts as not given, so it gets its default when it has one.
- A form can't hold objects.
- A name that doesn't exist shows up on the page as `spatter: this form has no field ..`.

## Files

People can send files with a form. It is an ordinary form, with no script:

```blood
@derive(std.Json, spatter.FormFields)
pub struct NewPhoto {
    pub title: Title,
    @spatter.file(max_mb: 5, types: "image/*")
    pub photo: spatter.File,
}
```

```html
<form method="post" enctype="multipart/form-data">
```

`form.field("photo")` writes the input. The form needs that `enctype`, or browsers leave the files out. An `Option<spatter.File>` may stay empty, and a `Vec<spatter.File>` holds up to 20.

You decide where a file goes. The folder has to exist:

```blood
fn add(form: spatter.Form<NewPhoto>) -> http.Response fails { spatter.File.Error } {
    let .Some(new) = form.value else { return spatter.page(new_photo_page(form), status: 422) }
    let name = new.photo.random_name()
    new.photo.save("/srv/shop/photos/$name")?
    spatter.redirect("/photos/$name")
}

fn show(name: str) -> http.Response { spatter.send_file("/srv/shop/photos", name) }
```

The layer that does this `needs { spatter.Files }`.

| | |
|---|---|
| `photo.save(path)` | Keeps the file at `path`. It never replaces one that is there |
| `photo.read()` | The whole file, to store it somewhere else. It is held in memory |
| `photo.random_name()` | A name nobody can guess, such as `9f2c41d0a87b3e65c1f0924ab7d8e311.jpg` |
| `photo.name` | What the visitor calls it. Show it, but never use it in a path |
| `photo.size`, `photo.kind` | Bytes, and what it is, such as `image/jpeg` |

- **Until you save it, a file is in a private temporary folder.** Files you don't save are deleted when the request ends. What a crash leaves behind is deleted later.
- **Size:** 10 MB for each file, unless the field has a `max_mb` or the app sets `uploads.max_mb`. The app never holds a file in memory as a whole.
- **`types` goes by what is in a file**, not by its name. Spatter knows common images, audio, video, PDF and ZIP. It can't recognize text, so SVG, HTML and CSV can't be in `types`, and have an empty `kind`. Word and Excel files count as `application/zip`.
- **The start of a file can lie.** Someone can make a file that begins like a picture and isn't one. Spatter doesn't look for viruses either.
- **After an error, people have to choose their files again.** Browsers don't let anyone fill that in for them.
- **Don't save into `public`.** Everybody can read everything there, and an uploaded page would run as part of your site.
- **`spatter.send_file(folder, name)`** goes in a route of your own, so you decide who may see a file. A `name` that leads out of the folder gets `404`. Images, audio, video, PDF and plain text open in the browser. Everything else is downloaded.

An API takes files in the same way, with `@http.form(photo)` and `photo: NewPhoto`. What is wrong comes back as JSON, with `422`. The generated client can't send files.

A service that mounts one that takes files needs what that one needs: `spatter.AppState`, `spatter.Arrivals`, `spatter.Files`, `std.Log`, and for pages `spatter.Csrf`.

In tests, `spatter.Defaults` keeps files in memory. What a test saves, `spatter.send_file` finds.

## Requests from other sites

A page on another site could send a form to yours, in the name of a visitor who is signed in. This is called CSRF. Browsers say which site a request comes from, and spatter answers `403` to anything from elsewhere that would change something. That covers every `@http.post`, `put`, `patch` and `delete` of a service with `@derive(spatter.Pages)`. You don't have to do anything for it.

- **A `GET` must never change anything**, because links from other sites are fine.
- **Requests that say nothing are let through.** They come from programs, and from a few browsers from before 2020.
- **Subdomains are other sites.** `https://blog.example.com` can't send forms to `https://example.com`.
- **APIs aren't checked**, also when a page mounts them.
- `@spatter.from_other_sites` above a function lets everybody in, for example a payment provider. Check in another way who sent it.

### Tokens

Some security rules ask for a token in every form as well. Set `csrf.tokens = true` in `app.toml`, and [`app.secret`](../spatter/README.md#sign-in-and-permissions) if the app has none yet.

`spatter.csrf_token()` then writes a hidden field with the token. While tokens are off it writes nothing, so it can always be there. A script sends the token as the header `X-CSRF-Token`.

A form without a token gets `403`, and the log says which function it was for. One with an old token, for example from before signing in, is told to reload the page.

## Messages

`spatter.Message.set("Added!")` leaves a message for the next page, and `spatter.Message.take()` gets it once. A layout is a good place to show it. In `pages.blood`:

```blood
priv fn news() -> html.Html needs { spatter.Message } {
    match spatter.Message.take() { .Some(text) => html"<p class='news'>$text</p>", .None => html"" }
}
```

Now `home` can start with it: `layout("Things to do", html"${news()}<ul>$rows</ul>")`.

The browser keeps the message in a signed cookie for up to ten minutes, so this needs no session. About 1000 characters fit.

## Sessions

A session keeps something for one visitor, signed in or not, such as a shopping cart. Say in `main.blood` where to keep it, anywhere before `spatter.Defaults`:

| Layer | Where |
|---|---|
| `spatter.sql.Sessions` | In your database. Survives a restart, and several copies of the app can share it |
| `spatter.Session.Memory` | In the app itself, until it stops. Good for tests |

Any value that can be JSON can go in. In a layer that `needs { spatter.Session }`:

```blood
let seen = spatter.Session.get<Vec<u64>>("seen")? ?? []
seen.push(id)
spatter.Session.set("seen", seen)?
```

- The function `fails { spatter.Session.Error }`, for when the database is down.
- `spatter.Session.remove("seen")?` forgets one thing, and `spatter.Session.clear()?` everything. Clear it when someone signs out, if the next person at that computer shouldn't see it.
- A visitor gets a cookie only once there is something to keep. It is gone when the browser closes.
- A session ends when nobody used it for `session.idle_minutes`, which is 120 unless you set it. Some last up to a tenth longer.
- `spatter.sql.Sessions` makes the table `spatter_sessions` by itself.

## Sign-in pages

In an app with accounts, a stranger who opens a page with `@spatter.auth` sees an error page. To send them to your sign-in page instead, name it in `app.toml`:

```toml
[auth]
sign_in_page = "/sign-in"
```

After signing them in, send them back to the page they wanted, or to another one if there was none:

```blood
spatter.Auth.sign_in(name, [])
spatter.redirect_back("/")
```

It only ever goes to a page of your own site. The layer that calls it needs `spatter.AppState`. APIs keep answering `401`.

### End sign-ins early

A sign-in is a signed cookie, and is good until it expires. To be able to end it earlier, list `spatter.sql.SignIns` in `main.blood`, before the sign-in layer. It remembers in the table `spatter_sign_ins` who is signed in.

```blood
let all = spatter.Auth.sign_ins("ada")?               // when, until when, and with which browser
let _ = spatter.Auth.sign_out_everywhere("ada")?      // after a new password, for example
```

- The layer that calls these needs `spatter.Auth.SignIns`, and the function `fails { spatter.Auth.Error }`.
- `spatter.Auth.sign_out()` then also ends the sign-in for whoever copied the cookie.
- It costs one query for every request of someone who is signed in. While the database is down, they get `503`.
- Everyone has to sign in again once, after you add it.
- Tokens from `spatter.Auth.token` aren't covered.

## Test a form

```blood
test "a todo needs a title, and shows up once added" {
    provide {
        std.sys.Clock.Live, std.sys.Random.Live, std.sys.MemFs(), sql.sqlite.MemoryWith(migrations: migrations()),
        Todos.Database, Editor.Real, Site.Real, Site.Http.App, spatter.PublicFiles, spatter.Defaults
    } {
        let empty = http.call(.Post, "/edit", "", "title=")
        assert empty.status == 422
        assert (std.bytes.to_str(empty.body.as_bytes()) ?? "").contains("This is required")

        let added = http.call(.Post, "/edit", "", "title=Buy+milk")
        assert added.status == 303 && Todos.all()?.len() == 1
        let line = added.header("Set-Cookie") ?? ""
        let next = http.call(.Get, "/", "Cookie: ${line.split(";")[0]}\r\n", "")
        assert (std.bytes.to_str(next.body.as_bytes()) ?? "").contains("Added!")
    }
}
```
