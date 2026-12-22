# Integration

The bridge and dboard bind most of what the sub-application needs. The rest comes from the host configuration directory:
the services that depend on the host (database, paths, keys) and the ones dboard leaves to the application.

Every file below sits in the configuration directory (`dboard/`) and is listed by the groups of its `configuration.php`
(see [installation.md](installation.md#the-configuration-directory)). A file of the host is merged after the files of
the packages: a key it defines replaces the same key of a package.

## What the host provides

| Need | Used by | File |
|---|---|---|
| Database connection | dcore, dboard, the RBAC storages | `common/di/db.php` |
| Aliases | the file logger, the asset bundles, `blackcube/fileprovider` | `common/params.php` |
| dboard parameters | dboard | `common/params.php` |
| Migration namespaces | `yiisoft/db-migration` | `common/params.php` |
| View parameters and injections | the dboard views | `web/params.php` |
| Asset loader | the dboard asset bundles | `web/params.php`, `web/di/assets.php` |
| RBAC manager | dboard | `common/di/rbac.php` |
| Translation sources | dboard | `common/di/translator.php` |

The full list of dboard parameters, and the parameters of the packages it uses (`blackcube/dcore`,
`blackcube/fileprovider`), are described in the installation guide of `blackcube/dboard`.

## Database connection

dboard runs on MySQL (`yiisoft/db-mysql`). The connection is the `Yiisoft\Db\Connection\ConnectionInterface` of the
container.

`common/di/db.php`:

```php
<?php

declare(strict_types=1);

use Yiisoft\Db\Cache\SchemaCache;
use Yiisoft\Db\Connection\ConnectionInterface;
use Yiisoft\Db\Mysql\Connection;
use Yiisoft\Db\Mysql\Driver;
use Yiisoft\Db\Mysql\Dsn;
use Yiisoft\Definitions\Reference;

return [
    Driver::class => [
        'class' => Driver::class,
        '__construct()' => [
            (string) new Dsn('mysql', '127.0.0.1', 'cms', '3306'),
            'cms',
            'secret',
        ],
        'charset()' => ['UTF8MB4'],
    ],
    ConnectionInterface::class => [
        'class' => Connection::class,
        '__construct()' => [
            'driver' => Reference::to(Driver::class),
            'schemaCache' => Reference::to(SchemaCache::class),
        ],
    ],
];
```

Read the credentials from the environment of the host rather than writing them in the file.

## Parameters

`common/params.php`:

```php
<?php

declare(strict_types=1);

return [
    'yiisoft/aliases' => [
        'aliases' => [
            '@root' => dirname(__DIR__, 2),
            '@public' => '@root/public',
            '@runtime' => '@root/runtime',
            '@assets' => '@public/assets',
            '@assetsUrl' => '/assets',
        ],
    ],

    'yiisoft/db-migration' => [
        'sourceNamespaces' => [
            'Blackcube\\Dboard\\Migrations',
        ],
    ],

    'blackcube/dboard' => [
        'routePrefix' => '/dboard',
        'oauth2' => [
            'rsPublicKey' => dirname(__DIR__) . '/keys/public.pem',
            'rsPrivateKey' => dirname(__DIR__) . '/keys/private.pem',
        ],
    ],
];
```

- **Aliases.** `@runtime` holds the log file (`@runtime/logs/app.log` by default) and the default directories of
  `blackcube/fileprovider`. `@assets` is the directory where the dboard asset bundles are published, `@assetsUrl` its
  public URL: the web server of the host must serve that directory at that URL.
- **`routePrefix`** is the prefix of every dboard route. It must equal the prefix of the host route that calls the
  bridge (see [bridge.md](bridge.md#mounting-on-the-host)).
- **`oauth2`** holds the paths of the key pair that signs the JWT access tokens. With an `RS*` algorithm, dboard
  generates the pair on first use when the files are missing; the directory must be writable for that.
- The parameters are merged recursively with the defaults of the packages: only the keys that change need to be
  written.

## View parameters and asset loader

The dboard views use the `$assetManager`, `$urlGenerator`, `$currentRoute`, `$aliases` and `$csrf` variables, and the
variables injected by `Blackcube\Dboard\Services\ViewInjection` (current administrator, permission check, translator).

`web/params.php`:

```php
<?php

declare(strict_types=1);

use Yiisoft\Aliases\Aliases;
use Yiisoft\Assets\AssetManager;
use Yiisoft\Definitions\Reference;
use Yiisoft\Router\CurrentRoute;
use Yiisoft\Router\UrlGeneratorInterface;
use Yiisoft\Yii\View\Renderer\CsrfViewInjection;

return [
    'yiisoft/assets' => [
        'assetLoader' => [
            'basePath' => '@assets',
            'baseUrl' => '@assetsUrl',
        ],
    ],

    'yiisoft/view' => [
        'basePath' => null,
        'parameters' => [
            'assetManager' => Reference::to(AssetManager::class),
            'aliases' => Reference::to(Aliases::class),
            'urlGenerator' => Reference::to(UrlGeneratorInterface::class),
            'currentRoute' => Reference::to(CurrentRoute::class),
        ],
    ],

    'yiisoft/yii-view-renderer' => [
        'injections' => [
            Reference::to(CsrfViewInjection::class),
            Reference::to(\Blackcube\Dboard\Services\ViewInjection::class),
        ],
    ],
];
```

The dboard asset bundles read a build manifest. They are loaded through the `ManifestAssetLoader` of `blackcube/assets`,
which decorates the loader of `yiisoft/assets`.

`web/di/assets.php`:

```php
<?php

declare(strict_types=1);

use Blackcube\Assets\ManifestAssetLoader;
use Yiisoft\Assets\AssetLoader;
use Yiisoft\Assets\AssetLoaderInterface;
use Yiisoft\Definitions\Reference;

/** @var array $params */

return [
    AssetLoader::class => [
        '__construct()' => [
            'appendTimestamp' => $params['yiisoft/assets']['assetLoader']['appendTimestamp'],
            'assetMap' => $params['yiisoft/assets']['assetLoader']['assetMap'],
            'basePath' => $params['yiisoft/assets']['assetLoader']['basePath'],
            'baseUrl' => $params['yiisoft/assets']['assetLoader']['baseUrl'],
        ],
    ],
    AssetLoaderInterface::class => [
        'class' => ManifestAssetLoader::class,
        '__construct()' => [
            'innerLoader' => Reference::to(AssetLoader::class),
            'aliases' => Reference::to(\Yiisoft\Aliases\Aliases::class),
        ],
    ],
];
```

The inner `AssetLoader` is declared from the `yiisoft/assets` parameters: without that definition, it is built with its
defaults and the parameters are ignored.

## RBAC manager

The bridge binds the RBAC storages; the manager is left to the host. `yiisoft/rbac` binds `ManagerInterface` to a
`Manager` without direct permissions, while dboard assigns permissions directly to administrators.
`Blackcube\Dboard\Services\CachedRbacManager` keeps the permissions of a user for the duration of the request.

`common/di/rbac.php`:

```php
<?php

declare(strict_types=1);

use Blackcube\Dboard\Services\CachedRbacManager;
use Yiisoft\Rbac\AssignmentsStorageInterface;
use Yiisoft\Rbac\ItemsStorageInterface;
use Yiisoft\Rbac\Manager;
use Yiisoft\Rbac\ManagerInterface;

return [
    ManagerInterface::class => static fn (
        ItemsStorageInterface $itemsStorage,
        AssignmentsStorageInterface $assignmentsStorage,
    ): ManagerInterface => new CachedRbacManager(
        new Manager(
            itemsStorage: $itemsStorage,
            assignmentsStorage: $assignmentsStorage,
            enableDirectPermissions: true,
        ),
    ),
];
```

The file has the same name as `config/common/di/rbac.php` of the bridge. The two do not collide: each package and the
host have their own files.

## Translation sources

dboard reads its translations from the database (`yiisoft/translator-message-db`). `Dboard::getI18nSources()` returns
the definitions of its translation categories.

`common/di/translator.php`:

```php
<?php

declare(strict_types=1);

use Blackcube\Dboard\Dboard;
use Yiisoft\Translator\IntlMessageFormatter;
use Yiisoft\Translator\MessageFormatterInterface;

return array_merge([
    MessageFormatterInterface::class => IntlMessageFormatter::class,
], Dboard::getI18nSources());
```

`IntlMessageFormatter` needs the `intl` PHP extension.

## Session

The `SessionMiddleware` of the bridge stack picks up the session id from the session cookie of the request and commits
the `yiisoft/session` session with the response. The CSRF token of `yiisoft/csrf` is stored in that session, and dboard
keeps its forms, previews and list modes there. The session uses the native PHP
session: its cookie is named after `session.name` (`PHPSESSID` by default) unless the `name` option is set. The options
are set in the `yiisoft/session` parameters:

```php
'yiisoft/session' => [
    'session' => [
        'options' => [
            'name' => 'DBOARDSESSID',
            'cookie_secure' => 1,
        ],
    ],
],
```

The default options of `yiisoft/session` set `cookie_secure` to `0`.

## Migrations

The package has no console entry point. The dboard migrations, and the dboard console commands, are run by a Yii3
console application that reads the same database. The installation guide of `blackcube/dboard` lists the tables and the
commands.

## Exemptions on the host side

The sub-application relies on its own session cookie, on the `access_token` and `refresh_token` cookies set by dboard
at login, and on its own CSRF check. The host must leave them alone:

- a host that encrypts or signs cookies must not touch the session cookie, `access_token` and `refresh_token`;
- a host that checks CSRF tokens must skip the dboard URLs: dboard checks its own token, stored in the session by
  `yiisoft/csrf`, and does not know the token of the host.

Laravel, in `bootstrap/app.php`:

```php
->withMiddleware(function (Middleware $middleware) {
    $middleware->validateCsrfTokens(except: ['dboard/*', 'dboard']);
    $middleware->encryptCookies(except: ['PHPSESSID', 'access_token', 'refresh_token']);
})
```

Replace `PHPSESSID` with the session name when the `name` option is set. When the prefix is not `/dboard`, adapt the
CSRF exemption.
