# Blackcube DBoard Bridge

[![License](https://img.shields.io/badge/license-BSD--3--Clause-blue.svg)](LICENSE.md)
[![Packagist Version](https://img.shields.io/packagist/v/blackcube/dboard-bridge.svg)](https://packagist.org/packages/blackcube/dboard-bridge)

Bridge for running the Blackcube admin panel (dboard) inside non-Yii3 frameworks. Boots a Yii3 sub-application, handles the request, returns a PSR-7 response.

## Where dboard-bridge sits

```
┌─────────────────────────────────┐
│  your app (Slim / Laravel / …)  │
└────────────────┬────────────────┘
                 ↓
┌─────────────────────────────────┐
│  dboard-bridge ← you are here   │
│  boots Yii3, returns PSR-7      │
└────────────────┬────────────────┘
                 ↓
          ┌──────────────┐
          │    dboard    │
          │ (admin panel)│
          └──────┬───────┘
                 ↓
            ┌──────────┐
            │  dcore   │
            │ (data)   │
            └──────────┘
                 ↓
                 DB
```

## Requirements

- PHP 8.2+

## Getting started

The [Slim](https://github.com/blackcubeio/slim-starter) and [Laravel](https://github.com/blackcubeio/laravel-starter) starters show this wiring: install the bridge there and the panel answers under `/dboard`.

## Quickstart

```bash
composer require blackcube/dboard-bridge
```

Create a `dboard/` config directory at your project root with a `configuration.php`:

```php
<?php

declare(strict_types=1);

if (class_exists(\Blackcube\DboardBridge\DboardBridge::class) === false) {
    return [
        'config-plugin' => [],
        'config-plugin-options' => [
            'source-directory' => 'dboard',
        ],
    ];
}

return [
    'config-plugin' => [
        'params' => 'common/params.php',
        'params-web' => [
            '$params',
            'web/params.php',
        ],
        'di' => 'common/di/*.php',
        'di-web' => [
            '$di',
            'web/di/*.php',
        ],
        'events' => [],
        'events-web' => ['$events'],
        'bootstrap' => [],
        'bootstrap-web' => '$bootstrap',
    ],
    'config-plugin-options' => [
        'source-directory' => 'dboard',
    ],
];
```

The `$params`, `$di`, `$events` and `$bootstrap` entries pull the common groups, where dboard declares its parameters
and bootstrap, into the web groups the runner reads: see [docs/installation.md](docs/installation.md).

The host project must provide DB connection, OAuth2 params and dboard params in this config directory.

## Integration

Both examples pass `debug: false`. Take the value from your environment: in debug mode the container definitions are validated and the error pages show the exception details.

### Slim

Native PSR-7 — no conversion needed:

```php
use Blackcube\DboardBridge\DboardBridge;

if (class_exists(DboardBridge::class)) {
    $app->any('/dboard[/{path:.*}]', function () {
        return DboardBridge::handle(
            dirname(__DIR__),
            debug: false,
            configDirectory: 'dboard',
        );
    });
}
```

### Laravel

Requires manual PSR-7 conversion:

```php
use Blackcube\DboardBridge\DboardBridge;
use Illuminate\Http\UploadedFile;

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
            debug: false,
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

Laravel also requires CSRF and cookie exemptions in `bootstrap/app.php`:

```php
$middleware->validateCsrfTokens(except: ['dboard/*', 'dboard']);
$middleware->encryptCookies(except: ['PHPSESSID', 'access_token', 'refresh_token']);
```

## API

```php
DboardBridge::handle(
    string $rootPath,           // project root
    bool $debug = false,        // debug mode
    string $configDirectory = 'config',  // Yii3 config directory
    ?ServerRequestInterface $request = null,  // PSR-7 request (recommended)
): ResponseInterface
```

The `request` parameter is recommended when the host framework consumes `php://input` before Yii3 can read it (Laravel, Symfony). Slim passes PSR-7 natively.

## Documentation

- [Overview](docs/index.md)
- [Installation](docs/installation.md) — requirements, the configuration directory of the host
- [Bridge](docs/bridge.md) — `DboardBridge::handle()`
- [Integration](docs/integration.md) — what the host configuration directory provides
- [Extension](docs/extension.md) — what the host can change
- [llm-doc/](llm-doc/index.md) for LLMs

## License

BSD-3-Clause. See [LICENSE.md](LICENSE.md).
