# Build a site

This guide starts with a website that has accounts and forms, and adds a page, a field and a test to it.

You need Blood and the `spatter` command: see [Install](getting-started.md#install).

## Create it

```sh
spatter new my-site --site
cd my-site
spatter dev
```

Open http://127.0.0.1:8080, register, and add something to your list. Everything works without JavaScript.

| | |
|---|---|
| Home | For everyone |
| Todos | Everyone who signed in has a list of their own |
| Your account | Changing the password, and signing out on all devices |

There are no e-mail addresses, so nobody can get a new password when they forget theirs.

Leave `spatter dev` running. When you save a file, the browser shows the new version by itself.

## Look around

A page takes three steps. Take the list of todos:

1. **The address** is in `todo_pages.blood`, in the service. `@spatter.auth` above it keeps strangers out, and sends them to the sign-in page:

   ```blood
   @derive(spatter.Pages)
   @spatter.auth
   pub service TodoPages {
       @http.get(path: "/")
       fn list() -> html.Html fails { DatabaseFailed }
       ..
   }
   ```

2. **The work** is in the layer below it. It gets the todos and gives them to a template:

   ```blood
   fn list() -> html.Html fails { DatabaseFailed } {
       layout("Your todos", Views.todos.list(Todos.all()?, spatter.Form.empty<NewTodo>()))
   }
   ```

3. **The HTML** is in `templates/todos/list.html`. Its first line says what it takes.

`site.blood` says which pages are where: those in `todo_pages.blood` are under `/todos`, and those in `account_pages.blood` under `/account`. Its `layout` puts the menu around every page.

The queries are apart from the pages, in `todos.blood` and `accounts.blood`.

## Change the look

The styles are in `public/site.css`, and the HTML around every page is in `templates/layout.html`. Give the site another color, in `site.css`:

```css
--accent: #8a2be2;
```

The second `--accent` in that file is for people who use dark mode.

You can replace the whole file. Nothing else depends on it, but `form.field(..)` writes the classes `field` and `error`.

## Add a page

Let's say something about the site at `/about`.

1. Make `templates/about.html`:

   ```html
   <p>We keep lists, and nothing else.</p>
   ```

2. In `site.blood`, add the address to the service `Site`:

   ```blood
   @http.get(path: "/about")
   fn about() -> html.Html
   ```

3. And the page to the layer `Site.Real`:

   ```blood
   fn about() -> html.Html { layout("About", Views.about()) }
   ```

4. Link to it in `templates/menu.html`, right below `<nav>`:

   ```html
   <a href="/about">About</a>
   ```

Between two of these steps, `spatter dev` may say that something is missing. The last version that worked keeps running.

## Add a field

A todo can have notes.

1. In `database.blood`, add a migration at the end of the list. The app runs it at the next start:

   ```blood
   sql.Migration { version: 4, name: "add_notes", up: "ALTER TABLE todos ADD COLUMN notes TEXT NOT NULL DEFAULT ''" },
   ```

2. In `todos.blood`, add the type, and the field in `Todo` and `TodoChange`:

   ```blood
   pub type Notes = str where self.len() <= 1000

   pub struct Todo { pub id: u64, pub title: str, pub done: bool, pub notes: str }

   pub struct TodoChange { pub title: Title, pub done: bool, pub notes: Notes }
   ```

3. In the two queries there that start with `SELECT`, change `id, title, done` to `id, title, done, notes`. Then store the notes in `change`:

   ```blood
   let title: str = change.title.clone()
   let notes: str = change.notes.clone()
   let changed = sql"UPDATE todos SET title = $title, done = ${change.done}, notes = $notes WHERE id = $id AND owner = ${spatter.User.name()}".exec() catch { e => fail database_failed(e) }
   ```

4. In `todo_pages.blood`, the form in `edit` starts with what there is:

   ```blood
   spatter.Form.of(TodoChange { title: Title(todo.title), done: todo.done, notes: Notes(todo.notes) })
   ```

5. In `templates/todos/edit.html`, show the field:

   ```html
   ${form.field("notes", input: "textarea")}
   ```

Open a todo and write more than 1000 characters. The browser stops you. If someone gets around that, the app refuses the form and says why, because the rule is in the type.

## Test it

Tests run the whole site in memory, each with an empty database of its own. Add one to `site_tests.blood`:

```blood
test "a todo can have notes, up to a point" {
    provide { std.sys.Clock.Live, std.sys.Random.Live, std.sys.MemFs(), sql.sqlite.MemoryWith(migrations: migrations()), TestSite } {
        assert send("/account/register", ADA).status == 303
        assert send("/todos", "title=milk").status == 303
        assert send("/todos/1", "title=milk&notes=the+blue+one").status == 303
        assert open("/todos/1").contains("the blue one")
        assert send("/todos/1", "title=milk&notes=${"x".repeat(1001)}").status == 422
    }
}
```

Browsers send every field of a form, also an empty one. Two tests that are already there now have to do the same, so add `&notes=` to what they send:

```blood
assert send("/todos/1", "title=Buy+oat+milk&done=true&notes=").status == 303
```

```blood
assert send("/todos/1", "title=mine+now&notes=").status == 404
```

Then run `blood test`. If `spatter dev` isn't running, run `spatter templates` first, so that `views.blood` is up to date.

## Take out what you don't need

To start with your own subject, remove `todos.blood`, `todo_pages.blood` and `templates/todos/`, and then every line the compiler complains about. The compiler doesn't see addresses, so look for `/todos` too: in the templates, and in `account_pages.blood`, which goes there after signing in. A new site can also lose its migrations for the table `todos`. Once it has run somewhere, leave them, and add one that drops the table.

## Next

- [Pages](pages.md): more about templates, error pages and public files, and an API next to the pages
- [Forms and sessions](forms.md): all kinds of fields, files that people send, and sessions
- [Database](database.md): more about queries and migrations, and how to use PostgreSQL
- [Background jobs](jobs.md), [live updates](live.md) and [response caching](caching.md)
- [Running in production](production.md)
