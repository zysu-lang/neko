# Neko

Neko is an experimental web framework for [zysu](https://github.com/zysu-lang/zysu). A route is
a plain function: its parameters say where each value comes from, and what it returns is
the answer.

It is a personal project, made for fun and entirely vibecoded: AI models wrote the code,
and one person directed the work.

> **Neko is not ready for production.** Names change between versions, and neither Neko nor
> the network code of zysu below it has had a security audit.

```elixir
from neko import { Neko }

@Neko.app(title: "Hello", routers: [Main])
mod Main do
  @Neko.get("/hello/:name")
  pub fn hello(name: String, @Neko.query loud: Bool = false) :: String do
    if (loud), do: "HELLO, #{String.upper(name)}!", else: "Hello, #{name}!"
  end

  pub fn main(args: [String]) :: :ok, do: Neko.run(Main, port: 8080)
end
```

## Install

You need zysu 0.5.5 or later, on macOS with Apple Silicon or Linux x86-64 with glibc. In a
new folder:

    printf '[project]\nname = "hello"\n' > zysu.toml
    mkdir src
    zysu add neko

Save the program above as `src/main.sz`, and start it with `zysu run`. In another terminal:

    curl 'localhost:8080/hello/Ana?loud=true'     # "HELLO, ANA!"
    curl 'localhost:8080/hello/Ana?loud=maybe'    # 422: loud is not a Bool

http://localhost:8080/docs has a page where each route can be tried. Without `address:` the
whole network can reach the program; `address: "127.0.0.1"` keeps it on this machine.

## What it is

- **Typed from end to end.** Paths, queries, headers, cookies, forms and JSON bodies are read
  into zysu types. A value that does not fit is an error that names the field, and the
  function never runs.
- **Errors as values.** A route returns `{:error, reason}`. Each reason needs a status, or
  the program does not compile.
- **OpenAPI 3.1 documents**, made from the same functions, with a page to try them.
- **Values with a life**, such as a pool for the program or a transaction for one request,
  closed when the route ends, however it ends.
- **More than JSON:** files, forms with uploads, server-sent events, answers in parts and
  WebSockets.
- **HTTP/1.1 and HTTP/2**, and HTTPS with HTTP/3 when there is a certificate.
- **The usual pieces:** middlewares, rate limits, CORS, gzip, ETag, signed cookies, login
  sessions, password hashing, and traces and logs through
  [otel](https://github.com/zysu-lang/otel).

## What it is not

- **A production tool.** Expect breaking changes and undiscovered bugs.
- **Audited software.** Do not trust it with data that matters.
- **A full stack.** It has no templates and no ORM, and it does not escape HTML for you. For
  PostgreSQL there is [Zypg](https://github.com/zysu-lang/zypg).
- **A supported product.** There is no roadmap, and no commitment to support or continue it.

## A larger program

Routes live in modules, and the app lists them. A route in a module that nobody lists is a
404, and `zysu build` warns about it.

```elixir
from neko import { Neko }
from std.codec import { Decode, Encode }

@Neko.router(prefix: "/items", tag: "Items")
mod Items do
  pub struct Item do
    @Neko.rule(min_length: 1, max_length: 40)
    name: String
    @Neko.rule(min: 0)
    cents: Int
    derive Encode, Decode
  end

  # A real program looks the token up in a store.
  @Neko.provides(once: :request)
  pub fn user(@Neko.credential(scheme: :bearer) token: String) :: {:ok, String} | {:error, :unauthorized} do
    if (token == "token-of-ana"), do: {:ok, "ana"}, else: {:error, :unauthorized}
  end

  # One item by its number.
  @Neko.get("/:id")
  pub fn show(id: Int) :: {:ok, Item} | {:error, :not_found} do
    if (id == 7), do: {:ok, %Item{name: "tea", cents: 250}}, else: {:error, :not_found}
  end

  # Adds an item.
  @Neko.post("/", status: 201)
  pub fn create(@Neko.body item: Item, @Neko.depends(Items.user) user: String) :: Item do
    print("#{user} added #{item.name}")
    item
  end
end

@Neko.app(title: "Shop", routers: [Items])
mod Main do
  pub fn main(args: [String]) :: :ok, do: Neko.run(Main, address: "127.0.0.1", port: 8080)
end
```

- `show` takes `id` from the path by its name. A text there is a 404.
- `create` asks for `Items.user`. Without a good token the answer is a 401, and `create`
  does not run. A body that breaks a rule is a 422 that lists every broken one.
- The comment above a route is its description in the documents.

## Where a value comes from

| Before a parameter | Its value |
|---|---|
| nothing, or `@Neko.path` | the piece of the path with its name, `:id` or `*rest` |
| `@Neko.query`, `@Neko.header`, `@Neko.cookie` | one of each, by the name of the parameter or a name given to it |
| `@Neko.signed_cookie` | a cookie that the client cannot change |
| `@Neko.credential(scheme: :bearer)` | the token of `Authorization`; `:basic`, or a key in its own header, also work |
| `@Neko.body` | the body as JSON, or as it came for a `Media` |
| `@Neko.form`, `@Neko.file` | a field or an upload of a form |
| `@Neko.depends(Module.function)` | the value of a function with `@Neko.provides` |
| `@Neko.client`, `@Neko.request`, `@Neko.span` | the address of the client, the whole request, its trace |

A parameter with a default, or of a type `T?`, may be left out.

## What a route returns

| | |
|---|---|
| a value | 200 and JSON, or the `status:` of the annotation |
| `:ok` | 204, without a body |
| `{:ok, value} \| {:error, reason}` | the value, or the status of the reason |
| `Response.of(value, status: 202)` | a status, headers or cookies known only at run time |
| `Text`, `Redirect`, `Media`, `Download` | plain text, a redirect, octets, a file |

`:not_found`, `:unauthorized`, `:forbidden`, `:conflict`, `:gone` and `:too_many` have a status
already. For your own reasons, one function with `@Neko.on_error` gives it. The client sees
the name of a reason but never its value, and from 500 on not even the name.

## Testing

An app opens without a port:

```elixir
from neko import { Neko, Response, TestClient }

@Neko.app(title: "Ping", routers: [Main])
mod Main do
  @Neko.get("/ping")
  pub fn ping() :: String, do: "pong"

  pub fn main(args: [String]) :: :ok do
    case Neko.open(Main) do
      {:ok, app} ->
        let answer = TestClient.request(app, "GET", "/ping")

        print("#{answer.status} #{Response.body_text(answer)}")
        TestClient.close(app)

      {:error, why} ->
        print(why)
    end
  end
end
```

It prints `200 "pong"`. `@Neko.app(from: Main, replace: [{Database.pool, Memory.pool}])` is the
same app with another function in place of one of its own.

## Examples

| Folder | |
|---|---|
| [`examples/hello`](examples/hello) | the first program |
| [`examples/site`](examples/site) | an HTML page, a folder with its style, and a form |
| [`examples/shop`](examples/shop) | users, orders, a token, transactions over a store in memory, and their tests |
| [`examples/shop_postgres`](examples/shop_postgres) | the shop with PostgreSQL, logins, and a CSV written in parts |
| [`examples/chat`](examples/chat) | rooms over a WebSocket, with photos |

Run each one with `zysu run` in its folder. [`GUIDE.md`](GUIDE.md) explains every
part of Neko, from cookies and WebSockets to deployment.

## Before you open it to others

- Listen on `127.0.0.1` behind a proxy such as Caddy, or give `Neko.run` a `certificate:`.
  Behind a proxy, `proxy: ["127.0.0.1"]` says whose `X-Forwarded-*` headers to believe.
- A body has at most 1 MiB and a route 30 seconds. `body_bytes:` and `run_ms:` change that.
- Pages of other origins can read nothing, and can send no forms, until `cors:` names them.
- `docs: false` closes the documents.
- Set `limit:` if strangers can reach it.

The test suites and the tools are kept apart and are not here.

## License

Apache 2.0, in [LICENSE](LICENSE).
