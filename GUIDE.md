# A guide to Neko

What the [README](README.md) leaves out. Every annotation is declared in the module `Neko`, in
[`src/neko/neko.sz`](src/neko/neko.sz). Most pieces of code here are parts of a larger program: names such as
`Database` or `Session` stand for modules of yours.

- **Requests:** [parameters](#parameters), [paths](#paths), [the whole request](#the-whole-request),
  [JSON bodies and rules](#json-bodies-and-rules), [other bodies](#a-body-of-any-type), [forms and files](#forms-and-files)
- **Answers:** [values](#what-a-route-returns), [errors](#errors), [cookies](#cookies), [headers and caches](#headers-and-caches),
  [gzip and ETag](#gzip-and-etag), [parts](#an-answer-in-parts), [events](#server-sent-events), [WebSockets](#websockets),
  [static files](#static-files)
- **Around the routes:** [shared values](#shared-values-and-transactions), [sessions and passwords](#sessions-and-passwords),
  [middlewares](#middlewares), [rate limits](#rate-limits), [CORS](#cors), [hidden fields](#hidden-fields),
  [OpenAPI documents](#openapi-documents)
- **Running it:** [deployment](#deployment), [HTTPS](#https-and-http3), [proxies](#behind-a-proxy),
  [several apps](#several-apps-in-one-program), [shutdown](#shutdown), [logs](#logs), [traces](#traces),
  [request logs](#request-logs), [tests](#tests)

## Parameters

| Before a parameter | Its value |
|---|---|
| nothing, or `@Neko.path` | the piece of the path with its name |
| `@Neko.query`, `@Neko.query("order-by")` | a query parameter |
| `@Neko.header`, `@Neko.header("x-token")` | a header; `x_token` reads `x-token` |
| `@Neko.cookie`, `@Neko.cookie("visits")` | a cookie |
| `@Neko.signed_cookie("__Host-cart")` | a [signed cookie](#signed-cookies), of any type |
| `@Neko.credential(scheme: :bearer)` | the token of `Authorization: Bearer TOKEN` |
| `@Neko.credential(scheme: :basic)` | `user:password` of `Authorization: Basic ...` |
| `@Neko.credential("x-key")` | a key in a header of its own |
| `@Neko.client` | the address of the client, as an `Ip.Address` |
| `@Neko.request` | [the whole request](#the-whole-request) |
| `@Neko.span` | the span of the request, see [traces](#traces) |
| `@Neko.body` | the body |
| `@Neko.form`, `@Neko.form("by-whom")` | a field of a form |
| `@Neko.file`, `@Neko.file("picture")` | a file of a form: `Upload`, `Upload?` or `[Upload]` |
| `@Neko.depends(Module.function)` | a [shared value](#shared-values-and-transactions) |
| `@Neko.output` | where a [`@Neko.stream`](#an-answer-in-parts) route writes |
| `@Neko.channel` | the page of a [`@Neko.events`](#server-sent-events) route |
| `@Neko.connection(as: :socket)` | the other end of a [`@Neko.socket`](#websockets) route |

- A value may have any type with a `Decode`: numbers, `Bool`, `String`, enumerations, and `Date`, `Time`, `Timestamp`,
  `Timestamptz`, `Uuid` and `Decimal` of the standard library.
- A path that does not fit is a 404. Anything else that does not fit is a 422 that names the field.
- A missing or unreadable credential is a 401 with `WWW-Authenticate`.
- A parameter with a default, or of a type `T?`, may be left out.
- A `_` at the start of a name says that the function does not use it: `@Neko.query _page: Int` reads `page`.
- A parameter without an annotation that is not in the path does not compile.

## Paths

`:name` is one piece, and `*rest` all the others, with their slashes. A parameter with the same name reads it, also from the
`prefix:` of the router of the same module. Write `@Neko.path` in a function of `@Neko.provides`, and for a name in the
prefix of another module.

`:_` is a piece that may be anything, and `*_` the same for the rest:

```elixir
  # The old addresses had a shop name here.
  @Neko.get("/old/:_/status")
  pub fn status() :: String, do: "open"
```

To check a piece without using it, give the parameter a `_`:

```elixir
  # The piece must be a number.
  @Neko.get("/ping/:id")
  pub fn ping(_id: Int) :: String, do: "pong"
```

A verb may follow a name, as in the [custom methods of Google](https://google.aip.dev/136):

```elixir
  @Neko.get("/orders/:order")
  pub fn order(order: Int) :: Int, do: order

  @Neko.post("/orders/:order:cancel")
  pub fn cancel(order: Int) :: String, do: "order #{order} is cancelled"
```

It goes only at the end of a path. Where some route has a verb, a `:` in that piece always starts one, so a name with a `:`
must be written with `%3A`.

Routers can contain routers. Prefixes add up, and a route has the `tag:` of its closest router:

```elixir
@Neko.router(prefix: "/users", tag: "Users")
mod Users do
  @Neko.get("/:id")
  pub fn show(id: Int) :: {:ok, User} | {:error, :not_found} do
    if (id == 7), do: {:ok, %User{id: 7, name: "Ana"}}, else: {:error, :not_found}
  end
end

@Neko.router(prefix: "/admin", routers: [Users])
mod Admin do
end

@Neko.app(title: "Shop", routers: [Admin])
mod Main do
```

Before the port opens the app refuses duplicate routes, malformed paths, names that nobody reads and a body in a `GET`. It
lists them all and exits with 1. `Neko.print_routes(Main)` prints every route without opening a port.

## The whole request

```elixir
  # Any file of a shop.
  @Neko.get("/:shop/*file")
  pub fn place(@Neko.request request: Request) :: String do
    Request.name(request, "shop") <> ": " <> Request.name(request, "file")
  end
```

A `Request` has `method`, `path`, `names`, `route`, `query`, `raw_query`, `headers`, `host`, `scheme` and `client`. `route` is the
path as the program wrote it, `/orders/:order`. It is `""` in a middleware of the app, which runs before the route is known.

- `Request.name(request, "id")` gives a piece of the path. It raises for a name that the path does not have.
- `Request.find` and `Request.all` look for a name in `query` or `headers`, and `Request.cookies` reads the cookies.
- The body is not in it: ask for `@Neko.body` beside it.
- What you read from it is not in the documents.
- Printing the request hides its query and headers. Printing `request.headers` shows them, with the tokens in them.

## JSON bodies and rules

```elixir
mod CreateUser do
  pub struct
    @Neko.rule(min_length: 2, max_length: 80)
    name: String,
    @Neko.rule(min: 0, max: 150)
    age: Int = 18
  derive Encode, Decode
end
```

- `@Neko.rule` takes `min` and `max` for numbers, `min_length` and `max_length` for texts, and `one_of`. The compiler checks that a
  rule fits its field. A body that breaks rules is a 422 that lists them all.
- The client must send `content-type: application/json`, or it gets a 415. So a page of another site cannot send one
  silently. Compressed bodies are refused.
- For a type `T?`, no body and `null` are nil.

Unknown fields are ignored, unless the route refuses them:

```elixir
mod Stock do
  pub struct Change do
    price: Int? = nil
    stock: Int? = nil
    derive Encode, Decode
  end

  @Neko.patch("/stock/:item")
  pub fn update(item: Int, @Neko.body(unknown: :refused, ignored: ["id", "created_at"]) change: Change) :: Change do
    print("item #{item}")
    copy change
  end
end
```

Here `{"stok": 3}` is a 422. `ignored` has the names that may come all the same.

## A body of any type

A `Media` takes the body as it came. A function may have several methods:

```elixir
@Neko.router(prefix: "/old")
mod OldShop do
  @Neko.get("/*rest")
  @Neko.post("/*rest")
  @Neko.delete("/*rest")
  pub fn passed(
    @Neko.request request: Request,
    @Neko.body given: Media,
    @Neko.depends(OldServer.open) old: OldServer
  ) :: Response(Media) do
    let answer = OldServer.ask(old, request, given)

    Response.of(answer.body, status: answer.status, headers: answer.headers)
  end
end
```

- `given.content` is the type that the client wrote, or `""`, and `given.octets` the bytes, unchecked and still compressed.
- All of it is in memory, up to `body_bytes` of the app.
- Pages of other sites are refused with a 403 unless their origin is in `cors:`.
- To pass a request on, use `request.path` and `request.raw_query`, which are as the client wrote them.

## Forms and files

```elixir
@Neko.post("/photos", status: 201)
pub fn add(
  @Neko.form title: String,
  @Neko.file(max_bytes: 5000000, types: ["image/jpeg", "image/png"]) photo: Upload,
  @Neko.depends(Photos.folder) folder: String
) :: {:ok, Photo} | {:error, :conflict} do
  case Upload.keep(photo, folder <> "/7.jpg") do
    {:ok, _} -> {:ok, %Photo{id: 7, title: title}}
    {:error, _} -> {:error, :conflict}
  end
end
```

`Upload` is in the standard library: `from std.form import { Upload }`.

- An empty field counts as left out if it may be. `[Upload]` takes up to `max_files`, 10 by default.
- A file is written to `upload_folder` while it arrives, and deleted when the request ends. `Upload.keep` moves it to a name of
  yours, on the same disk.
- `max_bytes` is for each file, 10 MiB by default. All the texts together have `body_bytes`.
- `types` checks the declared type. Content is checked only for PNG, JPEG, GIF and WebP. `"image/*"` also lets SVG in, which may
  contain a script.
- `photo.filename` and `photo.content_type` come from the client: never use them as a path.
- Too large is a 413, another type a 415, and a missing field a 422.
- Only pages of the same host, or of an origin in `cors:`, may send a form.

## What a route returns

| The route gives | The client gets |
|---|---|
| any type with an `Encode` | JSON, with the `status:` of the annotation or 200 |
| `:ok` | a 204 without a body |
| `{:ok, value} \| {:error, reason}` | the value, or an [error](#errors) |
| `%Text{text: "hello"}` | `text/plain` |
| `%Media{content: "image/svg+xml", octets: ...}` | bytes of that type |
| `%Download{folder: "reports", path: name}` | a file, with ranges |
| `%Redirect{to: "/orders/7"}` | a 303 to a path of this host |
| a type with its own `Answer` | what its `Answer` says |

`Response.of` adds a status, headers or cookies that are known only when the route runs. It wins over the annotation:

```elixir
@Neko.get("/items/:id")
pub fn show(id: Int) :: Item, do: %Item{id: id, name: "Café"}

@Neko.get("/items")
pub fn list() :: Response([Item]) do
  Response.of([%Item{id: 7, name: "Café"}], headers: [{"x-total", "1"}])
end

@Neko.post("/items", status: 201, headers: [{"x-shop", "7"}])
pub fn create(@Neko.query name: String) :: {:ok, Response(Item)} | {:error, :conflict} do
  case name do
    "" -> {:error, :conflict}
    "Café" -> {:ok, Response.of(%Item{id: 7, name: name}, status: 200)}
    _ -> {:ok, Response.of(%Item{id: 8, name: name})}
  end
end
```

The other types work alone or inside a `Response`:

```elixir
@Neko.get("/hello")
pub fn hello() :: Text, do: %Text{text: "hello"}

@Neko.get("/dot")
pub fn dot() :: Media, do: %Media{content: "image/svg+xml", octets: Binary.from_string("<svg/>")}

@Neko.get("/reports/:name")
pub fn report(name: String) :: Response(Download) do
  Response.of(%Download{folder: "reports", path: name}, headers: [{"content-disposition", "attachment"}])
end

@Neko.post("/orders")
pub fn order() :: Redirect, do: %Redirect{to: "/orders/7"}

@Neko.get("/source")
pub fn source() :: Redirect, do: Redirect.outside("https://example.com/source")
```

- A `Download` never leaves its folder. A missing or hidden file is a 404.
- A `Redirect` to another host is a 500. Use `Redirect.outside` for an address that you wrote yourself.

For HTML, give a type an `Answer` of `std.net.http`:

```elixir
mod Page do
  pub struct html: String
end

impl Answer, for: Page do
  fn kind(type self), do: %Kind{content: "text/html; charset=utf-8"}

  fn given(value), do: %Given{body: {:octets, Binary.from_string(value.html)}}
end
```

Neko escapes nothing. Put text from others into HTML only through a function such as this one:

```elixir
fn escaped(text: String) :: String do
  let signs = [{"&", "&amp;"}, {"<", "&lt;"}, {">", "&gt;"}, {"\"", "&quot;"}, {"'", "&#39;"}]

  List.reduce(signs, text, fn one, done ->
    let {sign, written} = one

    String.replace(done, sign, written)
  end)
end
```

## Errors

A route returns `{:error, reason}`. `:not_found`, `:unauthorized`, `:forbidden`, `:conflict`, `:gone` and `:too_many` have a status
already. For others, one function gives it:

```elixir
pub type Reason = :not_found | :unauthorized | :out_of_stock

@Neko.on_error
pub fn status(reason: Reason) :: Int do
  case reason do
    :not_found -> 404
    :unauthorized -> 401
    :out_of_stock -> 409
  end
end
```

A reason without an answer does not compile. The client gets `{"error":"out_of_stock"}`. It never gets the value of a reason, and from
500 on not even its name.

The same function can write the whole body:

```elixir
  @Neko.on_error
  pub fn refused(reason: :closed | {:over_limit, Fault.Usage}) :: Response(Fault) do
    case reason do
      :closed ->
        Response.of(%Fault{error: "the shop is closed", code: "SHOP01"}, status: 409)

      {:over_limit, usage} ->
        Response.of(%Fault{error: "that is over your limit", code: "SHOP02", usage: usage}, status: 422)
    end
  end
```

`@Neko.on_problem` does it for the errors that Neko finds, such as a 404 or a 422:

```elixir
  @Neko.on_problem
  pub fn found(problem: Problem) :: Fault do
    %Fault{error: String.replace(problem.error, "_", " "), code: "HTTP#{problem.status}"}
  end
```

| `Problem`, of `neko.routing` | |
|---|---|
| `status`, `error` | 404 and `"not_found"`, 422 and `"invalid"`, and so on |
| `fields` | for a 422 or a 415: the `place`, `path` and `message` of each |
| `route` | `"/orders/:order"`, or `""` when no route was found |
| `retry_after_s` | for a 429 |

A route that breaks, or calls `raise`, gives a 500, or a 503 for a time limit. The reason and the place go to the log. For
another answer:

```elixir
  @Neko.on_exception
  pub fn broke(reason: Raised.Reason, _: String) :: Response(Trouble)? do
    case reason do
      :database_away -> Response.of(%Trouble{error: "unavailable"}, status: 503, headers: [{"retry-after", "2"}])
      _ -> nil
    end
  end
```

nil keeps the answer of Neko. `detail` may hold personal data, so do not send it. Each of these functions has 2 seconds.

## Cookies

```elixir
@Neko.post("/theme/dark")
pub fn darken() :: Response(:ok) do
  Response.with_cookie(Response.of(:ok), "__Host-theme", "dark", max_age_s: 31536000)
end

@Neko.get("/theme")
pub fn theme(@Neko.cookie("__Host-theme") name: String = "light") :: String, do: name

@Neko.delete("/theme")
pub fn forget() :: Response(:ok), do: Response.without_cookie(Response.of(:ok), "__Host-theme")
```

Cookies are closed by default:

| Default | To change it |
|---|---|
| sent only over HTTPS | cannot be changed; most browsers allow `http://localhost` |
| hidden from scripts | `script_may_read: true` |
| not sent with posts from other sites | `same_site: :none`, or `:strict` for more |
| this host only, all paths | `domain: "example.com"`, `path: "/shop"` |
| until the browser closes | `max_age_s: 86400` |

An invalid cookie gives a 500, and the log says why. `without_cookie` needs the same `path:` and `domain:` that set it.

### Signed cookies

```elixir
@Neko.app(routers: [Carts], cookie_keys: Keys.cookies)
mod CartShop do
end

mod Keys do
  # COOKIE_KEYS has keys separated by commas. Make each with: openssl rand -base64 32
  pub fn cookies() :: {:ok, [String]} | {:error, String} do
    case Process.env("COOKIE_KEYS") do
      nil -> {:error, "COOKIE_KEYS is not set"}
      text -> {:ok, String.split(text, ",")}
    end
  end
end
```

```elixir
@Neko.post("/cart")
pub fn fill(@Neko.body cart: Cart) :: Response(:ok) do
  Response.with_signed_cookie(Response.of(:ok), "__Host-cart", cart, max_age_s: 3600)
end

@Neko.get("/cart")
pub fn show(@Neko.signed_cookie("__Host-cart") cart: Cart?) :: [String] do
  if (cart == nil), do: [], else: cart.items
end
```

- The client can read the value, but not change it. A changed or expired one counts as missing.
- It lasts one day unless `max_age_s:` says otherwise, and cannot be revoked. For logins use a session.
- Keys have at least 32 bytes. The first one signs and all are accepted, so a new key goes in front of the old one.

## Headers and caches

```elixir
@Neko.get("/prices", cache_s: 60, cache_public: true)
pub fn prices() :: [Price], do: [%Price{name: "coffee", cents: 450}]

@Neko.get("/prices/mine", cache_s: 60)
pub fn mine(@Neko.depends(Session.current) session: Session) :: [Price], do: offers(session)
```

| Written | `cache-control` |
|---|---|
| nothing | none |
| `cache_s: 60` | `private, max-age=60` |
| `cache_s: 60, cache_public: true` | `public, max-age=60` |
| `cache_s: 0` | `no-store` |

- Only good answers are cached. `vary` names the headers that the route reads.
- `cache_public: true` is refused if the route reads a cookie, a credential or the client address. Neko cannot see what a
  middleware reads.

`headers:` sets fixed headers on the app, a router or a route. The closest one wins, and the ones of the app are on every answer:

```elixir
@Neko.app(routers: [Prices], headers: [{"x-frame-options", "DENY"}, {"x-content-type-options", "nosniff"}])
```

## Gzip and ETag

```elixir
@Neko.app(routers: [Users], compress: true)

@Neko.get("/session", compress: false)
```

Text of 1 KiB or more is compressed for clients that accept it. A page that shows a secret next to text chosen by others leaks it
by its size (BREACH), so turn it off there.

```elixir
@Neko.app(routers: [Users], etag: true)

@Neko.get("/leap", etag: true)
```

A GET then has an `ETag` made from its body, and a 304 when it did not change. The function still runs. A tag that your route gives
is kept. Bodies over 1 MiB, errors and streams have none.

## An answer in parts

```elixir
@Neko.stream("/all.csv", type: "text/csv")
pub fn all(
  @Neko.depends(Session.current) _session: Session,
  @Neko.depends(Database.traced) db: Zypg,
  @Neko.query least: Int = 1,
  @Neko.output out: Output
) :: Output do
  let head = Output.write(out, "owner,item,count\r\n")

  Database.done(Zypg.query_fold(db, Order, %AllOrders{least: least}, head, fn order, out ->
    Output.write(out, line(order))
  end))
end
```

- `Output.write` takes text and `Output.write_bytes` bytes. Each returns the next `Output`, and the function returns the last.
- Parts go out every 16 KiB and at the end, or at `Output.flush(out)`. Writing waits for a slow client.
- The function may refuse with `{:error, reason}` until the first part goes out. A failure after that cuts the answer, so the
  client sees that it is incomplete.
- `run_ms` is for each part. Values of `once: :request` close after the last one.
- `compress: true` in the annotation uses gzip, with 430 KB for each open answer.

## Server-sent events

```elixir
mod Orders do
  pub type Change = :paid | {:sent, String}
  derive Encode

  @Neko.events("/orders/:id/changes")
  pub fn changes(
    id: Int,
    @Neko.depends(Board.current) board: Pid(Board.Message),
    @Neko.channel page: Pid(Change)
  ) :: :ok | {:error, :not_found} do
    send board, {:follow, id, page}
    :ok
  end
end
```

```js
new EventSource("/orders/7/changes").onmessage = (e) => show(JSON.parse(e.data));
```

The function runs once, when the page connects, and hands the address of the page to a process of yours, here `Board`. Whatever
is sent to that address goes to the page as JSON.

- `Processes.monitor(page, ...)` tells you when the page leaves.
- With `Pid(Event(Change))` each event has an `id` and a `name`. After a reconnection, `@Neko.header("last-event-id") last: Int?` has the
  last id.
- Values of `once: :request` close when the function ends, not when the page leaves.
- An `EventSource` sends cookies, but no `Authorization`.

## WebSockets

```elixir
# What the page says.
mod Asked do
  pub struct
    @Neko.rule(min_length: 1, max_length: 1000)
    words: String
  derive Encode, Decode
end

# What the server says.
mod News do
  pub struct
    who: String,
    words: String
  derive Encode
end

mod Chat do
  pub type Message = {:socket, Socket.Event(Asked)} | {:told, News}

  @Neko.socket("/chat/:room")
  pub fn talk(
    room: String,
    @Neko.depends(Session.current) who: Session,
    @Neko.connection(as: :socket) socket: Socket(Asked, News)
  ) :: :ok receives Message do
    receive do
      {:socket, {:said, asked}} ->
        Room.tell(room, %News{who: copy who.name, words: asked.words})
        talk(room, who, socket)

      {:told, news} ->
        Socket.say(socket, news)
        talk(room, who, socket)

      {:socket, :closed} -> :ok
    end
  end
end
```

```js
const socket = new WebSocket("wss://example.com/chat/kitchen");
socket.onmessage = (e) => show(JSON.parse(e.data));
socket.onopen = () => socket.send(JSON.stringify({ words: "hi" }));
```

`Socket(Asked, News)` has the type that the page sends and the one that the server sends. The function runs in the process of
that client and receives both the page, under the name in `as:`, and your own messages.

- It closes when the function ends, or with `Socket.close(socket, code: 4000, reason: "...")`.
- A message that does not fit closes it with 1007, and the function gets `:closed`.
- Dependencies may refuse before it opens. The function itself cannot.
- Only pages of the same host, or of an origin in `cors:`, may open it. Browsers send cookies with it, but no `Authorization`.
- Values of `once: :request` live as long as the socket. Depend on a pool, not on a connection.
- `Socket.say` does not wait. A client with 1 MiB unread is closed with 1008.
- A message over `message_bytes`, 1 MiB by default, closes it with 1009.

With `Binary` as the first type it receives bytes, and `Socket.say_octets` sends them. `protocols:` lists subprotocols, the best first:

```elixir
@Neko.socket("/echo", protocols: ["sound.v2", "sound.v1"])
pub fn echo(
  @Neko.connection(as: :sound) socket: Socket(Binary, Heard)
) :: :ok receives {:sound, Socket.Event(Binary)} do
  receive do
    {:sound, {:said, sound}} ->
      Socket.say_octets(socket, sound)
      Socket.say(socket, %Heard{bytes: Binary.size(sound), by: Socket.subprotocol(socket)})
      echo(socket)

    {:sound, :closed} -> :ok
  end
end
```

To pass data through without decoding it, use `Socket.Raw`, and `Socket.push_octets`, which waits for room:

```elixir
@Neko.socket("/tunnel")
pub fn tunnel(
  @Neko.connection(as: :page) socket: Socket(Socket.Raw, String)
) :: :ok receives {:page, Socket.Event(Socket.Raw)} do
  receive do
    {:page, {:said, said}} ->
      case Socket.push_octets(socket, said.octets, within_ms: 10000) do
        {:ok, _} -> tunnel(socket)
        {:error, :slow} -> Socket.close(socket, code: 4000, reason: "too slow")
        {:error, :closed} -> :ok
      end

    {:page, :closed} -> :ok
  end
end
```

After `:slow` nothing was sent and the socket is still open. `within_ms: -1` waits without a limit.

## Static files

```elixir
@Neko.app(title: "Site", routers: [Main], folders: [{"/assets", "public"}], docs: false)
```

`public/site.css` is then at `/assets/site.css`, for everybody. The folder is relative to where the program starts. On a router,
its prefix and middlewares apply:

```elixir
@Neko.router(prefix: "/admin", middleware: [Staff.only], folders: [{"/reports", "reports"}])
```

- Files have `ETag`, `Last-Modified` and ranges. A path that ends in `/` gives the `index.html` of that folder.
- Names that start with a point, links that lead out of the folder, and anything that is not a file are a 404.
- The app refuses a folder that is missing, that contains its own source or program, or that has the key of its certificate.
- `listed: ["/assets"]` shows the file names of a folder without an `index.html`.

## Shared values and transactions

A function with `@Neko.provides` makes a value for the routes that ask for it:

```elixir
mod Database do
  @Neko.provides(once: :app, close: Store.close)
  pub fn pool() :: Store, do: Store.pool(Tables.sample())

  @Neko.provides(once: :request, ended: Database.finished)
  pub fn transaction(@Neko.depends(Database.pool) pool: Store) :: Store, do: Store.begin(pool)

  # Commits only when the answer is good.
  pub fn finished(db: Store, how: Neko.Ending) :: :ok | {:error, String} do
    case how do
      {:answered, status} when status < 400 -> Store.commit(db)
      _ -> Store.rollback(db)
    end
  end
end
```

```elixir
@Neko.post("/", status: 201)
pub fn create(@Neko.body user: CreateUser, @Neko.depends(Database.transaction) db: Store) :: User do
  let tables = Store.read(db)
  let created = %User{id: List.length(tables.users) + 7, name: user.name}

  Store.write(db, %Tables{tables | users: tables.users ++ [created]})
  created
end
```

- `once: :app` is made before the port opens, and closed after the last request.
- `once: :request` is made at most once in each request.
- `close:` names a function that closes the value. `ended:` names one that also hears how the route ended.
- The answer goes out after the values are closed. An `{:error, why}` from closing turns a good answer into a 500.
- Returning `{:error, reason}` instead of a value refuses the request, and the route does not run.

| `Neko.Ending` | |
|---|---|
| `{:answered, status}` | a value, or an error that Neko found |
| `{:refused, status, name}` | the route returned an error |
| `{:cut, :too_slow}` | it was over `run_ms` |
| `{:cut, :client_left}` | nobody waits for a stream or a socket any more |
| `{:cut, :server_stopped}` | the server stopped |
| `{:died, reason}` | it broke |

Each value has a small process of its own, so it is closed even if the route is killed.

## Sessions and passwords

Your program decides who enters, and Neko keeps the session:

```elixir
# Ends after 30 minutes of silence, or 8 hours.
@Neko.provides(once: :app, close: Sessions.close)
pub fn sessions() :: Sessions(MemorySessions), do: Sessions.in_memory(silent_s: 1800, age_s: 28800)

@Neko.provides(once: :app, close: Passwords.close)
pub fn passwords() :: Passwords, do: Passwords.open(at_once: 2)

# Who is logged in.
@Neko.provides(once: :request)
pub fn person(
  @Neko.cookie("__Host-session") token: String?,
  @Neko.depends(Logins.sessions) sessions: Sessions(MemorySessions)
) :: {:ok, Int} | {:error, :unauthorized | :sessions_away} do
  Sessions.find(sessions, token, Int)
end

@Neko.post("/login", limit: {20, :minute})
pub fn login(
  @Neko.body given: Login,
  @Neko.cookie("__Host-session") before: String?,
  @Neko.depends(Logins.passwords) passwords: Passwords,
  @Neko.depends(Logins.sessions) sessions: Sessions(MemorySessions)
) :: {:ok, Response(:ok)} | {:error, :wrong_login | :sessions_away} do
  let person = People.named(given.name)
  let stored = if (person == nil), do: nil, else: person.password
  let right = Passwords.right?(passwords, given.password, stored)

  if (person != nil and right) do
    with {:ok, token} <- Sessions.start(sessions, person.id, instead_of: before) do
      {:ok, Response.with_cookie(Response.of(:ok), "__Host-session", token, max_age_s: 28800)}
    end
  else
    {:error, :wrong_login}
  end
end

@Neko.get("/me")
pub fn me(@Neko.depends(Logins.person) id: Int) :: Int, do: id

@Neko.post("/logout")
pub fn logout(
  @Neko.cookie("__Host-session") token: String?,
  @Neko.depends(Logins.sessions) sessions: Sessions(MemorySessions)
) :: {:ok, Response(:ok)} | {:error, :sessions_away} do
  case Sessions.stop(sessions, token) do
    :ok -> {:ok, Response.without_cookie(Response.of(:ok), "__Host-session")}
    {:error, why} -> {:error, why}
  end
end
```

A route for logged-in users asks for `@Neko.depends(Logins.person)`.

- The cookie has a random token of 256 bits, new at each login. The store has only its SHA-256.
- A session ends `silent_s` after its last request, and `age_s` after the login.
- `Sessions.stop` ends one, and `Sessions.stop_all(sessions, id)` all of a person, as after a new password.
- `:sessions_away` means that the store did not answer. The session may still exist.
- Sessions in memory end with the program. For a database write a `SessionStore` and use `Sessions.in_store`.
  `examples/shop_postgres` has one.

| Passwords | |
|---|---|
| `Passwords.hashed(passwords, given)` | the text to store, made with scrypt |
| `Passwords.right?(passwords, given, stored)` | whether it matches. Give nil for an unknown user, so that it takes the same time |
| `Passwords.old?(stored)` | whether to hash it again after a good login |

Each hash takes 16 MiB, and `at_once` limits how many run together. Answer the same for a wrong name and a wrong password.

## Middlewares

A middleware gets the request and `next`, which is everything inside it:

```elixir
pub fn logged(request: Request, next: Middleware.Next) :: Response.Raw do
  let response = next(request)

  print("#{request.method} #{request.path} #{response.status}")
  response
end
```

```elixir
pub fn closed(_request: Request, _next: Middleware.Next) :: Response.Raw do
  Response.raw(Response.of(%Text{text: "closed until Monday"}, status: 503))
end
```

It can also read the body, and the route still gets it:

```elixir
pub fn measured(request: Request, next: Middleware.Next) :: Response.Raw do
  case Middleware.body(next) do
    {:ok, bytes} -> Response.with_header(next(request), "x-size", "#{Binary.size(bytes)}")
    # The body was too large, or incomplete.
    {:error, refused} -> refused
  end
end
```

They go on the app, a router or a route, from the outside to the inside:

```elixir
@Neko.app(routers: [Users, Reports], middleware: [RequestLog.logged])

@Neko.router(prefix: "/reports", middleware: [RequestLog.logged])

@Neko.get("/year", middleware: [RequestLog.logged])
```

- `next` gives what the client would get, also the 500 of a route that broke. Middlewares of the app also see 404s and malformed
  requests.
- Calling `next` twice runs the route twice. Changing the path or the method leads to another route.
- One that breaks gives a 500, and one that is too slow a 503.
- `App.middleware(app, &logged/2)` adds one to an open app.

## Rate limits

```elixir
@Neko.app(routers: [Api], limit: {600, :minute})

@Neko.post("/login", limit: {20, :minute})
```

A client may use all its requests at once, and gets them back one by one. Over the limit it gets a 429 with `Retry-After`. Limits of
the app, the router and the route all apply.

A client is an address, or an IPv6 /64. Behind a proxy this needs [`proxy:`](#behind-a-proxy). For another key:

```elixir
@Neko.router(prefix: "/api", limit: {100, :minute}, limit_by: Api.account)
mod Api do
  # A known key, or else the address.
  pub fn account(request: Request) :: String? do
    let key = Request.find(request.headers, "x-key")

    if (key != nil and known?(key)), do: copy key, else: Limiter.client(request.client)
  end
```

Never use a key that the client can invent. nil does not count the request. Counts are kept in 1 MiB for each limit, are not shared
between servers, and in rare cases a full table refuses a client early.

The same limiter works inside a route:

```elixir
@Neko.provides(once: :app, close: Limiter.close)
pub fn tries() :: Limiter, do: Limiter.open(10, :minute)
```

`Limiter.passes?(tries, given.name)` takes one request and says whether it was allowed.

## CORS

```elixir
@Neko.app(routers: [Users], cors: ["https://shop.example.com", "http://localhost:5173"])
```

Methods and headers of the routes are known already. Preflight requests run none of your code.

| Option | |
|---|---|
| `cors: ["*"]` | any page may read; not with `cors_credentials` |
| `cors_from: Settings.origins` | a function that gives more origins when the app opens |
| `cors_credentials: true` | pages may send cookies |
| `cors_headers: ["x-api-key"]` | headers that only a middleware reads |
| `cors_exposes: ["x-total"]` | answer headers that pages may read |

CORS protects the users of a browser, not the API: any other program can still call it.

## Hidden fields

```elixir
mod Login do
  pub struct
    name: String,
    hidden password: String
  derive Encode, Decode
end
```

A `hidden` field can be in a request but never in an answer: the app does not open if a route would show one. The documents mark it
as `writeOnly`, and errors never repeat its value.

## OpenAPI documents

Every app has `GET /openapi.json`, an OpenAPI 3.1 document, and `GET /docs`, a page to try the routes. `docs: false` removes both.

- They come from the types, rules, defaults and reasons of your routes.
- **The comment right above a route, parameter, model or field is its description**, and everybody who reads the document sees it.
- Defaults of credentials and cookies, and of names such as `x-api-key` or `token`, are not shown.

A model can have an example, or several with names. The compiler checks them:

```elixir
mod CreateUser do
  @Neko.example(%{name: "Ana", age: 30})
  pub struct @Neko.rule(min_length: 2, max_length: 80)
    name: String,
    # In years.
    @Neko.rule(min: 0, max: 150)
    age: Int = 18
  derive Encode, Decode
end
```

```elixir
mod Usage do
  @Neko.example(named: [{"over", %{used: 9, most: 8}}, {"far over", %{used: 900, most: 8}}])
  pub struct
    used: Int,
    most: Int
  derive Encode
end
```

When a reason carries a model, its examples also go through `@Neko.on_error` when the app opens, to show the status of each.

## Deployment

`zysu build --profile release` makes one program in `build/bin`. Run it on a system like the one that built it: on Linux, with the same
glibc or a newer one. Folders of `folders:` go beside it.

With systemd, in `/etc/systemd/system/site.service`:

```ini
[Unit]
After=network.target

[Service]
ExecStart=/srv/site/site
WorkingDirectory=/srv/site
Environment=PORT=8080
DynamicUser=yes
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

In a container the program must listen on `0.0.0.0`, and a form with files needs a writable `upload_folder`. Keep secrets in
environment variables, and read them with `Process.env`.

By default a body has at most 1 MiB and a route 30 seconds. `body_bytes:` and `run_ms:` of `@Neko.app` change that.

## HTTPS and HTTP/3

Without a certificate the server speaks HTTP/1.1 and HTTP/2. With one it speaks HTTPS, and HTTP/3 on the same port over UDP:

```elixir
Neko.run(Main, port: 443, certificate: Neko.certificate("cert.pem", "key.pem"), redirect_port: 80)
```

`redirect_port` only redirects to HTTPS. To read renewed files without a restart, here every hour:

```elixir
Neko.certificate("cert.pem", "key.pem", every_s: 3600)
```

A bad file changes nothing and is logged. `hsts_days: 1` in `@Neko.app` makes browsers use only HTTPS for that long. It cannot be
undone quickly, so start with 1.

## Behind a proxy

Let only the proxy in, and say whose headers to believe:

```elixir
Neko.run(Main, address: "127.0.0.1", port: 8080, proxy: ["127.0.0.1"])
```

`request.client`, `scheme` and `host` are then the ones of the real client. Nobody else is believed. `proxy:` also takes networks, such as
`"10.0.0.0/8"`, and `proxy_header: :forwarded` reads `Forwarded` instead of the `X-Forwarded-*` headers.

For Caddy this is enough:

```caddyfile
example.com {
    reverse_proxy 127.0.0.1:8080
}
```

nginx needs more, inside its `server`:

```nginx
client_max_body_size 25m;    # a little more than the largest form

location / {
    proxy_pass http://127.0.0.1:8080;
    proxy_http_version 1.1;
    proxy_set_header Host $host;    # on another port than 443: $host:$server_port
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection $http_connection;
    proxy_set_header X-Forwarded-For $remote_addr;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_set_header X-Forwarded-Host $host;
}
```

Without these lines large forms are refused, WebSockets do not open, and a client could write its own `X-Forwarded-*` headers.

## Several apps in one program

```elixir
@Neko.side("staff", title: "Staff", routers: [StaffRoutes])
mod StaffSide do
end

@Neko.app(title: "Shop", routers: [ShopRoutes], beside: [StaffSide])
mod Shop do
  pub fn main(args: [String]) :: :ok do
    let staff = case args do
      [address] -> [Neko.beside("staff", 8090, address: address)]
      _ -> []
    end

    Neko.run(Shop, port: 8080, beside: staff)
  end
end
```

- Each side has its own port, routes, limits, middlewares and documents. Values of `once: :app` are shared.
- `@Neko.on_error`, `@Neko.on_problem` and `@Neko.on_exception` of the main app answer for all.
- All ports open, or none. They stop together.
- `Neko.beside` takes `address:`, `proxy:` and `proxy_header:`. Sides do not use the certificate.
- In a test, `Neko.side(app, "staff")` gives the side of an open app.

## Shutdown

On SIGTERM or SIGINT, `Neko.run` stops accepting connections, gives running requests up to `stop_ms`, 8 seconds by default, cuts the
rest, closes the values of the app and returns. A second signal exits at once.

If you raise `stop_ms`, raise the limit of who sends the signal too, such as `docker stop --timeout`. `stop_ms: 0` leaves the signals to
the system.

## Logs

Neko writes to `Log` of `std.io`, which your program can use too. By default it goes to the standard error. To send it elsewhere:

```elixir
Log.configure(least: :warning, place: &Telling.told/2)
```

`:info` is the start and the end, `:warning` what may be wrong, and `:error` what was lost or gave a 500.

## Traces

With the library [otel](https://github.com/zysu-lang/otel), each request has a span, sent to any OpenTelemetry collector:

```elixir
from otel import { Otel, Sample, Span }
```

```elixir
  pub fn main(args: [String]) :: :ok do
    case Otel.open(%Otel.Settings{service: "shop", records: Sample.share(10)}) do
      {:ok, otel} ->
        Neko.run(Measured, port: 8080, trace: otel.tracer)
        let report = Otel.close(otel, 200)

        Log.info("#{report.sent} spans were sent, and #{report.lost} were lost")

      {:error, why} -> Log.error(why)
    end
  end
```

The span has the route, the method, the status and the time. It never has the address, the query or a header. A route can add
parts to it:

```elixir
  @Neko.get("/:id")
  pub fn show(id: Int, @Neko.span span: Span) :: Int do
    let mine = Span.child(span, "look for the price")
    let cents = id * 100

    Span.finish(mine)
    cents
  end
```

Without `trace:` the span does nothing, so routes need not check. With Zypg, this puts every question under the request:

```elixir
@Neko.provides(once: :request)
pub fn traced(@Neko.depends(Database.pool) pool: Zypg, @Neko.span span: Span) :: Zypg, do: Zypg.traced(pool, span)
```

For work that belongs to no request, ask for a `Background` and give it to the process that does the work:

```elixir
  @Neko.provides(once: :app, close: Postman.close)
  pub fn open(@Neko.depends(Background.open) work: Background) :: Postman do
    let box: Pid(Message) = spawn fn -> waiting(work) end

    %Postman{box: box}
  end

  fn delivered(work: Background, letter: String) :: :ok do
    case Background.tracer(work) do
      nil ->
        sent(letter)

      tracer ->
        let span = Span.begin(tracer, "deliver a letter", kind: :consumer)

        Span.within(span, fn -> sent(letter) end)
        Span.finish(span)
    end
  end
```

Never call `Background.tracer` inside the function that opens the app: it waits until the app is open. It is nil without `trace:`.

`trace_from: :proxy` or `:anybody` continues the trace in the `traceparent` header. By default it is ignored, because anybody can write
it.

## Request logs

With `watch:`, each request is a log line, and optionally its bodies too:

```elixir
from neko.watching import { Bodies }
```

```elixir
    case Otel.open(%Otel.Settings{service: "shop", records: Sample.share(10), logs: :sent, key: key}) do
      {:ok, otel} ->
        Neko.run(Watched, port: 8080, trace: otel.tracer, watch: Neko.watch(bodies: Bodies.recorded()))
```

It needs `logs:` in the settings of otel: `:sent` to the collector, or `:printed` as JSON on the standard error. `bodies:` takes
`Bodies.recorded()`, `Bodies.errors()`, `Bodies.share(1)`, `Bodies.all()`, or a function of yours. `bodies: false` on a route or a router
never logs them.

A body is rebuilt from the types of the route, and hides what may be private:

```elixir
  pub struct Person do
    nick: String
    hidden password: String
    @seen(:personal)
    email: String
    @seen(:shown)
    postal_code: String
    derive Encode, Decode
  end
```

| The field | In the log |
|---|---|
| `hidden`, or `@seen(:secret)` | `#hidden` |
| `@seen(:personal)` | a code that is always the same for the same value and `key:` |
| `@seen(:shown)` | the value |
| not marked, with a name such as `token`, `password` or `key` | `#hidden` |
| not marked, with a name such as `name`, `email` or `ip` | a code, as for `:personal` |
| not marked, with any other name | the value, or `#text` with `unmarked: :hidden` in the settings of otel |
| not in the type | `#unknown` |

**Free text may hold anything.** Use `unmarked: :hidden` to hide every text that you did not mark as shown. Nothing protects a value
inside a sentence, as in `Log.error("no answer for #{email}")`.

- `Neko.watch(headers: ["user-agent"])` adds request headers, `body_bytes:` limits each body, and `id_header: "x-request-id"` puts the
  trace number in each answer.
- A route that breaks is an event, `process.broke`, without the text given to `raise`.

A health check can stay silent while it is fine:

```elixir
  @Neko.get("/healthz", quiet_ms: 500)
  pub fn healthy() :: Text, do: %Text{text: "ok"}
```

A good answer within that time leaves no span and no line. An error, a slow answer or a broken route leaves everything.

To mark everything that belongs to a request with who sent it:

```elixir
  @Neko.provides(once: :request)
  pub fn person(
    @Neko.cookie("session") session: String?,
    @Neko.span span: Span
  ) :: {:ok, Int} | {:error, :unauthorized} do
    if (session == nil) do
      {:error, :unauthorized}
    else
      Span.mark(span, "session.id", Masked.text("a key of the program", session))
      Span.mark(span, "user.id", 7)
      {:ok, 7}
    end
  end
```

Never mark a request with a token or a cookie: `Masked.text` makes a code from it.

## Tests

```elixir
case Neko.open(Main) do
  {:ok, app} ->
    print("#{TestClient.request(app, "GET", "/admin/users/7").status}")    # 200, without a port
    TestClient.close(app)

  {:error, why} ->
    print(why)
end
```

```elixir
@Neko.app(from: Main, replace: [{Database.pool, ShopTest.pool}])
mod ShopTest do
  @Neko.provides(once: :app, close: Store.close)
  pub fn pool() :: Store do
    let users = [%User{id: 7, name: "Eva"}]

    Store.pool(%Tables{users: users, stock: Map.from_pairs([{"pen", 3}])})
  end
```

`replace:` puts one function in place of another that gives the same type and lives as long.

| To test | |
|---|---|
| a route | `TestClient.request(app, "GET", "/users/7")` |
| a form | `TestClient.submit(app, "/photos", [{:text, "title", "Cat"}, {:file, "photo", "cat.png", "image/png", octets}])` |
| events | `TestClient.listen(app, "/orders/7/changes", count: 2)` |
| a socket | `TestClient.talk(app, "/chat/kitchen", ["{\"words\":\"hi\"}"], count: 1)` |

A route is also a plain function, so a test may call it directly.
