# Describing routes

This page shows how to make each operation in your OpenAPI document as useful as possible. The same comments and annotations describe your [MCP tools](https://spider-gazelle.net/mcp/index.md), so this work pays off twice.

## Summaries and descriptions

For a route's OpenAPI operation, the **first non-blank line** of its doc comment is the summary. The **remaining lines** become the description if they contain any text.

Write a short, self-contained summary on one line. A blank comment line can separate it from the description, which supports Markdown.

```
# Comments left on articles
class Comments < AC::Base
  base "/comments"

  # Lists every comment
  @[AC::Route::GET("/")]
  def index : Array(Comment)
    Comment.all
  end

  # Creates a comment
  #
  # The author is taken from the signed-in user.
  @[AC::Route::POST("/", body: :comment, status_code: HTTP::Status::CREATED)]
  def create(comment : Comment) : Comment
    comment.save!
  end
end
```

OpenAPI splits the **controller class** doc comment the same way for each path's summary and description. The full doc comments describe the [MCP tool and toolbox](https://spider-gazelle.net/mcp/#how-agents-see-your-api).

Keep developer notes out of doc comments

Everything in the doc comment is published. Put implementation notes in a separate comment block, separated from the doc comment by a blank line:

```
# NOTE: cached for 5 minutes, see CacheConfig

# Lists every comment
@[AC::Route::GET("/")]
def index : Array(Comment)
```

Comments are inherited: if a method is defined on a parent controller, its doc comment is used for the routes of every subclass.

## Parameters

Every method argument is a parameter. Its location comes from the route:

| Argument                                   | Location             | Required                          |
| ------------------------------------------ | -------------------- | --------------------------------- |
| Matches a `:name` segment                  | path                 | yes                               |
| Matches a `?:name` or `*:name` segment     | path, see below      | yes, in the paths that include it |
| Has `@[AC::Param::Info(header: "X-Name")]` | header               | unless nilable or defaulted       |
| The `body:` argument                       | request body         | yes                               |
| Anything else                              | query (or form data) | unless nilable or defaulted       |

Describe parameters with `@[AC::Param::Info]`:

```
@[AC::Route::GET("/")]
def index(
  @[AC::Param::Info(description: "only return comments by this author", example: "steve")]
  author : String? = nil,
  @[AC::Param::Info(description: "maximum number of results", example: "20")]
  limit : Int32 = 20,
  @[AC::Param::Info(name: "q", description: "full text search", example: "crystal")]
  query : String? = nil,
  @[AC::Param::Info(header: "X-Tenant", description: "the tenant to query", example: "acme")]
  tenant : String? = nil,
) : Array(Comment)
```

| `Param::Info` option | Effect                                                                                                                                                                                 |
| -------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `description:`       | parameter description                                                                                                                                                                  |
| `example:`           | example value, written as it appears in a URL. The document gives it the parameter's type: `"20"` becomes `20`, `"true"` becomes `true`, and `"a,b"` for an array becomes `["a", "b"]` |
| `name:`              | the public parameter name, when it differs from the argument (`?q=` → `query`)                                                                                                         |
| `header:`            | read from this request header rather than the query string                                                                                                                             |
| `class:`, `config:`  | a [custom converter](https://spider-gazelle.net/guides/parameters/index.md) and its options. The schema still comes from the argument type                                             |

Note

Whether a parameter is required comes from the type: nilable or defaulted arguments are optional, everything else is required. There's no `required:` option to keep in sync.

### Optional path segments

OpenAPI path parameters are always required, so a route with optional (`?:name`) or glob (`*:name`) segments is listed once for each path the router matches. The path without them comes first, then each segment is added in turn:

| Route                            | Paths in the document             | `operationId`                        |
| -------------------------------- | --------------------------------- | ------------------------------------ |
| `/eink/:item_id/?:expires_after` | `/eink/{item_id}`                 | `Signage_eink_without_expires_after` |
|                                  | `/eink/{item_id}/{expires_after}` | `Signage_eink`                       |

The full path keeps the method's `operationId`. A shorter path gets `_without_` and the name of the first segment it leaves out.

### Array parameters

An `Array(T)` or `Set(T)` parameter is read from every repetition of its name, `?tags=a&tags=b`, so the document marks it `style: form` and `explode: true`, OpenAPI's default for arrays. A parameter read by a [custom converter](https://spider-gazelle.net/guides/parameters/#custom-converters) is a single comma separated value, `?tags=a,b`, and is marked `explode: false`. Either way, client generators build the query string the way action-controller reads it. See [arrays and sets](https://spider-gazelle.net/guides/parameters/#arrays-and-sets).

### Parameters from filters

Filters can take typed parameters too. When a filter applies to a route, its parameters are added to that route's operation:

```
abstract class Application < AC::Base
  @[AC::Route::Filter(:before_action)]
  def set_tenant(
    @[AC::Param::Info(header: "X-Tenant", description: "the tenant to use")]
    tenant : String,
  )
    @tenant = Tenant.find!(tenant)
  end
end
```

Every route in every controller inheriting from `Application` documents the `X-Tenant` header.

## Request bodies

Name the argument that holds the body with `body:`:

```
@[AC::Route::POST("/", body: :comment)]
def create(comment : Comment) : Comment
```

The request body schema is the argument's type. It's listed once for each content type your app can parse (JSON by default; see [parsers](https://spider-gazelle.net/guides/parameters/index.md)), or for each type in the route's [`consumes:`](https://spider-gazelle.net/guides/parameters/#restricting-content-types).

A [raw body](https://spider-gazelle.net/guides/parameters/#raw-bodies), typed `IO` or `Bytes`, or an [IO serialisable type](https://spider-gazelle.net/guides/parameters/#binary-types), is described as `type: string, format: binary` in each type the route consumes, or as `application/octet-stream` when it doesn't say.

## Responses

The return type is the response schema. The status code defaults to `200`:

```
# 201 Created, with a Comment body
@[AC::Route::POST("/", body: :comment, status_code: HTTP::Status::CREATED)]
def create(comment : Comment) : Comment

# 202 Accepted, with no body
@[AC::Route::DELETE("/:id", status_code: HTTP::Status::ACCEPTED)]
def destroy(id : Int64) : Nil
```

Map different return types to different status codes with `status:`. Each mapping is documented as its own response:

```
@[AC::Route::GET("/:id", status: {
  Comment         => HTTP::Status::OK,
  CommentRedirect => HTTP::Status::SEE_OTHER,
})]
def show(id : Int64) : Comment | CommentRedirect
```

Responses are listed for each content type your app can render (see [responders](https://spider-gazelle.net/guides/responses/index.md)). JSON and YAML responses reference the schema; `text/*` responses are strings. A [binary response](https://spider-gazelle.net/guides/responses/#binary-responses) is `type: string, format: binary` in the route's content type.

### Error responses

[Exception handlers](https://spider-gazelle.net/guides/errors/index.md) that apply to a route add their responses to its operation. Handlers in a base class document the errors for every route that inherits them:

```
abstract class Application < AC::Base
  # 404 Not Found, with a CommonResponse body, on every route
  @[AC::Route::Exception(AC::Error::NotFound, status_code: HTTP::Status::NOT_FOUND)]
  def not_found(error) : AC::Error::CommonResponse
    AC::Error::CommonResponse.new(error, backtrace: false)
  end
end
```

Declare return types

Without a return type the operation has no response schema. Declaring one also has the compiler check your method returns what you documented.

## What isn't included

- Routes defined with the macro DSL (`get "/" do ... end`) aren't documented. Use annotations for anything you want described.
- `@[AC::Route::OPTIONS]` routes aren't documented.
- Handlers registered with [`rescue_from`](https://spider-gazelle.net/guides/errors/#rescue_from) don't add responses. Only annotated exception handlers do.
- MCP prompts (`@[AC::MCP(prompt: true)]`) aren't HTTP routes, so they aren't in the document.

## See also

- [Schemas](https://spider-gazelle.net/openapi/schemas/index.md)
- [Parameters guide](https://spider-gazelle.net/guides/parameters/index.md)
- [Generating and serving](https://spider-gazelle.net/openapi/generating/index.md)
