# Verdaccio

The local npm registry of leyyo, on `http://localhost:4873`: the `@leyyo` packages are published here,
everything else comes from npmjs through it.

`storage/` (the packages) and `config/htpasswd` (the users) stay on each machine and are never
committed. After a clone, create the user below and start the container.

## Create folder

```shell
mkdir -p verdaccio
```

```shell
cd verdaccio
```

```shell
mkdir -p config
```

```shell
docker run --rm httpd:2.4-alpine htpasswd -Bbn admin '<password>' > config/htpasswd
```

## Create config/config.yaml file
```yaml
storage: /verdaccio/storage

auth:
  htpasswd:
    file: /verdaccio/conf/htpasswd
    max_users: 100

uplinks:
  npmjs:
    url: https://registry.npmjs.org/

packages:
  '@*/*':
    access: $authenticated
    publish: $authenticated
    proxy: npmjs

  '**':
    access: $authenticated
    publish: $authenticated
    proxy: npmjs

server:
  listen: 0.0.0.0:4873

logs:
  - {type: stdout, format: pretty, level: http}

```

## Go back
```
cd ..
```

## Create docker-compose.yml
```yaml
version: '3'

services:
  verdaccio:
    image: verdaccio/verdaccio:latest
    container_name: verdaccio
    ports:
      - "4873:4873"
    volumes:
      - ./storage:/verdaccio/storage
      - ./config:/verdaccio/conf
    restart: always
```

## Start docker
```shell
docker-compose up -d
```

## Check service
- [http://localhost:4873](http://localhost:4873)

## Shift to Verdaccio (Global)
```shell
npm set registry http://localhost:4873
```

## Shift to Npmjs (Global)
```shell
npm set registry https://registry.npmjs.org/
```

## Check registry
```
npm config get registry
```

## Setting in project
```ini
# from Verdaccio
@leyyo:registry=http://localhost:4873

# from npm
registry=https://registry.npmjs.org/

```
