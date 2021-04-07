Here are some example deployment manifests I've tested myself to try out.

The [Awesome Akash](https://github.com/ovrclk/awesome-akash) repository has a lot more examples, and my [Akash Hello World](https://github.com/tombeynon/akash-hello-world) tutorial can help you setup your own Docker image if needed.

* [Hello world](#hello-world)
* [Wordpress](#wordpress)
* [Cosmos node](#cosmos-node)
* [Monero miner](#monero-miner)

## Hello world

https://github.com/tombeynon/akash-hello-world

```
---
version: "2.0"

services:
  web:
    image: tombeynon/akash-hello-world:release-v0.1.1
    expose:
      - port: 80
        as: 80
        accept:
          #- akashhw.tombeynon.co.uk
        to:
          - global: true

profiles:
  compute:
    web:
      resources:
        cpu:
          units: 0.5
        memory:
          size: 512Mi
        storage:
          size: 512Mi
  placement:
    dcloud:
      attributes:
        host: akash
      signedBy:
        anyOf:
          - "akash1365yvmc4s7awdyj3n2sav7xfx76adc6dnmlx63"
      pricing:
        web:
          denom: uakt
          amount: 1

deployment:
  web:
    dcloud:
      profile: web
      count: 1
```

## Wordpress

Follow this brilliant guide from [@smsirag](https://twitter.com/smsirag)

https://decentralize.sirags.us/?p=69

```
---
 version: "2.0"
 services:
   db:
     image: mysql/mysql-server:latest
     env:
       - MYSQL_ROOT_PASSWORD=notmypw
       - MYSQL_DATABASE=DBNAME#1
       - MYSQL_USER=DBUSER#1
       - MYSQL_PASSWORD=notmypw
     expose:
       - port: 3306
         to:
           - service: wordpress
   wordpress:
     depends-on:
       - db
     image: wordpress:latest
     env:
       - WORDPRESS_DB_HOST=db
       - WORDPRESS_DB_NAME=DBNAME#1
       - WORDPRESS_DB_USER=DBUSER#1
       - WORDPRESS_DB_PASSWORD=notmypw
       - WORDPRESS_TABLE_PREFIX=wp_
     expose:
       - port: 80
         accept:
           - YOURDOMAIN.COM
         to:
           - global: true

 profiles:
   compute:
     wordpress:
       resources:
         cpu:
           units: 1
         memory:
           size: 1Gi
         storage:
           size: 2Gi
     db:
       resources:
         cpu:
           units: 0.5
         memory:
           size: 512Mi
         storage:
           size: 512Mi
   placement:
     eastcoast:
       pricing:
         wordpress:
           denom: uakt
           amount: 5000
         db:
           denom: uakt
           amount: 5000
 deployment:
   wordpress:
     eastcoast:
       profile: wordpress
       count: 1
   db:
     eastcoast:
       profile: db
       count: 1
```

## Cosmos node

https://hub.docker.com/r/ryanhendricks/docker-cosmos

```
---
version: "2.0"

services:
  node:
    image: ryanhendricks/docker-cosmos:latest
    env:
      - MONIKER=nonamenode
      - CHAIN_ID=cosmoshub-3
      - GENESIS_URL=https://raw.githubusercontent.com/cosmos/launch/master/genesis.json
      - BOOTSTRAP=TRUE
      - PROMETHEUS=true
      - SEEDS='067041dc191225c016749d43b0c51964e74aded4@35:245:96:132:26656'
    expose:
      - port: 80
        as: 80
        to:
          - global: true

profiles:
  compute:
    node:
      resources:
        cpu:
          units: 2
        memory:
          size: 2Gi
        storage:
          size: 100Gi
  placement:
    dcloud:
      attributes:
        host: akash
      signedBy:
        anyOf:
          - "akash1365yvmc4s7awdyj3n2sav7xfx76adc6dnmlx63"
      pricing:
        node:
          denom: uakt
          amount: 20

deployment:
  node:
    dcloud:
      profile: node
      count: 1
```

## Monero miner

https://github.com/metal3d/docker-xmrig

```
---
version: "2.0"

services:
  miner:
    image: metal3d/xmrig:latest
    env:
      - POOL_URL=your pool url
      - POOL_USER=your monero address
      - POOL_PASS=optional pool pass
    expose:
      - port: 22
        as: 2212
        to:
          - global: true

profiles:
  compute:
    miner:
      resources:
        cpu:
          units: 2
        memory:
          size: 4Gi
        storage:
          size: 20Gi
  placement:
    dcloud:
      attributes:
        host: akash
      signedBy:
        anyOf:
          - "akash1365yvmc4s7awdyj3n2sav7xfx76adc6dnmlx63"
      pricing:
        miner:
          denom: uakt
          amount: 10

deployment:
  miner:
    dcloud:
      profile: miner
      count: 1
```