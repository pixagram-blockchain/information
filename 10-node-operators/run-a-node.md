# Run a Node

> **Status: Live.** For release 1.32.1 (`pixarex/pixacore:1.32.1`) and the `pixa-node-witness` repository, which names the node's service `pixacore`; up to 1.30.1 the service was `pixagram` and the image `pixadock/pixagram`. The commands were run on 2026-10-05 with 1.30.0. The start, the sync over P2P and the upgrade from 1.30.1 were run with 1.31.1 by the repository's own check on 2026-12-12; the log lines are quoted from the hived source.

A node is a copy of hived that downloads every block, checks it against the rules and keeps the chain's state. Run one to have your own endpoint, to answer your own queries, or as the base of a witness or an API node. This page sets up a node that follows the chain, explains its plugins and data, and covers replays, upgrades and errors.

| Kind of node | What it adds | Page |
|---|---|---|
| **Follower** | Nothing: it validates and stores the chain, and can answer queries on your machine | this page |
| **Witness** | The `witness` plugin, a signing key and a price feed | [Become a Witness](become-a-witness.md) |
| **API node** | Account history, PAF, the Pixamind indexer and a public gateway | [Run an API Node](run-an-api-node.md) |

## What you need

| | Follower or witness | API node |
|---|---|---|
| Processor | 2 vCPU | 4 vCPU |
| Memory | 4 GB | 16 GB |
| Disk | 50 GB SSD | 100 GB SSD |
| System | Linux on x86-64. The images are built for `linux/amd64` only; ARM machines cannot run them. | same |
| Software | Docker Engine with the Compose plugin, and git | same |
| Network | Port 2001/tcp open to the internet | Ports 80, 443, 2001 and 2002 |
| Clock | Synchronized by NTP | same |

The sizes are the repositories' recommendations. Their figures come from the pre-launch network: an API node used 5.4 GB of memory and 5.1 GB of chain data, and a witness node is estimated at 1.0 to 1.5 GB of memory and 0.4 GB of chain data. The chain grows with every block; the margin is for that growth.

## Prepare the server

**1. Install Docker** with Docker's own installer, then let your user run it:

```bash
curl -fsSL https://get.docker.com | sudo sh
sudo usermod -aG docker "$USER"
# log out and back in, then:
docker compose version
```

Expected output: `Docker Compose version` and a version number. These pages need 2.24.4 or newer; current releases are numbered 5.x.

**2. Check the clock.** A node decides when blocks are due from the system clock.

```bash
timedatectl | grep -E 'synchronized|NTP service'
```

Expected output:

```text
System clock synchronized: yes
              NTP service: active
```

If either line says otherwise, install a time daemon. Debian cloud images often ship without one.

```bash
sudo apt-get update && sudo apt-get install -y chrony
sudo systemctl enable --now chrony
```

For a witness the clock matters more; [Become a Witness](become-a-witness.md#check-the-clock-to-the-millisecond) shows how to measure it.

**3. Open port 2001/tcp** for peer-to-peer traffic, in your provider's firewall and in the server's own. The node also connects out to its seed nodes, the public API nodes on their port 2001. One that answers is enough; `api.pixagram.com:2001` is set in `config.ini`, the others in `docker-compose.yml`.

## Start a node that follows the chain

The `pixa-node-witness` repository is the smallest stack that joins the network. Without a witness name and key, its node follows the chain and produces nothing.

```bash
git clone https://github.com/pixagram-blockchain/pixa-node-witness.git pixa-node
cd pixa-node
grep 'image: pixarex/pixacore' docker-compose.yml
```

Expected output: the line `image: pixarex/pixacore:1.32.1`, indented. The service that runs it is called `pixacore`, after the node's repository. The directory that holds its data is still `pixagram/`.

Start only the node, not the price feed:

```bash
docker compose up -d pixacore
docker compose logs -f pixacore
```

Compose warns that `WITNESS_ACCOUNT` and `WITNESS_WIF` are not set. They configure the price feed, which a follower does not run; ignore the warnings.

What the log shows, in order (`<…>` stands for values that change):

```text
P2P adding seed node <address>:2001
Syncing Blockchain --- Got block: #<n> time: <time> producer: <witness> …
entering live mode
Got <n> transactions on block <n> by <witness> -- Block Time Offset: <ms> ms
```

The *Syncing* lines repeat until the node has every block. The chain is young, so this takes minutes. After `entering live mode`, one *Got … transactions* line arrives every 3 seconds. Press Ctrl+C to stop following the log; the node keeps running.

The node restarts by itself after a reboot (`restart: unless-stopped`).

## Query it from the same machine

The node's API listens on port 7777 inside Docker's network only. To query it from the host, create `docker-compose.override.yml` next to `docker-compose.yml`:

```yaml
services:
  pixacore:
    ports:
      - "127.0.0.1:7777:7777"
```

```bash
docker compose up -d pixacore
curl -s -X POST http://127.0.0.1:7777 -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","method":"condenser_api.get_dynamic_global_properties","params":[],"id":1}'
```

- **Compare** its `head_block_number` with the same call to `https://api.pixagram.com`. They should differ by a block or two at most.
- **Field names are Pixa's** from release 1.31: `pxs_balance`, not `hbd_balance`. A 1.30.1 node wrote Hive's names, and only the gateway of an API node renamed them ([why](../09-developers/differences-from-hive.md#talking-to-hived-directly)).
- **Keep `127.0.0.1:`** in the mapping. Without it, Docker publishes the port to the internet, past the server's own firewall.

## Choose the plugins

The `plugin` line of `pixagram/config.ini` decides what the node indexes and which calls it answers.

| Purpose | `plugin =` | What it adds |
|---|---|---|
| Follow the chain, broadcast, produce blocks (the `pixa-node-witness` repository) | `witness database_api condenser_api network_broadcast_api` | Chain state and broadcasting. `witness` produces nothing without a name and key. |
| Use the [CLI wallet](cli-wallet.md) against your node | add `wallet_bridge_api` | The API the wallet needs. Starts without a replay. |
| Serve history and profiles (the `pixa-node-api` repository) | `metadata account_history_rocksdb account_history_api database_api account_by_key_api network_broadcast_api reputation_api market_history_api condenser_api block_api rc_api` | Account history, key lookups, profiles, reputation, the internal market |

- **Plugins with their own index need a replay.** `metadata`, `account_history_rocksdb`, `account_by_key`, `reputation` and `market_history` build indexes from the blocks. Adding one to a node that has already synced needs the replay below, or hived stops with ``Inconsistency occurs. A new index is created, but other indexes are found in `shared_memory_file` file. A replay is needed.``
- **Account history is most of the disk.** It measured 1.2 GB of a 1.57 GB data directory. A witness answers no history queries and should not load it.
- **Profiles need `metadata`.** Without it, account profiles read back empty.

## What the node keeps

The data directory is `pixagram/` in the repository, mounted into the container.

| Path | What it is | Back it up? |
|---|---|---|
| `pixagram/config.ini` | The node's settings, and on a witness its signing key | **Yes.** It cannot be rebuilt. |
| `pixagram/blockchain/block_log*` | Every block. The chain itself. | No; download it again. **Never delete it** on a node you keep. |
| `pixagram/blockchain/shared_memory.bin` | The current state, rebuilt from the block log by a replay | No |
| `pixagram/blockchain/*-rocksdb-storage` | Archived comments and, with the history plugin, account history | No |
| `pixagram/p2p/`, `pixagram/*.log` | Peer list and logs | No |

## Run it day to day

```bash
docker compose ps                    # what is running
docker compose logs -f pixacore      # follow the log; Ctrl+C stops following
docker compose restart pixacore      # after editing config.ini
docker compose down                  # stop; the data stays on disk
df -h . && du -sh pixagram/blockchain   # the chain only grows
```

## Replay and resync

**Replay** rebuilds the state from your own block log. Use it after adding an indexing plugin, or when hived reports `Error: Headblock and statefile are inconsistent, need to start hived with --replay-blockchain`.

```bash
docker compose down
rm -f pixagram/blockchain/shared_memory.bin
HIVED_EXTRA_ARGS=--replay-blockchain docker compose up -d pixacore
docker compose logs -f pixacore      # wait for "entering live mode"
docker compose up -d pixacore        # back to normal start-up arguments
```

On a node with account history, also remove `pixagram/blockchain/account-history-rocksdb-storage` and `pixagram/blockchain/comments-rocksdb-storage` before the replay.

**Resync** downloads the chain again from genesis. It keeps `config.ini`.

```bash
docker compose down
sudo rm -rf pixagram/blockchain pixagram/p2p pixagram/logs pixagram/*.log
docker compose up -d pixacore
```

## Upgrade to a new hived version

A new version arrives as a new image tag in the repository's `docker-compose.yml`. hived records its build in `shared_memory.bin` and refuses a state file written by another version, with `Blockchain config from shared memory file mismatch current version of app.` or, when the new version adds indexes as 1.32.1 does, with `Inconsistency occurs. A new index is created …`. The first start on the new image is therefore a forced replay of your block log:

```bash
git pull &&
grep 'image: pixarex/pixacore' docker-compose.yml && # must show the new tag
docker compose pull pixacore &&                      # the old node keeps running while the image downloads
docker compose down --remove-orphans &&              # stops the node, also under an earlier service name
HIVED_EXTRA_ARGS="--force-replay --exit-before-sync" docker compose run --rm --no-deps pixacore &&
docker compose up -d pixacore
```

The one-off container rebuilds the state and exits; the last line starts the node normally. On a witness end with `docker compose up -d` instead, because `down` has stopped the price feed as well. Paste the commands as one block: with `&&` a line runs only if the one before it worked. So if the pull fails, the old node keeps running and nothing has changed. At the end `docker compose ps` has to show the node as `Up`. Ctrl+C or a lost SSH connection during the replay leaves it off or restarting: then paste the block again.

**The move to 1.32.1, for hardfork 32.** Hardfork 32 is set for 2026-12-31 12:00 UTC ([Hardfork 32](../07-governance/hardfork-32.md#when-it-applies)). Every node needs 1.32.1 before it: a node on 1.31.1 stops at the hardfork. The steps are the ones above, and the new tag is `pixarex/pixacore:1.32.1`. A 1.32.1 node follows the old rules until the hardfork starts, so there is no reason to wait. The replay reads the block log on your own disk: for 3.3 million blocks it took one minute on a server with 4 cores, and up to three on a busy one, so a witness misses one to three blocks. `database_api.get_version` then answers `"blockchain_version":"1.32.1"`. You can go back to 1.31.1, also with one replay, until the hardfork, and not after it. After the hardfork the same steps bring back a node that has stopped. A node still on 1.30.1 goes straight to 1.32.1, and reads the two points on 1.31.1 below as well.

**The move to 1.31.1, for hardfork 31.** These are the steps for it. Hardfork 31 has been active since block 3,107,583 (2026-12-21 12:00 UTC), so a node still on 1.30.1 has stopped following the chain. It now goes straight to 1.32.1 with the same commands ([Hardfork 31](../07-governance/hardfork-31.md#when-it-applies)). Two things are particular to this release:

- **The service is renamed** from `pixagram` to `pixacore`. After `git pull` the compose file no longer has a service called `pixagram`, so `docker compose stop pixagram` finds nothing. `docker compose down --remove-orphans` is what stops the old container; without `--remove-orphans` it keeps running and holds port 2001. A script or a monitor that calls `docker compose … pixagram` or `docker logs witness_pixagram_container` has to say `pixacore` and `witness_pixacore_container`. So does a `docker-compose.override.yml` written for the old name, such as the one above for port 7777: head its section `pixacore:`, or Compose stops with `service "pixagram" has neither an image nor a build context specified`.
- **The replay takes about a minute** on two cores, for 2.8 million blocks. In the repository's check on 2026-12-12 a node running 1.30.1 followed the head of the chain again as 1.31.1 34 seconds after the upgrade began.

A node that already runs the 1.31.0 binaries takes 1.31.1 without a replay. Earlier moves went the same way: about 20 seconds of replay for hardfork 29, and the move to 1.30.0 for hardfork 30 (2026-10-07).

**If `git pull` stops with `Aborting`,** you have changed a file that the update also changes, usually `config.ini`, and nothing was updated. Do not continue with the old tag: take the change as described in [Become a Witness](become-a-witness.md#2-set-up-the-node), then run the commands again.

**Upgrade before a hardfork activates.** After activation, a node on an older version can no longer follow the chain ([Protocol Upgrades](../07-governance/protocol-upgrades.md#how-a-hardfork-activates)).

## When something is wrong

| You see | It means | Do this |
|---|---|---|
| `Permission denied` at start | The data directory is not owned by the container's user | `sudo chown -R 1000:1000 ./pixagram` |
| `Error: Headblock and statefile are inconsistent …` | The state file does not match the block log | [Replay](#replay-and-resync) |
| `Inconsistency in last irreversible block …`, and the node restarts again and again | A hard stop, such as a power loss or a killed Docker, on a node with account history: its stored history and its state file no longer end at the same block | `docker compose stop pixacore`, then the one-off replay `HIVED_EXTRA_ARGS="--force-replay --exit-before-sync" docker compose run --rm --no-deps pixacore`, then `docker compose up -d` |
| `Inconsistency occurs. A new index is created …` | The image changed version (1.31.1 to 1.32.1 gives this message), or a plugin was added, and the old state file was kept | After a version change the [forced replay](#upgrade-to-a-new-hived-version); after adding a plugin delete `shared_memory.bin`, then replay |
| `Blockchain config from shared memory file mismatch current version of app.` | The image changed version | The [forced replay](#upgrade-to-a-new-hived-version) |
| `no such service: pixagram` | The repository is at 1.31.1 or later, where the service is `pixacore` | Use `pixacore` in the command |
| `docker compose up -d` says port 2001 is already allocated | The container of the old service is still running | `docker compose down --remove-orphans`, then `docker compose up -d pixacore` |
| No *Syncing* lines, head block stuck at 0 | The node cannot reach a peer | Check that `p2p-seed-node = api.pixagram.com:2001` is in `config.ini` and that outbound port 2001 is open |
| `unable to parse private key` | A `private-key =` line is present but empty | Fill it in, or comment it out ([Become a Witness](become-a-witness.md#2-set-up-the-node)) |
| Disk almost full | The chain or the logs grew | Resize the volume. Never delete the block log. |

## Sources

- **Release 1.31.1:** the `pixa-node-witness` repository at commit [`c709729`](https://github.com/pixagram-blockchain/pixa-node-witness/tree/c709729f3431b6ace9c348c9f7e4c8cf238aa6cf): its [`README.md`](https://github.com/pixagram-blockchain/pixa-node-witness/blob/c709729f3431b6ace9c348c9f7e4c8cf238aa6cf/README.md#upgrading-to-1311-hardfork-31) (the upgrade and the renamed service), its [`docker-compose.yml`](https://github.com/pixagram-blockchain/pixa-node-witness/blob/c709729f3431b6ace9c348c9f7e4c8cf238aa6cf/docker-compose.yml), and its node check, [`.github/workflows/node-check.yml`](https://github.com/pixagram-blockchain/pixa-node-witness/blob/c709729f3431b6ace9c348c9f7e4c8cf238aa6cf/.github/workflows/node-check.yml), which starts the node from nothing and upgrades a running 1.30.1 node; both passed with `pixarex/pixacore:1.31.1` on 2026-12-12.
- **Repository** [`pixagram-blockchain/pixa-node-witness`](https://github.com/pixagram-blockchain/pixa-node-witness/tree/e3b88414f563e02beff7587a3722d076214652c3) at commit `e3b8841`: [`README.md`](https://github.com/pixagram-blockchain/pixa-node-witness/blob/e3b88414f563e02beff7587a3722d076214652c3/README.md) (sizing, clock, ports, replay, upgrade), [`docker-compose.yml`](https://github.com/pixagram-blockchain/pixa-node-witness/blob/e3b88414f563e02beff7587a3722d076214652c3/docker-compose.yml) and [`pixagram/config.ini`](https://github.com/pixagram-blockchain/pixa-node-witness/blob/e3b88414f563e02beff7587a3722d076214652c3/pixagram/config.ini).
- **API node plugins:** [`pixa-node-api/pixagram/config.ini`](https://github.com/pixagram-blockchain/pixa-node-api/blob/4a271e879818b194ffbef57b8efc5744151017c4/pixagram/config.ini) and its [README](https://github.com/pixagram-blockchain/pixa-node-api/blob/4a271e879818b194ffbef57b8efc5744151017c4/README.md) at commit `4a271e8`.
- **Log lines,** at commit [`48f75a2`](https://github.com/pixagram-blockchain/pixacore/tree/48f75a28840c24e5a5b42ccb4f94dc8668ecb443): *Syncing* and *entering live mode* in [`chain_plugin.cpp:686-687`](https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/plugins/chain/chain_plugin.cpp#L686-L687) and [1991-1997](https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/plugins/chain/chain_plugin.cpp#L1991-L1997); *Got … transactions* in [`p2p_plugin.cpp:169`](https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/plugins/p2p/p2p_plugin.cpp#L169); the replay options in [`chain_plugin.cpp:1518-1525`](https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/plugins/chain/chain_plugin.cpp#L1518-L1525); the state-file errors in [`database_exceptions.hpp:90-91`](https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/chain/include/hive/chain/database_exceptions.hpp#L90-L91) and [`chainbase.hpp:1416`](https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/chainbase/include/chainbase/chainbase.hpp#L1416).
- **Tests on 2026-10-05:** the image's platforms (`docker buildx imagetools inspect`); the stack above started with the override, answering on `127.0.0.1:7777`; `wallet_bridge_api` added to a started node without a replay.
