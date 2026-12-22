# Bridge

`Blackcube\DboardBridge\DboardBridge` is the only class of the package. It has one static method.

## `DboardBridge::handle()`

```php
public static function handle(
    string $rootPath,
    bool $debug = false,
    string $configDirectory = 'config',
    ?ServerRequestInterface $request = null,
): ResponseInterface
```

| Parameter | Description |
|---|---|
| `$rootPath` | Root of the host project: the directory holding `vendor/` and the configuration directory |
| `$debug` | Debug mode of the sub-application: the container definitions are validated and the error pages show the exception details |
| `$configDirectory` | Configuration directory, relative to `$rootPath` (`dboard` in this documentation) |
| `$request` | The PSR-7 server request to handle; `null` lets the runner build it from the PHP globals |

The return value is the PSR-7 response of the sub-application. It is not sent: the host returns it, or converts it to
its own response type.

```php
use Blackcube\DboardBridge\DboardBridge;

$response = DboardBridge::handle(
    dirname(__DIR__),
    debug: false,
    configDirectory: 'dboard',
);
```

### With or without `$request`

Without `$request`, the runner builds the request from `$_SERVER`, `$_GET`, `$_POST` (POST with a form content type),
`$_COOKIE`, `$_FILES` and the `php://input` stream.

With `$request`, that request is used as it is and the globals are not read. Passing it is recommended when the host
framework consumes `php://input` before the sub-application can read it (Laravel, Symfony). A host that already holds
a PSR-7 request, such as Slim, can pass it without conversion.

## What happens during a call

`handle()` creates a `Yiisoft\Yii\Runner\Http\HttpApplicationRunner` with `$rootPath`, `$debug`, `$configDirectory` and
the event configuration check turned off, then calls its `runAndGetResponse($request)`. The runner:

1. Reads `<rootPath>/<configDirectory>/.merge-plan.php` and builds the container from the `di-web` group, with the
   `params-web` group as parameters.
2. Registers the error handler of `yiisoft/error-handler`, then runs the `bootstrap-web` group.
3. Gets `Yiisoft\Yii\Http\Application` from the container and builds the request from the globals when `$request` is
   `null`.
4. Runs the request through the middleware stack of the application (see below) and the dboard route that matches.
5. Adjusts the response (no body for the 1xx, 204, 205 and 304 statuses, `Content-Length`, no body for `HEAD`) and
   returns it.

An exception thrown while handling the request is turned into an error response by the `ErrorCatcher` of the
container.

The container is built again on every call. Nothing is cached between two calls.

### Effects on the PHP process

The error handler registered by the runner stays in place after `handle()` returns, for the rest of the PHP request:

- it is the PHP exception handler and error handler, and turns PHP warnings and notices into `ErrorException`;
- `display_errors` is set to `0`.

Host code that runs after `handle()` in the same request (the conversion of the response, for example) runs under these
settings.

## What the package binds

### `LoggerInterface`

`Psr\Log\LoggerInterface` is a `Yiisoft\Log\Logger` with one target, the `FileTarget` of `yiisoft/log-target-file`.
That target is defined by `yiisoft/log-target-file` from its parameters; its default file is `@runtime/logs/app.log`.

### RBAC storages

| Interface | Implementation |
|---|---|
| `Yiisoft\Rbac\ItemsStorageInterface` | `Yiisoft\Rbac\Db\ItemsStorage` |
| `Yiisoft\Rbac\AssignmentsStorageInterface` | `Yiisoft\Rbac\Db\AssignmentsStorage` |

Both use the `Yiisoft\Db\Connection\ConnectionInterface` of the container and the default tables of `yiisoft/rbac-db`
(`yii_rbac_item`, `yii_rbac_item_child`, `yii_rbac_assignment`), created by the dboard migrations.

The RBAC manager itself is not bound here: see [integration.md](integration.md#rbac-manager).

### PSR-17 factories

| Interface | Implementation |
|---|---|
| `RequestFactoryInterface` | `HttpSoft\Message\RequestFactory` |
| `ServerRequestFactoryInterface` | `HttpSoft\Message\ServerRequestFactory` |
| `ResponseFactoryInterface` | `HttpSoft\Message\ResponseFactory` |
| `StreamFactoryInterface` | `HttpSoft\Message\StreamFactory` |
| `UriFactoryInterface` | `HttpSoft\Message\UriFactory` |
| `UploadedFileFactoryInterface` | `HttpSoft\Message\UploadedFileFactory` |

### Route collection

`Yiisoft\Router\RouteCollectionInterface` is a `RouteCollection` over a `RouteCollector` filled with the merged `routes`
group: the routes of dboard and those of any other package or host file declaring that group.

### Application

`Yiisoft\Yii\Http\Application` runs this middleware stack, in this order:

| Middleware | Package | Role |
|---|---|---|
| `ErrorCatcher` | `yiisoft/error-handler` | Turns an exception into an error response |
| `SessionMiddleware` | `yiisoft/session` | Restores the session from its cookie and commits it with the response |
| `MultiVerbParserMiddleware` | `blackcube/dboard` | Parses the body of `PUT`, `PATCH` and `DELETE` requests (multipart, URL-encoded, JSON) when the parsed body is empty |
| `ContentNegotiatorDataResponseMiddleware` | `yiisoft/data-response` | Formats data responses according to the `Accept` header |
| `RequestCatcherMiddleware` | `yiisoft/request-provider` | Makes the current request available through the request provider |
| `Router` | `yiisoft/router` | Matches the route and runs its middlewares and handler |

A request that matches no route is answered by the `NotFoundHandler` of `yiisoft/yii-http`.

CSRF is not in this stack: the route group of dboard adds `CsrfTokenMiddleware`, with its own `JsonBodyParserMiddleware`
and `LocaleMiddleware`.

## Mounting on the host

The host forwards every URL under the dboard route prefix to `handle()`. The prefix of the host route must be the
`routePrefix` parameter of dboard (`/dboard` by default): the request reaches the sub-application with its full path,
and the dboard routes are declared under that prefix.

Guarding the mount with `class_exists()` keeps the host running when the bridge is not installed.

### Slim

Slim works with PSR-7: the response of `handle()` is returned as it is.

```php
use Blackcube\DboardBridge\DboardBridge;

if (class_exists(DboardBridge::class)) {
    $app->any('/dboard[/{path:.*}]', function () {
        return DboardBridge::handle(
            dirname(__DIR__),
            debug: true,
            configDirectory: 'dboard',
        );
    });
}
```

This route lets the runner build the request from the globals. The Slim request can be passed instead:

```php
use Blackcube\DboardBridge\DboardBridge;
use Psr\Http\Message\ResponseInterface;
use Psr\Http\Message\ServerRequestInterface;

if (class_exists(DboardBridge::class)) {
    $app->any('/dboard[/{path:.*}]', function (ServerRequestInterface $request): ResponseInterface {
        return DboardBridge::handle(
            dirname(__DIR__),
            debug: true,
            configDirectory: 'dboard',
            request: $request,
        );
    });
}
```

### Laravel

Laravel requests and responses are not PSR-7: the route rebuilds the request as a PSR-7 server request, passes it as
`request:`, then copies the PSR-7 response into a Laravel response.

```php
use Blackcube\DboardBridge\DboardBridge;
use Illuminate\Http\Request;
use Illuminate\Http\UploadedFile;
use Illuminate\Support\Facades\Route;

if (class_exists(DboardBridge::class)) {
    Route::any('/dboard/{path?}', function (Request $request) {
        $psrFactory = new \HttpSoft\Message\ServerRequestFactory();
        $streamFactory = new \HttpSoft\Message\StreamFactory();
        $uploadedFileFactory = new \HttpSoft\Message\UploadedFileFactory();

        $psrRequest = $psrFactory->createServerRequest(
            $request->method(),
            $request->fullUrl(),
            $_SERVER,
        );
        $psrRequest = $psrRequest
            ->withQueryParams($request->query->all())
            ->withCookieParams($_COOKIE)
            ->withParsedBody($request->all())
            ->withBody($streamFactory->createStream($request->getContent()));
        foreach ($request->headers->all() as $name => $values) {
            $psrRequest = $psrRequest->withHeader($name, $values);
        }

        $uploadedFiles = [];
        foreach ($request->allFiles() as $name => $file) {
            if ($file instanceof UploadedFile) {
                $uploadedFiles[$name] = $uploadedFileFactory->createUploadedFile(
                    $streamFactory->createStreamFromFile($file->getRealPath()),
                    $file->getSize(),
                    $file->getError(),
                    $file->getClientOriginalName(),
                    $file->getClientMimeType(),
                );
            }
        }
        $psrRequest = $psrRequest->withUploadedFiles($uploadedFiles);

        $psr = DboardBridge::handle(
            base_path(),
            debug: true,
            configDirectory: 'dboard',
            request: $psrRequest,
        );

        $response = response((string) $psr->getBody(), $psr->getStatusCode());
        foreach ($psr->getHeaders() as $name => $values) {
            foreach ($values as $value) {
                $response->headers->set($name, $value, false);
            }
        }
        return $response;
    })->where('path', '.*');
}
```

The uploaded files are carried over because the upload handler used by dboard (`blackcube/resumable`) reads the chunk
from `getUploadedFiles()`, under the `file` key.

Laravel also needs CSRF and cookie exemptions for these URLs: see
[integration.md](integration.md#exemptions-on-the-host-side).

### Other frameworks

The same pattern applies to any framework: a catch-all route on the prefix, a PSR-7 server request carrying the method,
URI, server parameters, headers, cookies, query parameters, parsed body, raw body and uploaded files, and a copy of the
status, headers and body of the PSR-7 response into the response type of the framework.

### Routes outside the prefix

dboard declares one route outside its prefix: the OAuth2 authorization server metadata of the add-on populations,
`GET /.well-known/oauth-authorization-server<prefix>/oauth/{population}`. When add-ons with an OAuth2 population are
used, the host forwards that path to `handle()` as well.
