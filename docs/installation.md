# Installation

## Composer

```bash
composer require blackcube/dboard-bridge
```

The package pulls `blackcube/dboard` and the Yii3 packages the sub-application runs on.

## Requirements

- PHP 8.2+
- `blackcube/dboard ^2.0`
- `blackcube/assets ^2.0`
- `httpsoft/http-message ^1.1`
- `psr/http-message ^2.0`
- `psr/log ^3.0`
- `yiisoft/config ^1.6`
- `yiisoft/csrf ^2.2`
- `yiisoft/data-response ^2.2`
- `yiisoft/log ^2.2`
- `yiisoft/log-target-file ^3.1`
- `yiisoft/rbac-db ^2.1`
- `yiisoft/request-provider ^1.3`
- `yiisoft/router ^4.0`
- `yiisoft/session ^3.0`
- `yiisoft/yii-runner-http ^3.2`
- `yiisoft/yii-view-renderer ^7.4`

## How the configuration is found

The sub-application is a Yii3 web application. It does not read PHP files of the host directly: it reads a merge plan,
`.merge-plan.php`, which lists the configuration files of every installed package that declares a configuration
(dboard, this bridge, the yiisoft packages) and the files of the host.

The merge plan is written by the `yiisoft/config` Composer plugin, on `composer install`, `composer update` and
`composer dump-autoload`. The plugin takes the configuration of the root package, the host, from the `extra` entry of
its `composer.json`, and writes the plan in the `source-directory` that configuration names.

So the host needs three things: the plugin allowed, the `extra` entry, and the configuration directory.

## Root `composer.json`

```json
{
    "extra": {
        "config-plugin-file": "dboard/configuration.php"
    },
    "config": {
        "allow-plugins": {
            "yiisoft/config": true
        }
    }
}
```

`config-plugin-file` is the path of the configuration file, relative to the project root.

## The configuration directory

Create `dboard/configuration.php` at the project root:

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

`config-plugin` maps configuration groups to files, relative to the source directory. The runner of the sub-application
reads the web groups: `params-web` for the parameters (`$params` in the definition files), `di-web` for the container,
`bootstrap-web` for the bootstrap callbacks, `events-web` for the event listeners. The packages, dboard included,
declare most of their files in the common groups `params`, `di`, `bootstrap` and `events`. The `$params`, `$di`,
`$bootstrap` and `$events` entries pull each common group into its web group; without them, the parameters, definitions
and bootstrap callbacks of dboard are not loaded.

`source-directory` is the directory of the files listed above, and the directory where the plugin writes
`.merge-plan.php`. It must match the `configDirectory` argument given to `DboardBridge::handle()`.

The `class_exists()` guard keeps the plan empty when the bridge is not installed.

Run `composer dump-autoload` after any change to `configuration.php`. A file added under an existing pattern such as
`common/di/*.php` is picked up without it.

The layout used in this documentation:

```
project/
├── composer.json            extra.config-plugin-file → dboard/configuration.php
├── vendor/
└── dboard/
    ├── configuration.php
    ├── .merge-plan.php      written by Composer
    ├── common/
    │   ├── params.php
    │   └── di/
    │       ├── db.php
    │       ├── rbac.php
    │       └── translator.php
    └── web/
        ├── params.php
        └── di/
            └── assets.php
```

The `vendor/` directory must sit at the project root: the runner looks for it in the directory given as `rootPath`.

The content of these files is described in [integration.md](integration.md).

## What the package configuration brings

The bridge declares its own configuration in the same way. Once installed, its files are part of the merge plan:

| Group | File | Binds |
|---|---|---|
| `di` | `config/common/di/logger.php` | `Psr\Log\LoggerInterface` |
| `di` | `config/common/di/rbac.php` | `Yiisoft\Rbac\ItemsStorageInterface`, `Yiisoft\Rbac\AssignmentsStorageInterface` |
| `di-web` | `config/web/di/http.php` | the six PSR-17 factory interfaces |
| `di-web` | `config/web/di/router.php` | `Yiisoft\Router\RouteCollectionInterface` |
| `di-web` | `config/web/di/application.php` | `Yiisoft\Yii\Http\Application` |

Each binding is detailed in [bridge.md](bridge.md#what-the-package-binds).

## Verifying the installation

Mount the bridge on a route of the host (see [bridge.md](bridge.md#mounting-on-the-host)), complete the configuration
directory (see [integration.md](integration.md)), run the dboard migrations, then open `/dboard/login` in a browser.
While no administrator exists, the login page of dboard redirects to its onboarding wizard, which creates the first
one.
