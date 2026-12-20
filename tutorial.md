# Zero-Downtime Deployments for PHP Applications with Deployer

Every PHP developer knows the nervous version of deploying: upload the changed files over the live site, refresh the page, and hope nothing breaks halfway through the copy. For a few seconds the site runs a mix of old and new code. If the upload stalls, it runs that mix for much longer. There is a calmer way to work, and it does not need a container platform or a paid pipeline service. Deployer, a deployment tool written in PHP, gives any application the release structure that large platforms use internally: every version gets its own directory, and switching versions is a single atomic step.

This tutorial sets up that workflow for a plain PHP application. The same file also drives framework projects — Deployer ships recipes for Laravel, Symfony, WordPress, and others — but nothing here depends on a framework, so the moving parts stay visible.

## How a zero-downtime deployment works

Deployer keeps three things inside one deployment directory on your server:

```
/var/www/billing-api/
├── releases/     one subdirectory per deployed version
├── shared/       files and directories every version uses
└── current       a symlink pointing at the live release
```

When you deploy, Deployer clones your repository into a new subdirectory under `releases/`, installs the Composer dependencies there, and links in the shared files. Your web server never reads from `releases/` directly. It reads from `current`, and `current` is a symbolic link. Only when the new release is complete does Deployer repoint that link. Repointing a symlink is atomic, so a visitor always sees one whole version of the site, never a blend of two. Rolling back is the same trick in reverse: point the link at the previous release.

## What you need

- A PHP application in a Git repository your server can read.
- A Linux server with SSH access, Git, PHP, and Composer installed, and a web server (Nginx or Apache) you can point at a directory.
- A user on the server, called `deploy` here, that can log in with an SSH key and write to the deployment directory.
- PHP 8.3 or newer on your own machine, which runs Deployer 8.

The examples deploy a small application called `billing-api`. Substitute your own repository address, server address, and paths as you go.

## Prepare the server

Deployer needs very little on the server: a user to log in as, and a directory that user owns. On a Debian or Ubuntu server, as an administrator:

```bash
sudo adduser deploy
sudo mkdir -p /var/www/billing-api
sudo chown deploy:deploy /var/www/billing-api
```

Add your public SSH key to `/home/deploy/.ssh/authorized_keys` so you can log in as `deploy` without a password — Deployer cannot answer password prompts in the middle of a deployment. The `deploy` user also needs read access to your Git repository. If the repository is private, generate a key pair for the `deploy` user on the server and register the public half as a read-only deploy key on the repository. That keeps the server able to fetch code and able to do nothing else with it.

Everything else — Nginx, PHP-FPM, your database — stays exactly as it is. The only configuration change comes later, when the web server's document root moves to the `current` symlink.

## Install Deployer

Deployer lives in your project as a development dependency, so everyone on the team deploys with the same version:

```bash
composer require deployer/deployer --dev
vendor/bin/dep init
```

The `init` command asks which kind of project you have and writes a starter `deploy.php`. For a framework application, pick the matching recipe. For a plain application, choose the common recipe — or skip the questions and write the file yourself, as the next section does.

## Write the deploy.php file

Everything Deployer does is described in one file, `deploy.php`, in your project root:

```php
<?php
namespace Deployer;

require 'recipe/common.php';

set('application', 'billing-api');
set('repository', 'git@github.com:example/billing-api.git');
set('branch', 'main');
set('keep_releases', 5);

add('shared_files', ['.env']);
add('shared_dirs', ['var/log', 'public/uploads']);
add('writable_dirs', ['var/log', 'public/uploads']);

host('production')
    ->setHostname('203.0.113.10')
    ->setRemoteUser('deploy')
    ->setDeployPath('/var/www/billing-api')
    ->setIdentityFile('~/.ssh/id_ed25519');

after('deploy:failed', 'deploy:unlock');
```

Four ideas carry the whole file:

**The recipe.** `recipe/common.php` supplies the standard deployment tasks. A Laravel project would load `recipe/laravel.php` instead, which adds the framework's own steps — migrations and the config, route, and view caches — and already treats `.env` and `storage` as shared.

**Shared files and directories.** Anything listed in `shared_files` or `shared_dirs` lives once, under `shared/`, and is linked into every release. That is where your `.env` file belongs: create it once at `/var/www/billing-api/shared/.env` on the server and every future release reads the same copy. Uploaded files and logs belong here too, so a new release never starts with an empty uploads folder.

**Writable directories.** The web server runs as a different user than `deploy`, so the directories it writes to — logs, cache, uploads — are listed in `writable_dirs`, and Deployer sets their permissions during each deployment. Deployer learns the web server's user name by looking for the web server among the server's running processes. On a fresh server where the web server is not running yet, that lookup fails and the deployment stops with "Can't detect http user name." Name the user yourself in the host block, with `->set('http_user', 'www-data')`, and the step runs either way.

**The host.** One block per server. `deploy_path` is the directory that will hold `releases/`, `shared/`, and `current`. Add a second block with a different name, hostname, and path when you want a staging server; the rest of the file stays the same.

The last line is a safety net. Deployer locks the deployment directory while it works so two deployments cannot collide; if one fails, this line releases the lock instead of leaving it behind for the next run to trip over.

## Run your first deployment

Point your web server's document root at `/var/www/billing-api/current` — or at `current/public` if your application keeps its web entry point in a `public` folder — then deploy:

```bash
vendor/bin/dep deploy production
```

Deployer connects over SSH and works through its task list. In order, it prepares the directory structure, takes the lock, clones the `main` branch into a fresh release directory, links the shared files and directories in, adjusts the writable directories, runs `composer install` inside the release, and finally repoints the `current` symlink. If anything is unclear about what happened, run the same command with `-v` to watch each task as it executes; a deployment you can read is a deployment you can debug. Run it a second time and watch the difference: a second release directory appears, the site keeps serving the first one until the second is fully built, and the symlink flips at the end.

Because the whole release is prepared before the switch, a failure midway — a Composer error, a failed test you add as a task — leaves the live site untouched. Fix the problem and deploy again.

## Roll back in one command

A bad release is no longer an emergency:

```bash
vendor/bin/dep rollback production
```

Rollback repoints `current` at the previous release. It takes seconds, because the previous release is still on disk, complete with its dependencies. `keep_releases` controls how many old releases are kept; the cleanup step at the end of each successful deployment removes the rest, so five is a comfortable default.

One honest limit: rollback moves code, not data. It does not undo database migrations. Keep migrations backward compatible — add the new column in one release, start using it, remove the old column in a later release — and rollback stays safe.

## See what is live

There is no dashboard to consult, and none is needed. The server itself answers:

```bash
ls /var/www/billing-api/releases
readlink /var/www/billing-api/current
```

The first lists every release still on disk, newest last; the second prints the release the symlink points at, which is the version your visitors are running. After a rollback, run the second command again and watch it point one release back. This plainness is worth appreciating: the state of the deployment is ordinary files and one symlink, inspectable with the tools already on the server, and nothing about it is hidden inside the tool.

## Make it yours: add one task

A Deployer recipe is a list of tasks, and your own tasks slot into the same list. This one requests the homepage once after each deployment, so the first real visitor never pays the cost of a cold cache:

```php
task('deploy:warm', function () {
    run('curl -s -o /dev/null https://example.com');
});
after('deploy:symlink', 'deploy:warm');
```

A task is a name and a function; `run()` executes a command on the server, and `before()` and `after()` attach your task to any step of the built-in flow. The same pattern clears an application cache after the switch, notifies a chat room, or runs a health check that rolls the deployment back if the site does not answer. Start with one small task. It is the quickest way to learn the tool, and it is how a stock recipe becomes your deployment process rather than a generic one.

## Deploy automatically from GitHub Actions

Once deploying is one command, a pipeline can run it for you. This workflow deploys the `main` branch on every push:

```yaml
name: Deploy

on:
  push:
    branches: [ main ]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Set up PHP
        uses: shivammathur/setup-php@v2
        with:
          php-version: '8.3'

      - name: Install project dependencies
        run: composer install --no-interaction

      - name: Write the SSH key
        run: |
          mkdir -p ~/.ssh
          echo "${{ secrets.SSH_PRIVATE_KEY }}" > ~/.ssh/id_ed25519
          chmod 600 ~/.ssh/id_ed25519
          ssh-keyscan -H 203.0.113.10 >> ~/.ssh/known_hosts

      - name: Deploy
        run: vendor/bin/dep deploy production
```

Store the private key as a repository secret named `SSH_PRIVATE_KEY`. The matching public key goes in the `deploy` user's `authorized_keys` on the server, and that user should be able to read the repository — a read-only deploy key on the repository is the tidy way to arrange it. The key lands at `~/.ssh/id_ed25519` on the runner, which is exactly the identity file `deploy.php` already names, so the same file works locally and in the pipeline with no changes.

The pipeline is also the right place for your test suite: add a step that runs it after the dependency install and before the deploy step. A failing suite then stops the workflow while the live site is still serving the previous release, which is the whole point of the exercise — problems surface where they are cheap, on the build machine, instead of where they are expensive, on the server in front of your visitors. Deployments that only happen when the tests pass stop being an act of discipline and become simply how the system works.

## Three problems worth knowing about

**The site serves old code after a deploy.** PHP-FPM with OPcache enabled can keep the previous release's files in its cache after the symlink flips. Reload PHP-FPM at the end of the deployment. Add a small task and hook it after the symlink step:

```php
task('deploy:reload-fpm', function () {
    run('sudo systemctl reload php8.3-fpm');
});
after('deploy:symlink', 'deploy:reload-fpm');
```

Adjust the service name to your server's PHP version, and give the `deploy` user permission to run only that command without a password, rather than general administrator rights.

**Permissions errors in shared directories.** If the application cannot write to a shared directory, it is almost always an ownership question: the files belong to `deploy`, the web server writes as another user. That is what `writable_dirs` is for — make sure every directory the application writes to is listed there, including cache directories your framework creates inside the release.

**The wrong PHP runs on the server.** Servers with several PHP versions installed can hand Deployer the wrong one. Set it explicitly in the host block with `->set('bin/php', '/usr/bin/php8.3')`, and likewise `bin/composer` if Composer needs a specific interpreter.

## Where to go next

With one file you now have repeatable, reversible deployments: add a staging host, deploy it from the same file, and production stops being the first place new code runs. Nothing about the setup is exotic, and that is its strength — every piece of it is a standard tool doing a standard job, arranged so that the risky moment in a deployment shrinks to a single symlink changing its target. From there, Deployer grows by tasks — run your test suite before the symlink step, send a message to your team chat after a successful deployment, or clear a cache — each one a few lines in the same `deploy.php`. The release structure underneath never changes, and neither does the habit that makes deployments boring in the best way: build the new version completely, then switch.
