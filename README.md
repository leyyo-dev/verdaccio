# Verdaccio

_The local npm package registry used for Leyyo development._

The local npm registry of leyyo, on `http://localhost:4873`. Only leyyo's own packages live here
(`config/config.yaml`); every other package comes from npmjs.org directly.

`storage/` (the packages) and `config/htpasswd` (the users) stay on each machine and are never
committed.

## Set up

Start the registry, then open [http://localhost:4873](http://localhost:4873):

```shell
docker compose up -d
```

Send only leyyo's scopes to it, in `~/.npmrc`:

```ini
@leyyo:registry=http://localhost:4873
@velo:registry=http://localhost:4873
registry=https://registry.npmjs.org/
```

Add your own user; it also logs you in, which reading the packages needs too:

```shell
npm adduser --registry http://localhost:4873
```

It asks for a name, a password and an email address. Any address will do: the registry keeps only
the name and the hash of the password, in `config/htpasswd`. On another machine, or after a logout,
use `npm login --registry http://localhost:4873`.

Never make it the registry of everything (`npm set registry http://localhost:4873`): it does not
hold the packages of npmjs.org.

## A new registry is empty

Leyyo's packages are not on it until someone publishes them there, and it does not fetch them from
npmjs.org. So a team that uses them shares one registry instead of one on each machine:

- One machine runs it; the others skip `docker compose up` and write its address in place of
  `localhost` in `~/.npmrc` and in `npm adduser`:

  ```ini
  @leyyo:registry=http://<host>:4873
  ```

- With a registry of your own, publish the packages to it first: `leyyo publish` in each leyyo
  repository, `@leyyo/core` (leyyo/common-mono) before the others.

On a shared registry, stop new users once everyone has one (the last section).

## Another package

A new scope needs a block in `packages` of `config/config.yaml`, a line in `~/.npmrc` and a restart:

```shell
docker compose restart
```

## No more new users

Anyone who reaches the port may add a user (`max_users: 100`). When the registry is not only on
your own machine, set `max_users: -1` in `config/config.yaml` once everyone has one, and restart.
