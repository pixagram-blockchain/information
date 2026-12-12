# Run an API Node

> **Status: Live.** For the `pixa-node-api` repository at commit `669f60a`: the node and HAF 1.31.1, the release for hardfork 31, and Pixamind 1.0.0, the indexer that replaces Hivemind. Its services are named after their repositories; up to 1.30.1 they were `pixagram`, `pixagram_haf` and `hivemind_*`. API nodes that still run 1.30.1 have to move before 2026-12-21 12:00 UTC ([below](#upgrade-to-1311-for-hardfork-31)). The repository's own check started this stack from nothing and upgraded a running 1.30.1 stack on 2026-12-12. On that day `api.pixagram.com` and `api.pixtopia.net` still ran 1.30.1 (`database_api.get_version`).

An API node serves the chain to apps: balances, history, feeds, communities. The Pixagram app works only through API nodes, so each new one adds capacity and a place to fail over to, and a node near its users makes the app faster for them. This page sets one up, explains what each part does, and covers its ports, upgrades and the gateway's behaviour. An API node produces no blocks; for that, see [Become a Witness](become-a-witness.md).

## What the stack runs

```text
Internet → Caddy (TLS) → Jussi (routing, renames) → hived  (chain calls)
                                                  → Pixamind (social and NFT calls) ← HAF (hived + PostgreSQL)
```

| Service | Image | Job |
|---|---|---|
| `pixacore` | `pixarex/pixacore:1.31.1` | hived with the chain API plugins and account history |
| `haf` | `pixarex/haf:1.31.1` | A second hived that writes every block into PostgreSQL |
| `pixamind_setup` | `pixarex/pixamind:1.0.0` | Creates the indexer's schemas and roles, once |
| `pixamind_sync` | `pixarex/pixamind:1.0.0` | Indexes blocks from HAF |
| `pixamind` | `pixarex/pixamind:1.0.0` | Serves `bridge.*`, `follow_api.*`, `tags_api.*`, and Pixamind's own `pixamind_*` namespaces, the NFTs among them |
| `jussi` | `openresty/openresty:alpine` | Routes each call and renames fields ([Differences from Hive](../09-developers/differences-from-hive.md#the-public-api)) |
| `ssl-proxy` | `caddy:alpine` | TLS, certificates, compression |
| `init_permissions` | `alpine:3.20` | Fixes file ownership, once |

Each of the first five services is named after the repository its image is built from: [`pixacore`](https://github.com/pixagram-blockchain/pixacore), [`haf`](https://github.com/pixagram-blockchain/haf) and [`pixamind`](https://github.com/pixagram-blockchain/pixamind). Two older names remain on purpose. The data directories are still `pixagram/` and `pixagram-haf/`, because they hold the block log and the database of nodes that are running. And inside PostgreSQL Pixamind keeps Hivemind's role, `hivemind`, and its schemas, `hivemind_app` and `hivemind_endpoints`, so that Hivemind's clients and tools still work.

[Chain Architecture](../09-developers/chain-architecture.md) explains how a call travels through them.

## Size the server

**Recommended: 4 vCPU, 16 GB of memory, 100 GB SSD,** on Linux x86-64 ([Run a Node](run-a-node.md#what-you-need)). On the pre-launch network the stack used 5.4 GB of memory and 0.21 vCPU when idle, 2.46 vCPU at peak during the first sync, and about 15 GB of disk with its images.

**Retune PostgreSQL below about 24 GB of memory.** HAF ships PostgreSQL configured for Hive's full chain, with 16 GiB of shared buffers, and PostgreSQL does not start if it cannot reserve them. The repository has an override directory, mounted and read last; [Set it up](#set-it-up) creates the file there before the first start.

## Before you start

1. **Prepare the server** as in [Run a Node](run-a-node.md#prepare-the-server): Docker, a synchronized clock.
2. **Open ports** 80, 443, 2001 and 2002 (TCP) in your provider's firewall.
3. **Point a name at the server.** At your domain registrar, create an A record such as `api.example.com` with the server's IPv4 address, and wait until it resolves:

   ```bash
   dig +short api.example.com
   ```

   Expected output: the server's address. Caddy requests a certificate as soon as it starts, and failed requests count against the domain's limits at Let's Encrypt.

## Set it up

```bash
git clone https://github.com/pixagram-blockchain/pixa-node-api.git
cd pixa-node-api

echo 'SITE_ADDRESS=api.example.com' > .env
chmod 600 .env
```

If the server has less than about 24 GB of memory, retune PostgreSQL now ([why](#size-the-server)); raise the values in proportion on a larger machine:

```bash
cat > pixagram-haf/haf_postgresql_conf.d/local.conf <<'EOF'
shared_buffers = 2GB
effective_cache_size = 4GB
maintenance_work_mem = 512MB
EOF
```

Then start everything:

```bash
docker compose up -d
docker compose logs -f haf
```

- **Without `SITE_ADDRESS`** Caddy serves plain HTTP on port 80 and requests no certificate. The default is deliberate: a template that names a real domain would make every unedited copy request certificates it cannot obtain.
- **The first sync** pulls the chain over P2P twice, once for hived and once for HAF, and indexes it into PostgreSQL and Pixamind. In the repository's check both nodes followed the head 8 to 15 minutes after the start, and the indexer within the next minute.
- **`pixamind_setup` runs once** and must exit with code 0 before `pixamind_sync` and `pixamind` start. Do not restart the stack while it runs.
- **Jussi may restart for up to a minute** after a cold start. It looks up Pixamind's address when it loads its configuration and fails while Pixamind is still starting; its restart policy brings it back.

## Close the local ports

`docker-compose.yml` publishes four ports meant for the machine itself on **every** interface: hived's HTTP (7777), Pixamind (7778), HAF's HTTP (7779) and HAF's websocket (8092). Docker writes its own firewall rules, so the server's firewall (`ufw`, for example) does not close them. Either block them in your provider's firewall, or bind them to the machine itself with `docker-compose.override.yml`:

```yaml
services:
  pixacore:
    ports: !override
      - "127.0.0.1:7777:7777"
      - "2001:2001"
  haf:
    ports: !override
      - "127.0.0.1:7779:7778"
      - "127.0.0.1:8092:8092"
      - "2002:2002"
  pixamind:
    ports: !override
      - "127.0.0.1:7778:8080"
```

```bash
docker compose up -d
```

`!override` replaces the port list instead of adding to it, and needs Docker Compose 2.24.4 or newer. An override file is not tracked by git, so `git pull` leaves it alone. For the same reason an override written before 1.31.1 still names `pixagram`, `pixagram_haf` and `hivemind`: rename its services as above when you upgrade, or Compose stops with an error about a service that has no image.

| Port | Open to | Purpose |
|---|---|---|
| 80, 443 | everyone | The public API, and certificate renewal |
| 2001 | everyone | hived's peers |
| 2002 | everyone | HAF's peers |
| 7777, 7778, 7779, 8092 | this machine only | Direct access to hived, Pixamind and HAF, bypassing the gateway |

## Check that it serves

From any machine:

```bash
# the chain layer
curl -s -X POST https://api.example.com -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","method":"condenser_api.get_dynamic_global_properties","params":[],"id":1}'

# the social layer
curl -s -X POST https://api.example.com -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","method":"bridge.get_ranked_posts","params":{"sort":"created","tag":"","limit":1},"id":1}'
```

- The first call's `head_block_number` should match `https://api.pixagram.com` within a block or two, and its fields should read `current_pxs_supply`, not `current_hbd_supply`.
- The second call should return one post. It returns an empty list for a few seconds after the indexer has reached the head.
- A third call shows that Pixamind answers through the gateway:

  ```bash
  curl -s -X POST https://api.example.com -H 'Content-Type: application/json' \
    -d '{"jsonrpc":"2.0","method":"pixamind_api.get_info","params":{},"id":1}'
  ```

  Expected output: a result whose `name` is `pixamind` and whose `version` begins with `1.0.0`. An answer `Could not find API pixamind_api` means the call reached hived: the gateway's configuration is older than 1.31.1.
- The indexer's own progress is in PostgreSQL, under the schema name Pixamind keeps from Hivemind. On a healthy node it equals the head block:

  ```bash
  docker compose exec haf psql -U haf_admin -d haf_block_log -tAc \
    'SELECT last_completed_block_num FROM hivemind_app.hive_state'
  ```

## What the gateway changes

From release 1.31 the node writes most of Pixa's field names itself. Jussi renames the Hive names that remain in responses, and renames Pixa's names back in requests, which the node still accepts under Hive's ([the full list](../09-developers/differences-from-hive.md#field-renames)). Two consequences matter to operators:

- **Clients expect the same API on every public node.** Change `jussi/nginx.conf` through the repository, so that every node changes together, not on one node alone.
- **The renames apply to the whole body, text included.** Until that is fixed, a transaction whose text contains a renamed name fails to broadcast through any node running this gateway ([known issue](../09-developers/differences-from-hive.md#known-issue-renames-inside-text)).

## Run it day to day

```bash
docker compose ps                         # all long-running services should be "running"
docker compose logs -f pixamind_sync      # indexing progress
docker compose restart jussi              # if bridge.* calls return 502
```

- **After a reboot** every long-running service starts again by itself (`restart: unless-stopped`). `init_permissions` and `pixamind_setup` stay stopped; they run once.
- **Keep `.env` and the data directories out of git.** The repository's `.gitignore` covers them; the data directories hold your peer list and logs.
- **If `Permission denied` appears at start,** run the stack's own ownership fix again: `docker compose run --rm init_permissions`. Do not `chown` all of `./pixagram-haf` yourself: PostgreSQL's data in `pixagram-haf/haf_db_store` must keep its own owner, and the fix leaves it alone.

## Upgrade

A new hived version needs a replay of the consensus node, and HAF and the indexer rebuilt from scratch, because HAF cannot replay into a database that already holds blocks. The whole chain resyncs in minutes. Pull the new images first, while the old stack still serves, and stop it only afterwards.

### Upgrade to 1.31.1 for hardfork 31

Every API node has to make this move before 2026-12-21 12:00 UTC: a node left on 1.30.1 stops at the hardfork ([Hardfork 31](../07-governance/hardfork-31.md#when-it-applies)). Until the hardfork applies, a 1.31.1 node follows today's rules, so there is no reason to wait. The move changes four things at once: the images, the indexer (Pixamind replaces Hivemind), the gateway's routes, and the services' names.

```bash
git pull                                   # the 1.31.1 images, Pixamind, the new service names and routes

# 1. the new images, while the old stack still serves. If this fails, stop here: nothing has changed
docker compose pull

# 2. stop the whole stack. --remove-orphans is what stops the services under their old names
docker compose down --remove-orphans

# 3. hived: rebuild the state from the block log (about a minute)
HIVED_EXTRA_ARGS="--force-replay --exit-before-sync" docker compose run --rm --no-deps pixacore

# 4. HAF and Pixamind: drop their derived data; they sync again together
sudo rm -rf pixagram-haf/haf_db_store pixagram-haf/blockchain pixagram-haf/logs pixagram-haf/p2p

# 5. start everything
docker compose up -d
```

- **`down --remove-orphans` matters.** After `git pull` the compose file no longer has the services `pixagram`, `pixagram_haf` and `hivemind_*`, so `docker compose stop pixagram` finds nothing. Without `--remove-orphans` the old containers keep running and hold the ports.
- **The repository's new name asks nothing of you.** It was named `pixagram-node` until December 2026. `git pull` in a clone made under that name works as before, because GitHub redirects it. Keep the directory under the name it has: Compose names the stack's network and the two volumes that hold the TLS certificate after it, so under another name Caddy would start without its certificate. `git remote set-url origin https://github.com/pixagram-blockchain/pixa-node-api.git` points the clone at the new name.
- **The API is away for about a quarter of an hour.** In the repository's check on 2026-12-12, a stack running 1.30.1 and Hivemind served posts again as 1.31.1 and Pixamind 13 minutes after the upgrade began, on a four-core runner.
- **Jussi needs no restart** after these steps, because it starts with the stack. It needs one only when Pixamind's container is recreated while Jussi keeps running: it then answers 502 on `bridge.*` until `docker compose restart jussi`.
- **The `rm -rf` line keeps** `pixagram-haf/haf_postgresql_conf.d/` and your `local.conf`. The data directories keep their names.
- **Change what calls the old names**: scripts, cron jobs, monitoring and any `docker-compose.override.yml`. The containers are now `pixacore_container`, `haf_container`, `pixamind_setup`, `pixamind_sync_container` and `pixamind_container`.

Then run the three calls of [Check that it serves](#check-that-it-serves). Clients see the same answers as before, with two fields added to every post, `nft_minted` and `promoted`.

## Get listed

Once both checks pass, ask the maintainers to add your node to the app's node list ([`DEFAULT_NODES`](https://github.com/pixagram-blockchain/pixagram-ui-dev/blob/ca1d15762b52ec08f33c69ca9afa34bb78c0df52/src/js/utils/constants.js#L94)), and name it on your witness page if you run one. A node in a region the others do not cover, such as Africa or South Asia on 2026-10-05, helps users there most.

## Sources

- **Release 1.31.1:** the `pixa-node-api` repository at commit [`669f60a`](https://github.com/pixagram-blockchain/pixa-node-api/tree/669f60a117d6c78652d55ca86902c5643b91f23c), 2026-12-12: its [`README.md`](https://github.com/pixagram-blockchain/pixa-node-api/blob/669f60a117d6c78652d55ca86902c5643b91f23c/README.md) (the services, the upgrade), [`docker-compose.yml`](https://github.com/pixagram-blockchain/pixa-node-api/blob/669f60a117d6c78652d55ca86902c5643b91f23c/docker-compose.yml), [`jussi/nginx.conf`](https://github.com/pixagram-blockchain/pixa-node-api/blob/669f60a117d6c78652d55ca86902c5643b91f23c/jussi/nginx.conf) (the routes to Pixamind) and its stack check, [`.github/workflows/stack-check.yml`](https://github.com/pixagram-blockchain/pixa-node-api/blob/669f60a117d6c78652d55ca86902c5643b91f23c/.github/workflows/stack-check.yml), whose two jobs passed with the 1.31.1 images on 2026-12-12: the stack from nothing, and the upgrade of a running 1.30.1 stack. Pixamind's move from Hivemind: [`docs/pixamind/MIGRATION.md`](https://github.com/pixagram-blockchain/pixamind/blob/42507df/docs/pixamind/MIGRATION.md).
- **Repository** [`pixagram-blockchain/pixa-node-api`](https://github.com/pixagram-blockchain/pixa-node-api/tree/4a271e879818b194ffbef57b8efc5744151017c4) at commit `4a271e8`: [`README.md`](https://github.com/pixagram-blockchain/pixa-node-api/blob/4a271e879818b194ffbef57b8efc5744151017c4/README.md) (sizing, PostgreSQL, setup, verification, restarts, upgrade), [`docker-compose.yml`](https://github.com/pixagram-blockchain/pixa-node-api/blob/4a271e879818b194ffbef57b8efc5744151017c4/docker-compose.yml) (services and published ports), [`ssl-proxy/Caddyfile`](https://github.com/pixagram-blockchain/pixa-node-api/blob/4a271e879818b194ffbef57b8efc5744151017c4/ssl-proxy/Caddyfile) and [`jussi/nginx.conf`](https://github.com/pixagram-blockchain/pixa-node-api/blob/4a271e879818b194ffbef57b8efc5744151017c4/jussi/nginx.conf).
- **Override syntax:** Docker's [Merge Compose files](https://docs.docker.com/reference/compose-file/merge/) (`!override` requires Compose 2.24.4); the override above checked with `docker compose config` on 2026-10-05.
- **Public nodes:** the gateway's renames, request limit, compression and method list, compared on all six on 2026-10-05; locations from the app's node list.
