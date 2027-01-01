# Changelog

## 0.4.2

- The first public version. Only comments and documents changed since 0.4.1.

## 0.4.1

- `@Neko.get("/healthz", quiet_ms: 500)`: a good answer within that time leaves no trace and no log line.

## 0.4.0

Needs zysu 0.5.5 and otel 0.3. Use it with Zypg 0.4, which shares that otel.

- `@Neko.side`: several apps in one program, each on its own port.
- `@Neko.on_error` can write the whole body of an error, and `@Neko.on_problem` the ones that Neko finds.
- `watch:` logs each request, and optionally its bodies with the secrets hidden.
- `Background` traces work that belongs to no request.
- A verb after a name in a path: `/orders/:order:cancel`.
- A `Media` as `@Neko.body` takes any body. `unknown: :refused` rejects unknown fields.
- `Socket.Raw` and `Socket.push_octets`, for a socket that passes data on.
- Several named examples for a model.
- `cors_from:` and `Request.route`.

Changed:

- The `headers:` of the app go on every answer, also on malformed requests.
- A body of `null` counts as no body for a parameter of a type `T?`.
- The `ended:` of a socket gets `{:cut, :server_stopped}` at shutdown.
- `@Neko.on_error` and `@Neko.on_problem` also run when the app opens, for the documents.
