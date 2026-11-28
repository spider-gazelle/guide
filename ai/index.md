# Agent reference

A dense, self-contained summary of Spider-Gazelle (action-controller ~> 9.3) for AI coding agents and experienced developers. Paste it into an agent's context, or point the agent at [`/llms.txt`](https://spider-gazelle.net/llms.txt) (an index of the site) or [`/llms-full.txt`](https://spider-gazelle.net/llms-full.txt) (the whole site as Markdown).

## Project conventions (template)

```
src/app.cr          entry point: CLI flags (-b -p -w -r -c --docs --file --mcp), server start
src/config.cr       requires controllers, server, MCP; logging, handlers, sessions, MCP config
src/constants.cr    NAME, VERSION, env vars (SG_ENV, SG_SERVER_PORT, SG_MCP_PATH ...)
src/controllers/    application.cr (abstract base) + one class per resource
spec/               spec_helper.cr requires src/config.cr; AC::SpecHelper.client
```

- Controllers inherit from an abstract `Application < AC::Base` (the template calls it `App::Base`). Shared filters, responders and error handlers go there.
- `base "/path"` sets the controller's path. It defaults to the snake case class name.
- Build with `shards build`, test with `crystal spec`, and format with `crystal tool format`.

## Routes

```
# The first non-blank line is the OpenAPI summary.
# The remaining lines are the OpenAPI description. MCP uses the full comment.
@[AC::Route::GET("/:id")]                      # GET POST PUT PATCH DELETE OPTIONS WebSocket
def show(id : Int64) : Model                   # args are params; the return type is the response schema
@[AC::Route::POST("/", body: :model, status_code: HTTP::Status::CREATED)]
def create(model : Model) : Model              # body: names the argument parsed from the request body
@[AC::Route::POST("/", body: :model, consumes: "application/json")]  # only these body types (one or an array)
@[AC::Route::POST("/up", body: :file, max_body_bytes: 1_000_000)]   # larger bodies raise AC::Route::PayloadTooLarge
def upload(file : Bytes) : Nil                 # IO or Bytes: the raw body, no parser, no form parsing
@[AC::Route::GET("/", status: {A => HTTP::Status::OK, B => HTTP::Status::ACCEPTED})]
def index : A | B                              # status codes mapped by return type
@[AC::Route::GET("/raw", content_type: "text/plain")]   # force the response type
@[AC::Route::GET("/:a", map: {value: :a})]     # argument `value` reads param `a`
@[AC::Route::GET("/:id", config: {id: {base: 16}})]     # converter options
@[AC::Route::GET("/:id", converters: {id: MyConverter})]
```

- Path segments: `:name` (required), `?:name` (optional) and `*:name` (glob).
- Params are taken from the path, then the query, then form data. Bodies use parsers chosen by `Content-Type`; responses use responders chosen by `Accept`.
- A parameter is required unless it's nilable or has a default.
- Built-in conversions: numbers, `String`, `Char`, `Bool`, `Time`, `Enum`, `UUID`, and unions. `Bool` is `true` only for `true` (any case); any other value is `false`.
- `Array(T)` and `Set(T)` query/form params read every repetition (`?id=1&id=2`), each element converted as `T` (with `config:`). Bad element: `ValueError` naming its index and value. Path/header collections and nested collections don't compile. A custom converter instead receives the whole value (e.g. comma separated).
- `@[AC::Param::Info(description:, example:, name:, header:, class:, config:)]` sits on an argument. There's **no `required:`**.
- Multiple route annotations on one method are allowed. MCP exposes them as one tool using the first GET route.

## Filters and errors

```
@[AC::Route::Filter(:before_action, except: [:index])]   # :before_action :around_action :after_action
def authenticate(@[AC::Param::Info(header: "Authorization")] auth : String) ...
@[AC::Route::Filter(:around_action)]
def transaction(&) Database.transaction { yield } end     # around filters must yield
skip_action :authenticate, only: :show
@[AC::Route::Exception(NotFound, status_code: HTTP::Status::NOT_FOUND)]
def not_found(error) : ErrorBody                          # handlers are inherited
```

- Missing or invalid params raise `AC::Route::Param::MissingError` / `ValueError`. Without an exception handler they become a `500`; the template maps them to `422` and `400`.
- `rescue_from Klass, :method` also works, but its handler must `render` itself and it adds nothing to OpenAPI. Prefer the annotation.
- `render` and `head` short-circuit an action or filter, e.g. `head :unauthorized`.
- Filters can take typed params, which also appear in OpenAPI and MCP.
- `force_tls` (alias `force_ssl`) redirects plain HTTP to HTTPS. Without `only:`/`except:` it covers every route. Proxy headers decide the protocol, otherwise a connection to a port `Server` bound with TLS is HTTPS.

## Sessions and cookies

- `session["key"] = value` stores `String`, `Int64`, `Float64` or `Bool` in an encrypted cookie; reads return that union, so use `.as(Int64?)` etc.
- `cookies` holds the cookies the client **sent**. Set or delete cookies on `response.cookies`.

## Responders and parsers

```
abstract class Application < AC::Base
  add_responder("application/yaml") { |io, result| result.to_yaml(io) }
  default_responder "application/json"
  add_parser("application/yaml") { |klass, body_io| klass.from_yaml(body_io.gets_to_end) }
end
```

## OpenAPI

- `ActionController::OpenAPI.generate_open_api_docs(title:, version:, **info)` returns a NamedTuple; call `.to_yaml` on it. It's OpenAPI 3.1 (JSON Schema 2020-12 schemas) by default; pass `openapi: "3.0.3"` for 3.0 tooling.
- It needs the source code and `crystal docs` (comments are extracted at generation time), so generate at build time: `./app --docs --file=openapi.yml`.
- Only annotated routes are documented, not the DSL `get "/" do`. `OPTIONS` routes aren't documented either.
- Every `JSON::Serializable` type and enum is one component, `$ref`'d wherever it's used (nested too). Nilable refs are `anyOf` with `{type: "null"}` (3.0.3: `allOf` + `type` + `nullable`), and self-referencing types work. Component names come from the full type name: `Shop::Item` → `Shop.Item`, `Page(Shop::Item)` → `Page-oShop.Item-c`.
- Optional (`?:`) segments match where they're written, one after another, and a glob (`*:`) may be left off; the document lists a path per matched route (`<operationId>_without_<x>` for the shorter ones). `Param::Info` examples are written as in a URL and typed by the schema; `Array`/`Set` query params are `explode: true` (repeated names), or `explode: false` (comma separated) when a custom converter reads them. A raw body (`IO`/`Bytes`) is `format: binary`; `consumes:` limits the listed body types.

## MCP

```
require "action-controller/mcp"
ActionController::MCPServer.mount(server, "/mcp")           # in app.cr
ActionController::MCPServer.write_description("mcp.yml")    # at build time (needs source)

@[AC::MCP(hide: true)]            # exclude a route/controller
@[AC::MCP(root: true)]            # always listed, not just in its toolbox
@[AC::MCP(behaviour: [:additive, :open_world])] # replaces the verb's: :read_only :additive :destructive :idempotent :open_world :closed_world
@[AC::MCP(title: "Book a room")]  # display name
@[AC::Icon(src: "icons/x.svg", sizes: ["any"])]  # repeatable; https:/data: as is, ui_base file -> data:, else https://<host>/src
@[AC::MCP(endpoint: true)]        # class only: also its own MCP server at <base>/mcp, base path params bound from the URL
@[AC::MCP(ui: "x/card.html")]     # MCP Apps card in MCPServer.ui_base, rendered for the results (root by default)
@[AC::MCP(visibility: :card)]     # only cards call it, hidden from the model (always listed); :model = cards can't
@[AC::MCP(prompt: true)]          # a prompt; must return String or Array(AC::PromptMessage)
@[AC::MCP(resource: "app://w/{id}{?q}", mime_type: "application/json", cache_ttl: 0)] # GET only: also a resource template; vars = path params + optional query params
@[AC::MCP(resource: "...", subscribe: true)]  # + MCPServer.watch(template) { |vars, request, changed| ...; -> { stop } }
@[AC::MCP(long_running: true, max_bytes: 1_048_576)] # spooled to a tempfile, SSE progress/keep-alive; mcp_context.progress/cancelled?/full?
```

- Controllers are toolboxes and each route method is one tool named `<toolbox>_<method>`. The module namespace shared by all controllers is left out of the names.
- WebSocket, `OPTIONS` and DSL routes aren't exposed as tools.
- Tool calls run the real route in-process, with the same filters and the same auth. `Authorization`, `Cookie` and `X-API-Key` are forwarded.
- Auth is optional: `auth_probe = "/users/current"` (or a custom `authenticator`), plus `resource_metadata` for OAuth.
- Server Cards (SEP-2127): every mounted server serves `GET <path>/server-card` (`application/mcp-server-card+json`, public, CORS `*`, `ETag`/304, `server_card_ttl`), built from `server_name`, `server_version`, `server_title`, `server_description`, `website_url` and icons, with a `streamable-http` remote at the public URL. A `server_name` without a `/` gets the reversed request host as its namespace (`com.example.mcp/my-app`, `local/...` for localhost/IPs); endpoints are `<namespace>/<controller>`. No primitives. `server_card = false` disables it.
- Meta tools: `list_toolboxes`, `open_toolbox` (returns tool definitions, changes nothing) and two proxies that run toolbox tools: `call_read_only` (read only tools, `readOnlyHint: true`) and `call_tool` (any tool the model can see; `visibility: :card` tools are refused by both). Any tool can also be called directly. `tool_proxy = false` removes toolboxes and lists every tool. Every prompt is listed. Read only = GET unless overridden with `behaviour:`. Custom `instructions` should append `MCPServer.toolbox_instructions`.
- Stateless Streamable HTTP (`POST` only, no sessions, any instance serves any request): protocol `2026-07-28` (`_meta` + `MCP-Protocol-Version`/`Mcp-Method`/`Mcp-Name` headers, `server/discover`, `ttlMs` from `cache_ttl`) and `2025-11-25`/`2025-06-18`/`2025-03-26` (`initialize`, no `Mcp-Session-Id`).
- Resources: `resources/read` runs the route in-process (404 = unknown resource, other errors are JSON-RPC errors starting with the status). Subscriptions only notify (`notifications/resources/updated`), the client re-reads. Listen streams end on disconnect, `listen_timeout` (nil = never) or `Transport#close_subscriptions`. Watchers only see changes on their instance, use redis pub/sub or similar across instances.
- Tool arguments: an `Array`/`Set` param is a JSON array, sent as one query value per element (joined with commas for a custom converter). A raw body (`IO`/`Bytes`) is a plain string sent in the first text type it consumes (`text/*`, JSON, XML, YAML, form); a route consuming only binary types, or with no `consumes:`, isn't a tool.
- Tool results are `{status, headers, body}` (text and `structuredContent`). Headers matching `excluded_response_headers` (noise, cookies, credentials, transport) are left out, so return pagination as headers (`Link`, `X-Total-Count`) or in the body.

## Testing

```
client = AC::SpecHelper.client                      # in-process HTTP client
client.get("/users/1", headers: HTTP::Headers{"Accept" => "application/json"})
controller = Users.spec_instance(HTTP::Request.new("GET", "/"))   # unit test an instance
```

## Common mistakes

| Mistake                                                    | Fix                                                                                                                              |
| ---------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| Developer notes in the doc comment above a route           | they're published to OpenAPI and MCP; separate them with a blank line                                                            |
| No return type on a route                                  | there's no response schema, and the compiler can't check what's returned                                                         |
| `@[AC::Param::Info(required: true)]`                       | doesn't exist; make the type non-nilable without a default                                                                       |
| Generating docs from a deployed binary                     | generate at build time where the source and `crystal` are available                                                              |
| An exposed route is unsafe for agents                      | `@[AC::MCP(hide: true)]` and protect it with filters                                                                             |
| Expecting `hide: true` to block access                     | it only hides the MCP tool; the HTTP route still works                                                                           |
| A GET route that changes data                              | give it a `behaviour:`, e.g. `@[AC::MCP(behaviour: [:additive, :open_world])]`, or `call_read_only` runs it without confirmation |
| No handler for `Param::MissingError` / `ValueError`        | bad input becomes a `500`; add `@[AC::Route::Exception]` handlers in the base class                                              |
| A converter that splits `?tags=a,b` for an `Array(String)` | not needed when clients repeat the name (`?tags=a&tags=b`); `Array(T)` reads that natively                                       |
| Parsing a webhook body before checking its signature       | type the body `Bytes` (raw, unparsed), verify, then parse                                                                        |
| Setting a cookie with `cookies["x"] = ...`                 | `cookies` is the request's; use `response.cookies << HTTP::Cookie.new(...)`                                                      |
| `session["id"] = 42` (an `Int32`)                          | doesn't compile; store `42_i64`                                                                                                  |

## See also

- [Routing](https://spider-gazelle.net/guides/routing/index.md), [Parameters](https://spider-gazelle.net/guides/parameters/index.md), [Responses](https://spider-gazelle.net/guides/responses/index.md), [Filters](https://spider-gazelle.net/guides/filters/index.md) and [Errors](https://spider-gazelle.net/guides/errors/index.md) for the full rules behind this summary
- [OpenAPI](https://spider-gazelle.net/openapi/index.md) and [MCP](https://spider-gazelle.net/mcp/index.md)
- [Configuration](https://spider-gazelle.net/getting_started/configuration/index.md) for the template's CLI flags and environment variables
