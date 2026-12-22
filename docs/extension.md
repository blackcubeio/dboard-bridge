# Extension

The bridge has no abstract class and no hook. It is extended through the configuration directory of the host and through
the arguments of `handle()`.

## What can be changed

| Point | How | Typical use |
|---|---|---|
| Any binding of the sub-application | A definition with the same key in a `di` or `di-web` file of the host | Another logger, another RBAC storage, another PSR-17 implementation, another middleware stack |
| Debug mode | The `debug` argument of `handle()` | Switch by environment |
| The request | The `request` argument of `handle()` | A request built or adjusted by the host |
| Mount point | The host route and the `routePrefix` parameter of dboard, set to the same value | `/admin` instead of `/dboard` |
| Routes | A `routes` group in the host configuration | Extra pages served by the sub-application |

### Replacing a binding

The files of the host are merged after those of the packages. A key defined by the host replaces the same key defined by
the bridge, dboard or any other package. Two files of the host defining the same key is an error.

Logging to the standard error stream instead of a file, `common/di/logger.php`:

```php
<?php

declare(strict_types=1);

use Psr\Log\LoggerInterface;
use Yiisoft\Log\Logger;
use Yiisoft\Log\StreamTarget;

return [
    LoggerInterface::class => static fn (): LoggerInterface => new Logger([
        new StreamTarget('php://stderr'),
    ]),
];
```

The middleware stack is one definition, `Yiisoft\Yii\Http\Application`. To change it, the host redefines
`Application` with its own list; the order of the default stack is given in
[bridge.md](bridge.md#application).

### Debug mode by environment

```php
$response = DboardBridge::handle(
    dirname(__DIR__),
    debug: getenv('APP_ENV') === 'dev',
    configDirectory: 'dboard',
);
```

### Changing the mount point

`common/params.php`:

```php
'blackcube/dboard' => [
    'routePrefix' => '/admin',
],
```

and the host route on the same prefix, Slim for example:

```php
$app->any('/admin[/{path:.*}]', function () {
    return DboardBridge::handle(dirname(__DIR__), configDirectory: 'dboard');
});
```

### Adding routes

The route collection of the bridge is filled with the merged `routes` group. The host declares the group in its
`configuration.php`:

```php
'config-plugin' => [
    // …
    'routes' => 'routes.php',
],
```

then lists its routes in `dboard/routes.php`:

```php
<?php

declare(strict_types=1);

use App\Admin\ReportHandler;
use Yiisoft\Router\Route;

return [
    Route::get('/dboard/report')
        ->action(ReportHandler::class)
        ->name('app.report'),
];
```

`ReportHandler` stands for any PSR-15 request handler of the host, resolved from the container of the sub-application.
Run `composer dump-autoload` after changing `configuration.php`.

These routes are outside the route group of dboard: they do not get its CSRF, JSON body and locale middlewares, nor its
authentication. Add the middlewares the route needs with `->middleware()`. The host route must forward their URLs to
the bridge, which is the case when they sit under the dboard prefix.

## What is fixed

| Element | Reason |
|---|---|
| The runner | `handle()` creates the `HttpApplicationRunner` itself, with the event configuration check turned off; there is no way to pass another runner or extra runner options |
| One boot per call | The container is built on every call; nothing is shared between two requests |
| Response type | `handle()` returns a PSR-7 `ResponseInterface`; the conversion to another response type is host code |
| Middleware order | The stack is one definition: it is replaced as a whole, not item by item |
| Error handler | The runner registers the error handler of `yiisoft/error-handler` for the rest of the PHP request (see [bridge.md](bridge.md#effects-on-the-php-process)) |
