# Response caching

Some answers take work to make and are the same for everyone: a front page, a price list, a report. `@spatter.cache` keeps such an answer for a while and gives it to everyone who asks, without running your function again.

```blood
@http.get(path: "/products")
@spatter.cache(seconds: 60, tag: "products")
fn products(page: Option<u64>) -> html.Html
```

It works in `spatter.Pages` and in `spatter.Api`. Nothing is cached unless you ask for it.

| | |
|---|---|
| `seconds` | How long the answer is kept |
| `tag` | Optional. A name for forgetting it earlier |
| `vary` | Optional. Request headers that make a difference, such as `"Accept-Language"`, with commas between them |

## Forget answers early

After a change, clear the tag. The next request runs the function.

```blood
fn add(product: NewProduct) -> http.Response {
    // Save the product first.
    spatter.Cache.clear("products")
    spatter.redirect("/products")
}
```

The layer needs `spatter.Cache`. Several functions can share a tag. With [live updates](live.md), clear first and send the message after that.

## What counts as the same request

The same host, the same path, and the same values for the parameters your function declares. Anything else in the address, such as `?utm_source=mail`, makes no difference. If the function takes a struct with `@http.query_struct`, the whole query counts.

Headers that the function declares count too, and so do those in `vary`. **If your function looks at anything else of the request, don't cache it.** Taking the whole request as a parameter doesn't compile.

## What is never kept

An answer for one person must not reach another. So spatter doesn't keep:

- answers for someone who is signed in. They always get a fresh one. `@spatter.cache` doesn't compile together with `@spatter.auth`
- answers that set a cookie, read the session, show a one-time message or have a form token
- answers that say `Cache-Control: private` or `no-store`
- anything but a `200`, and files and live streams
- answers over 10 MB, unless you raise `cache.max_answer_mb`. In development, the log tells you about them

Do you recognize visitors in a way of your own, such as a key in a header? Then add `Cache-Control: private` to answers that depend on it.

## Good to know

- **Many at once:** when an answer is missing, the function runs once and the others wait for it, for up to 30 seconds.
- **Browsers** ask every time, so `clear` works at once for everybody. If they already have the answer, they get a short `304`. To let them keep it without asking, set a `Cache-Control` header of your own.
- **Memory:** 100 MB for all answers together. When that is full, those not used for longest go. `cache.max_mb` changes it, and `0` turns caching off.
- **With several copies of the app**, each has its own cache, and `clear` only reaches the copy it runs in. The others keep the old answer until its time is over.
- A restart empties the cache.
- Rate limits, the request log and other layers still see every request.
