`Request` and `ServerRequest` both represent incoming HTTP requests, but they are used at slightly different levels.

- `GT\Http\Request` is the base PSR-7 request message.
- `GT\Http\ServerRequest` extends it with server-side concerns such as cookies, query params, uploaded files, parsed body data, attributes, and server parameters.

If you are writing normal server-side application code, `ServerRequest` is usually the object you will receive.

## `Request`

A `Request` contains three main things:

- the HTTP method
- the target URI
- the headers and body

```php
use GT\Http\Header\RequestHeaders;
use GT\Http\Request;
use GT\Http\Uri;

$request = new Request(
	"GET",
	new Uri("https://example.com/articles?page=2"),
	new RequestHeaders([
		"Accept" => "text/html",
	])
);
```

From there you can read the usual PSR-7 values:

```php
echo $request->getMethod();        // GET
echo $request->getUri()->getPath(); // /articles
echo $request->getRequestTarget();  // /articles?page=2
echo $request->getHeaderLine("Accept");
```

## Immutability

Like PSR-7 objects generally, request methods such as `withMethod()` and `withUri()` return a new object rather than editing the existing one in place.

```php
$secureRequest = $request->withUri(
	$request->getUri()->withScheme("https")
);
```

This pattern is important to get used to early. It keeps request objects predictable and easier to pass around.

## Setting the body

The request body usually holds a `Stream`, but this implementation also accepts `FormData`.

```php
use GT\Http\FormData;

$formData = new FormData();
$formData->append("name", "Cody");

$request = $request->withBody($formData);
```

When you pass `FormData`, the library serialises it and sets `Content-Type: application/x-www-form-urlencoded` if that header is not already present.

## `ServerRequest`

`ServerRequest` adds the data PHP applications usually need:

- `getServerParams()`
- `getCookieParams()`
- `getQueryParams()`
- `getUploadedFiles()`
- `getParsedBody()`
- `getAttributes()`

```php
echo $request->getQueryParams()["page"] ?? 1;
echo $request->getParsedBody()["email"] ?? "";
```

## Uploaded files

Uploaded files are returned as `UploadedFileInterface` objects.

```php
foreach($request->getUploadedFiles() as $name => $uploadedFile) {
	echo $name, ": ", $uploadedFile->getClientFilename();
}
```

This package uses `GT\Input\InputData\Datum\FileUpload` under the hood for those objects.

## Request attributes

Attributes are values attached to the request by application code rather than by the web client.

This is useful for routing, middleware, or any workflow that wants to enrich the request as it moves through the system.

```php
$request = $request->withAttribute("route-name", "article.show");
echo $request->getAttribute("route-name");
```

## Cookies and query params

`ServerRequest` keeps cookie and query helpers separate, which is helpful because they come from different places and should not be confused with each other.

```php
$cookies = $request->getCookieParams();
$query = $request->getQueryParams();
```

---

Once the incoming request is clear, the next step is the outgoing side: [[Response objects]].
