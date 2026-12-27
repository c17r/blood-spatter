# Live updates

With live updates, a page changes by itself when something happens on the server: an order ships, a report is ready, someone else adds a todo.

The browser keeps a connection to your app open, and your app sends messages over it (server-sent events). There is nothing to install. Most of the time you write no JavaScript, and the page also works without it.

## Send messages

Three functions of a page service: the page, the address to listen at, and one that changes something.

```blood
@derive(spatter.Pages)
pub service Orders {
    @http.get(path: "/orders/{id}")
    fn show(id: u64) -> html.Html

    @http.get(path: "/orders/{id}/live")
    fn follow(id: u64) -> http.Response

    @http.post(path: "/orders/{id}/ship")
    fn ship(id: u64) -> http.Response
}
```

```blood
pub layer Orders.Real: Orders needs { spatter.Live, .. } {
    // ..
    fn follow(id: u64) -> http.Response { spatter.Live.on("order-$id") }

    fn ship(id: u64) -> http.Response {
        // Change the order first.
        spatter.Live.send("order-$id", "shipped")
        spatter.redirect("/orders/$id")
    }
}
```

- `spatter.Live.on(..)` takes a topic, which is any text you like. Whoever opens the address follows that topic.
- `spatter.Live.send(..)` sends a text to everyone who follows it. It works in handlers and in [background jobs](jobs.md), and does nothing when nobody listens.
- **You decide who may listen.** The address is an ordinary route, so put `@spatter.auth` on it, and check in the function whether the order is theirs. That happens when the browser connects. After 30 minutes the connection ends, the browser connects again, and is checked again.

Send the message **after** the change, because pages look right away. Pages with [`@spatter.cache`](caching.md) have to be cleared before that, too.

## Refresh a part of the page

Add spatter's script to the `<head>` of your layout:

```blood
html"""
<head>
<title>$title</title>
${spatter.live_script()}
</head>
"""
```

Then say which element follows what:

```html
<div id="status" data-live="/orders/7/live">On its way</div>
```

When a message arrives, the script fetches the page again, as the same visitor, and swaps the element that has this `id`. The rest of the page stays as it is, with everything typed into it.

- The element needs an `id`. A page can have several such elements, also with the same address.
- What someone typed **inside** a swapped element is lost, so keep forms outside.
- Several messages in a row lead to one request. The text of a message doesn't matter here.
- The script notices when it may have missed a message, for example while the app restarted, and then refreshes.
- While a tab is hidden, it isn't connected. It catches up when someone looks at it again.
- Without JavaScript, the page shows what was true when it was loaded.
- Fetching the page again is a request like any other. It counts for [rate limits](../spatter/README.md#rate-limits), and a [one-time message](forms.md) that is waiting is shown and gone.

In development, the log tells you about a page that has `data-live` but not the script. The script is a file of your own site, so it works with a strict `Content-Security-Policy`.

## Use the messages yourself

Leave out spatter's script, and read the messages in your own:

```js
const orders = new EventSource('/orders/7/live');
orders.onmessage = (e) => console.log(e.data);  // shipped
```

Any program that knows server-sent events can listen, for example `curl -N`. To send more than a word, make the text JSON. A message can have 64 KB. A longer one arrives empty, and the log says so.

Each connection begins with an event named `spatter`, for spatter's own script. `onmessage` doesn't get it.

## Try it in a test

`spatter.Defaults` has all of this. A stream has no end, so test the parts around it:

```blood
test "only people who signed in can follow an order" {
    provide { Orders.Real, Orders.Http.App, spatter.Auth.Test, spatter.Defaults } {
        assert http.call(.Get, "/orders/7/live").status == 401
    }
}
```

## Good to know

- **Messages aren't kept.** Whoever isn't connected misses them.
- **With several copies of the app**, a message only reaches browsers that are connected to the copy that sent it. Live updates suit apps that run as one copy.
- An open connection keeps no worker busy. All connections together are [limited to 10,000](production.md#how-much-it-can-take).
- Browsers allow a site only six connections at a time over HTTP/1.1, for all of its tabs together. With a proxy that speaks HTTP/2, such as Caddy, that isn't a concern.
- A browser that is too slow to take its messages is disconnected, and connects again.
- Messages go from server to browser. For the other way, use a form or `fetch`. WebSockets aren't there yet.
