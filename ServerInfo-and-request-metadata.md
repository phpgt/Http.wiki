`GT\Http\ServerInfo` wraps the raw `$_SERVER` array in a readable, predictable object.

This is useful when you need request metadata, but you do not want server variables spread across the whole codebase.

## Why not just read `$_SERVER` directly?

You can, but the drawbacks add up quickly:

- the keys are all-caps strings
- some values may be missing
- related URI and query work is left to you
- the code becomes tightly coupled to PHP superglobals

`ServerInfo` gives us one place to read these values through named methods instead.

> [!NOTE]
> In WebEngine, reading from `$_SERVER` directly is prohibited by [Protected Globals](https://www.php.gt/protectedglobal), but the `ServerInfo` object is constructed automatically, available in the [Service Container](https://www.php.gt/docs/WebEngine/Service-Container).

## Construct it

```php
use GT\Http\ServerInfo;

$serverInfo = new ServerInfo($_SERVER);
```

## Common reads

```php
echo $serverInfo->getRequestMethod();
echo $serverInfo->getServerProtocol();
echo $serverInfo->getRemoteAddress();
echo $serverInfo->getDocumentRoot();
```

## Headers from `$_SERVER`

`getHttpHeadersArray()` extracts the `HTTP_*` values and converts them into header-style names.

```php
$headers = $serverInfo->getHttpHeadersArray();
echo $headers["ACCEPT"] ?? "";
```

## Query-string helpers

```php
$queryString = $serverInfo->getQueryString();
$queryParams = $serverInfo->getQueryParams();

$updated = $serverInfo->withQueryParams([
	"page" => "2",
	"sort" => "name",
]);
```

Like the other immutable-style helpers in this package, `withQueryString()` and `withQueryParams()` return a clone.

## URI helpers

There are two URI-oriented methods:

- `getRequestUri()` for the request target URI
- `getFullUri()` for a fuller absolute URI view

```php
echo $serverInfo->getRequestUri();
echo $serverInfo->getFullUri();
```

These are especially handy when reconstructing absolute URLs from server state.

## HTTPS and ports

```php
if($serverInfo->isHttps()) {
	// secure request
}

$port = $serverInfo->getServerPort();
```

The class also accounts for cases where the host header does not explicitly include the port.

## Nullable values

Some server fields are optional in PHP, so methods such as these may return `null`:

- `getServerName()`
- `getServerSoftware()`
- `getAuthUser()`
- `getAuthPassword()`
- `getRemotePort()`
- `getRequestScheme()`

That makes it easier to handle incomplete server environments safely.

> [!NOTE]
> WebEngine uses HTTP `Request` objects for most day-to-day work, but `ServerInfo` still fits naturally anywhere you need a clear wrapper around raw server metadata, especially in tests or lower-level infrastructure code.

---

Another factory in this package helps choose response classes from the request's `Accept` header. That is covered in [[ResponseFactory and content negotiation]].
