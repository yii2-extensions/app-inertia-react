# Cookbook

How to change a clone of this repository with `vendor/bin/scaffold`. To create an application from nothing, use the
commands of the [README](../README.md#create-your-own). Every command here ran as written, with PHP 8.5; on PHP 8.6, add
`--ignore-platform-req=php` to every Composer command.

## Change the web server

After the steps of [Run this application](../README.md#run-this-application), replace `nginx` with another layer:

```bash
docker compose down
vendor/bin/scaffold add yii2-framework/starter-runtime --layer=apache --yes
composer update --lock
vendor/bin/scaffold prune --force
docker compose up --detach --wait
```

- `docker compose down` goes first: the `web` container of `nginx` is not part of the other layers and would keep
  port 8080.
- `add` replaces the layer of the group `runtime` and keeps the others, such as `vscode`.
- `apache` and `franken-php` need `composer update --lock`. `franken-php-worker` and `road-runner` require packages, so
  they need `composer update`, and `road-runner` a PHP with the `sockets` extension.
- `prune --force` deletes the files only the old layer shipped, here `docker/nginx/default.conf`.

## Switch the frontend

`inertia-vue` replaces the React pages with Vue pages and requires the same packages, so a lock refresh is enough:

```bash
vendor/bin/scaffold add yii2-framework/starter-frontend --layer=inertia-vue --yes
composer update --lock
vendor/bin/scaffold prune --force
```

`bootstrap` replaces Inertia with Bootstrap 6 views and requires other packages, so it needs `composer update`:

```bash
vendor/bin/scaffold add yii2-framework/starter-frontend --layer=bootstrap --yes
composer update
vendor/bin/scaffold prune --force
```

- Composer runs npm again, so `package.json` follows the new layer, and `npm run build` builds the client when the layer
  has a build script.
- `prune --force` deletes the files only `inertia-react` shipped, such as the React pages and, with `bootstrap`,
  `vite.config.js`.

## Add other layers

The same command adds a layer of another group. Start the containers again afterwards with
`docker compose up --detach --wait`.

| To get                       | Layer                                    | Then run                                       |
| ---------------------------- | ---------------------------------------- | ---------------------------------------------- |
| A PHP extension in the image | `memcached`, `mongodb`, `soap` or `yaml` | `composer update --lock`                       |
| Xdebug on every request      | `xdebug-request`                         | `composer update --lock`                       |
| PhpStorm instead of VS Code  | `phpstorm`                               | `composer update --lock`, then `prune --force` |

```bash
vendor/bin/scaffold add yii2-framework/starter-runtime --layer=yaml --yes
composer update --lock
```

- An extension is built into the image at the next `docker compose up`; several extension layers can be added.
- With `xdebug-request` and no IDE listening, Xdebug waits 200 ms at every request.
- `phpstorm` writes `.idea/php.xml` with the server `app` mapped to `/app`. `prune` keeps `.vscode/extensions.json` when
  an earlier `add` rewrote it; delete it by hand.

The guides of [Starter Frontend](https://yii2-framework.github.io/docs/development-tools/starter-frontend/) and
[Starter Runtime](https://yii2-framework.github.io/docs/development-tools/starter-runtime/) describe each layer.

## What `yii2-extensions/app-inertia-react` had that the layers do not

- The Codeception unit, functional and acceptance suites, PHPStan, ECS, Rector and Composer Require Checker, and the
  workflows that ran them.
