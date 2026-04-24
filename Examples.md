This page collects a few small examples that show the shape of the library in practice.

## Build a request from globals

```php
use GT\Http\RequestFactory;

$request = (new RequestFactory())
	->createServerRequestFromGlobalState(
		$_SERVER,
		$_FILES,
		$_GET,
		$_POST
	);

echo $request->getMethod();
echo $request->getUri()->getPath();
```

## Create a text response

```php
use GT\Http\Response;

$response = new Response();
$response = $response
	->withStatus(200)
	->withHeader("Content-Type", "text/plain; charset=UTF-8");

$response->getBody()->write("Everything is working.");
```

## Redirect to another page

```php
use GT\Http\Response;

$response = new Response();
$response->redirect("/login", 303);
```

## Read and change URI parts

```php
use GT\Http\Uri;

$uri = new Uri("https://example.com/search?q=phpgt&page=1");

$nextPage = $uri->withQueryValue("page", "2");
$withoutQuery = $uri->withQuery("");
```

## Work with headers

```php
use GT\Http\Header\ResponseHeaders;

$headers = new ResponseHeaders();
$headers->add("Cache-Control", "no-store");
$headers->add("Set-Cookie", "theme=light; Path=/");
$headers->add("Set-Cookie", "session=abc123; HttpOnly; Path=/");

print_r($headers->getAll("Set-Cookie"));
```

## Use `FormData`

```php
use GT\Http\FormData;

$formData = new FormData();
$formData->append("name", "Cody");
$formData->append("interest", "Mathematics");
$formData->append("interest", "Cryptography");

echo (string)$formData;
```

## Use `URLSearchParams`

```php
use GT\Http\URLSearchParams;

$params = new URLSearchParams();
$params->append("page", "2");
$params->append("filter", "new");
$params->append("filter", "popular");

echo (string)$params;
```

## Wrap `$_SERVER` in `ServerInfo`

```php
use GT\Http\ServerInfo;

$serverInfo = new ServerInfo($_SERVER);

echo $serverInfo->getRequestMethod();
echo $serverInfo->getFullUri();
```

## Throw an HTTP status exception

```php
use GT\Http\ResponseStatusException\ClientError\HttpNotFound;

if(!$record) {
	throw new HttpNotFound("The requested record does not exist.");
}
```

## Choose a response class from `Accept`

```php
use GT\Http\Response;
use GT\Http\ResponseFactory;

class HtmlResponse extends Response {}
class JsonResponse extends Response {}

ResponseFactory::registerResponseClass(HtmlResponse::class, "text/html");
ResponseFactory::registerResponseClass(JsonResponse::class, "application/json");

$response = ResponseFactory::create($request);
```

These examples are intentionally small. In a real application, the classes here are most often part of a larger request/response flow rather than used in total isolation.
