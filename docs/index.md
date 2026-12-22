# Documentation — blackcube/dboard-bridge

Runs the Blackcube admin panel (`blackcube/dboard`, a Yii3 package) inside a PHP application that is not built on Yii3:
Slim, Laravel or any framework able to hand a route over to plain PHP code.

## What this package gives you

```
┌──────────────────────────────────────────────────┐
│  Host application (Slim, Laravel, …)             │
│  route /dboard[/…] → DboardBridge::handle()      │
└────────────────────────┬─────────────────────────┘
                         ↓ PSR-7 request (optional)
┌──────────────────────────────────────────────────┐
│  dboard-bridge                                   │
│  boots a Yii3 web application from a             │
│  configuration directory of the host project     │
│  + HTTP factories, router, middleware stack,     │
│    file logger, RBAC storages                    │
└────────────────────────┬─────────────────────────┘
                         ↓
┌──────────────────────────────────────────────────┐
│  blackcube/dboard                                │
│  routes, handlers, views of the admin panel      │
└──────────────────────────────────────────────────┘
                         ↑ PSR-7 response, returned to the host
```

- One static method, `DboardBridge::handle()`. It boots a Yii3 web application from a configuration directory of the
  host project, runs the request through it and returns the PSR-7 response without sending it. The host converts the
  response to its own type when it does not speak PSR-7.
- The Yii3 pieces that dboard expects from a Yii3 application and that a non-Yii3 host does not have: the PSR-17 HTTP
  factories, the route collection, the middleware stack of the application, a file logger and the RBAC storages in the
  database.

## Contents

| File | Topic |
|---|---|
| [installation.md](installation.md) | Composer install, the configuration directory, the Composer settings of the host |
| [bridge.md](bridge.md) | `DboardBridge::handle()`, what happens during a call, what the package binds, mounting on Slim and Laravel |
| [integration.md](integration.md) | What the host configuration directory must contain, cookie and CSRF exemptions on the host side |
| [extension.md](extension.md) | What the host can replace or add, and what is fixed |

## Split between the package and the host

| The package provides | The host provides |
|---|---|
| `DboardBridge::handle()` | The configuration directory read by the sub-application |
| PSR-17 factories (`httpsoft/http-message`) | The `extra` entry of its `composer.json` pointing to that directory |
| The route collection fed with the `routes` group | The database connection |
| The `Application` middleware stack | The `blackcube/dboard` parameters and the services dboard leaves to the application |
| `LoggerInterface` with a file target | The route that forwards the admin URLs to the bridge |
| The RBAC items and assignments storages in the database | The cookie and CSRF exemptions of its own framework |
| | The run of the dboard migrations: the package has no console entry point |

## Conventions

- **Configuration directory.** This documentation calls it `dboard/`, at the root of the host project. Any name works as
  long as the `configDirectory` argument of `handle()` and the `source-directory` option of its `configuration.php`
  name the same directory.
- **Route prefix.** The examples mount the panel on `/dboard`, the default `routePrefix` parameter of dboard. The prefix
  of the host route and the `routePrefix` parameter must be the same.
- **One boot per request.** Every call to `handle()` builds the Yii3 container from the configuration directory. Nothing
  is kept between calls.
