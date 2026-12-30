# Become a Witness

> **Status: Live.** 21 witnesses scheduled on 2026-12-16; up to 21 elected, 1 required. For the `pixa-node-witness` repository with `pixarex/pixacore:1.32.1`, the release for hardfork 32, and `pixarex/bigmac-feed:v1.6.0`, since its pull request 9. A witness on 1.31.1 has to upgrade before 2026-12-31 12:00 UTC. One that still runs 1.30.1 has been off the chain since 2026-12-21 12:00 UTC and goes straight to 1.32.1 ([below](#upgrade-to-1321-for-hardfork-32)). Steps 1 to 4 were run on 2026-10-05 with 1.30.0; the feed's dry runs on 2026-12-16 with v1.6.0; the start and the upgrade of the node with 1.31.1 by the repository's check on 2026-12-12. Commands that need a registered witness were not run.

A witness runs a node that produces blocks in turn, publishes a price feed every hour and asks stakeholders for their votes. What witnesses decide, how they are elected and how they are paid is on [Witnesses and DPoS](../07-governance/witnesses-and-dpos.md). This page is the procedure: keys, node, registration, price feed and upkeep. pixa.org's [node operator guide](https://pixa.org/witness.html) walks through the same setup, together with an API node, from renting the server onward; this page pins the versions and gives the expected output of each step.

## What you commit to

- **A node that never sleeps.** Every block you miss is public and permanent in your `total_missed` count, and missed blocks are not paid.
- **An exact clock.** A slow clock costs the *next* witness its block ([below](#check-the-clock-to-the-millisecond)).
- **A price feed every hour.** Feeds older than 7 days stop counting.
- **Upgrades before hardforks.** After activation, a witness on an older version can no longer produce valid blocks ([Protocol Upgrades](../07-governance/protocol-upgrades.md)).
- **A public page.** Stakeholders vote for people they can identify: say who runs the node, where, and how to reach you.

## Before you start

- **A server** as in [Run a Node](run-a-node.md#what-you-need): 2 vCPU, 4 GB, 50 GB SSD, x86-64. Prefer a provider and a region the other witnesses do not use: a chain is only as resilient as its least diverse failure.
- **An account** with its **active key** at hand. Create it in the app if you have none ([Create an Account](../08-guides/create-an-account.md)).
- **A page** to register as your witness URL, for example a post on Pixagram.

## The two keys

| Key | Signs | Lives in |
|---|---|---|
| **Block-signing key**, new, made in step 1 | Blocks, and `witness_set_properties` updates to your witness's own settings (URL, price feed, parameter votes, and from hardfork 32 [your two lists of accounts](#your-two-lists-from-hardfork-32)). It cannot move funds. | `pixagram/config.ini` on the witness server |
| **Active key** of your account | The registration (`witness_update`), the price feed (`feed_publish`) and every transfer | Your password manager, and the feed's `.env` file |

- **Do not mix them up.** The active key in `config.ini` produces no blocks; the signing key in `.env` publishes no feed.
- **Guard both.** Whoever holds the signing key can produce blocks and change your witness's settings in your name. Whoever holds the active key can move your funds. Both files get `chmod 600`, and neither is ever committed or pasted into a chat.
- **The owner key never goes on a server.**

## 1. Create a signing key

Generate it offline, with the wallet inside the node image. Nothing is sent anywhere.

```bash
docker run --rm -it --entrypoint /home/hived/bin/cli_wallet pixarex/pixacore:1.32.1 -o
```

At the `new >>>` prompt, type:

```text
suggest_brain_key
```

Expected output (your values differ):

```json
{
  "brain_priv_key": "<16 words>",
  "wif_priv_key": "5…",
  "pub_key": "PIX…"
}
```

Type `exit` to leave the wallet. Store all three values with your other keys: `wif_priv_key` goes into `config.ini` in step 2, `pub_key` goes on chain in step 4, and the 16 words recreate both. More on the wallet: [CLI Wallet](cli-wallet.md).

## 2. Set up the node

```bash
git clone https://github.com/pixagram-blockchain/pixa-node-witness.git
cd pixa-node-witness
grep 'image: pixarex/pixacore' docker-compose.yml
```

Expected output: the line `image: pixarex/pixacore:1.32.1`, indented. The repository pins every image version. The node's service is called `pixacore`; its data directory is still `pixagram/`.

**Fill in `pixagram/config.ini`.** Near the end, two lines ship commented out, because hived stops with `unable to parse private key` when `private-key =` is present but empty. Open the file with `nano pixagram/config.ini`, remove the `#` from both lines and fill them in:

```ini
witness = "your-account"
private-key = 5…the wif_priv_key from step 1
```

**Protect the file.** It now holds the signing key, and git tracks it as a template. Mark it so that git leaves your copy alone:

```bash
chmod 600 pixagram/config.ini
git update-index --skip-worktree pixagram/config.ini
git ls-files -v pixagram/config.ini
grep -E '^(witness|private-key)[[:space:]]*=' pixagram/config.ini
```

Expected output: `S pixagram/config.ini`, then your two lines.

- **With the mark,** `git status` no longer lists the file, `git add` refuses it, and `git reset --hard` keeps your copy.
- **Without it,** `git reset --hard` replaces your copy with the template. hived reads the file only when it starts, so the node keeps producing until its next restart, perhaps days later, and then stops.
- **When the template changes upstream,** `git pull` stops with `Aborting` and updates nothing, image versions included. Take the change this way, which keeps your key out of git:

  ```bash
  cp pixagram/config.ini ~/config.ini.mine            # your copy, outside the repository
  git update-index --no-skip-worktree pixagram/config.ini
  git checkout -- pixagram/config.ini                 # back to the template
  git pull
  nano pixagram/config.ini                            # fill in the two lines again, from ~/config.ini.mine
  chmod 600 pixagram/config.ini
  git update-index --skip-worktree pixagram/config.ini
  rm ~/config.ini.mine                                # once the node runs on the new file
  ```

**Create `.env` for the price feed,** with your account's **active** key. Use an editor rather than a command line, so the key does not land in your shell history: run `nano .env`, enter these two lines, save, then `chmod 600 .env`.

```ini
WITNESS_ACCOUNT=your-account
WITNESS_WIF=5…your active key
```

**Leave two settings out.** The node that started the chain needed `enable-stale-production = true` and `required-participation = 0` to produce alone. On a node joining a live network, they remove the checks that stop it from building on a stale chain or producing during a network split. The shipped `config.ini` contains neither; keep it that way.

### Check the clock to the millisecond

hived decides when to produce from the system clock, and each slot lasts 3 seconds. If your clock runs a second or two slow, your block reaches your peers during the next witness's slot. That witness has not seen it, produces a competing block at the same height, loses the fork, and the miss is recorded against **it**, not you. Your own count stays clean while you cost the network blocks. On this network, one witness running 2.672 seconds slow caused 121 of 123 same-height collisions.

Install a time daemon as in [Run a Node](run-a-node.md#prepare-the-server), then measure the real offset from the server itself. Comparing `date` over SSH measures your connection, not the clock.

```bash
python3 - <<'PY'
import socket, struct, time, statistics
def probe(host):
    s = socket.socket(socket.AF_INET, socket.SOCK_DGRAM); s.settimeout(4)
    try:
        t1 = time.time(); s.sendto(b'\x1b' + 47 * b'\0', (host, 123))
        d, _ = s.recvfrom(1024); t4 = time.time()
    finally:
        s.close()
    u = struct.unpack('!12I', d[:48])
    t2 = u[8] + u[9] / 2**32 - 2208988800
    t3 = u[10] + u[11] / 2**32 - 2208988800
    return ((t2 - t1) + (t3 - t4)) / 2
offsets = []
for host in ('pool.ntp.org', 'time.google.com', 'time.cloudflare.com'):
    for _ in range(3):
        try: offsets.append(probe(host))
        except Exception: pass
print(f'clock offset: {statistics.median(offsets):+.4f}s  ({len(offsets)} samples)'
      if offsets else 'could not reach any NTP server')
PY
```

Expected output: a line such as `clock offset: +0.0031s  (9 samples)`. Under about 50 ms is fine. Past about half a second, you cost your neighbours in the schedule their blocks.

## 3. Start the node and let it sync

Start the node alone; the feed comes in step 5.

```bash
docker compose up -d pixacore
docker compose logs -f pixacore
```

Wait for `entering live mode`, followed by one `Got … transactions on block …` line every 3 seconds ([what the log shows](run-a-node.md#start-a-node-that-follows-the-chain)). Register only once the node is in live mode.

## 4. Register on chain

Registration is one `witness_update` operation, signed with your active key. This script sends it with dpixa through `api.pixagram.com`. Run it on any machine with Node.js 18 or newer:

```bash
mkdir witness-tools && cd witness-tools
npm init -y
npm install @pixagram/dpixa@1.5.4
```

Save as `register-witness.js`, with your values in the first three constants:

```js
// register-witness.js: run once, and again whenever the URL, key or properties change
const { Client, PrivateKey } = require("@pixagram/dpixa/dist/dpixa.js");

const ACCOUNT = "your-account";
const SIGNING_PUB = "PIX…";                          // pub_key from step 1
const URL = "https://pixagram.com/…";                // your witness page

const client = new Client(["https://api.pixagram.com"]);
const sleep = (ms) => new Promise((resolve) => setTimeout(resolve, ms));

async function main() {
  const key = PrivateKey.fromString(process.env.ACTIVE_WIF || ""); // from the environment, never from a file
  const { id } = await client.broadcast.sendOperations([
    ["witness_update", {
      owner: ACCOUNT,
      url: URL,
      block_signing_key: SIGNING_PUB,
      props: { account_creation_fee: "20.000 PIXA", maximum_block_size: 2097152, pxs_interest_rate: 0 },
      fee: "0.000 PIXA",
    }],
  ], key);
  console.log("accepted, transaction", id);
  await sleep(9000);
  const w = await client.call("condenser_api", "get_witness_by_account", [ACCOUNT]);
  console.log("on chain:", w.owner, "signs with", w.signing_key, "url", w.url);
}

main().catch((e) => { console.error(e.message); process.exit(1); });
```

Run it with the active key read from the keyboard, so the key stays out of your shell history:

```bash
read -rsp 'Active key: ' ACTIVE_WIF && export ACTIVE_WIF && echo
node register-witness.js
unset ACTIVE_WIF
```

Expected output:

```text
accepted, transaction <40 hexadecimal characters>
on chain: your-account signs with PIX… url https://pixagram.com/…
```

| Field | What to put |
|---|---|
| `url` | Your witness page. It cannot be empty. |
| `block_signing_key` | The `pub_key` from step 1 |
| `account_creation_fee` | Your vote for the fee to open an account. The median was 20.000 PIXA on 2026-10-05; the floor is 0.001 PIXA. |
| `maximum_block_size` | Your vote for the block size, from 131072 to 2097152 bytes. Every witness voted 2097152 on 2026-10-05. |
| `pxs_interest_rate` | 0. The chain rejects any other value. |
| `fee` | `0.000 PIXA` |

Your votes for the fee and the block size count through the median of the scheduled witnesses ([account fee](../21-reference/chain-parameters.md#accounts-and-keys), [block size](../21-reference/chain-parameters.md#transaction-and-block-size)).

## 5. Publish the price feed

**PXS promises no price.** Its feed is each witness's statement of how many PIXA one Big Mac costs. The chain takes the middle feed of the scheduled witnesses once an hour, conversions use the median of the last 84 samples, and a feed older than 7 days stops counting ([the rules](../21-reference/chain-parameters.md#pixa-supra-pxs-and-the-price-feed)). How the feed is computed, and why, is on [Oracle and Price Feed](../05-pixa-supra/oracle-and-price-feed.md).

The `bigmac-feed` service in the repository runs `bigmac-feed` v1.6.0. Every hour it:

1. prices one Big Mac in the local currency of the country your server runs in, at the pick-up price in Pixa's own [price file](https://pixa.org/bigmac.html), or uses the country or the price you set. A country nobody has reported yet gets an estimate from its region;
2. values PIXA on two markets: at the fair value of the PIXA/USDT order book on Coinstore, and at that of the WPIXA / SWAP.HIVE pool on Hive Engine as Pixa Markets reports it. It never uses a last trade. With both, it takes their average; with one, that one;
3. converts that value into the Big Mac's currency at the day's rate, when the two differ;
4. publishes `1.000 PXS = <Big Mac ÷ PIXA> PIXA` through your own node, over Docker's internal network, which is why `config.ini` loads `database_api`, `condenser_api` and `network_broadcast_api`.

It needs no placeholder price. If no market gives a fair value, it publishes nothing that hour, and the chain keeps your previous feed.

### Check the version

In the setup's directory:

```bash
grep 'image:.*bigmac-feed' docker-compose.yml
ls docker-compose.override.yml
```

Expected output: the line `image: pixarex/bigmac-feed:v1.6.0`, indented, then `ls: cannot access 'docker-compose.override.yml': No such file or directory`. The repository pinned v1.0.2 with a fixed 0.12 USD price for PIXA until 2026-10-30, then v1.3.0, and v1.5.0 from 2026-12-14.

- **An older version** means an older copy of the repository: update it as in [step 2](#2-set-up-the-node), with `git pull`, then run `docker compose up -d --no-deps bigmac-feed`. That pulls the new image and starts the feed again; the node keeps running. Keep `--no-deps`: if the same `git pull` brought a new version of the node, Compose would otherwise restart the node on it, and it stops with an error until you have made the [upgrade with its replay](#upgrade-to-1321-for-hardfork-32).
- **An override file** may hold a feed pinned by an earlier version of this page, `pixadock/bigmac-feed:v1.0.3` or `bigmac-feed-agnostic:local`, or an `image:` line you added to run a release before the repository did. It overrides the repository. Delete its `bigmac-feed` section, or only the `image:` line if the section also holds your settings.

### Try it without a key

```bash
docker run --rm pixarex/bigmac-feed:v1.6.0 --dry-run --once --witness=your-account
```

A dry run computes everything, broadcasts nothing and needs no key. Expected output from a server in the United States on 2026-12-16 at 22:09 UTC. Each line starts with the date and time, and the numbers follow the markets and the day's exchange rate:

```text
Big Mac Feed — witnesses=your-account rpc=https://api.pixagram.com markets=[coinstore PIXAUSDT, pixa.markets WPIXA:SWAP.HIVE] impact-size=1000 PIXA max-spread=25% interval=1h0m0s dry-run=true
Big Mac country: US (detected from public IP)
WARNING: no fair value: coinstore PIXAUSDT: spread 103.2% (bid 0.0165, ask 0.0517) is wider than --max-spread 25.0%, no fair value
Big Mac in US = 6.22 USD (pick-up price as of 2026-09-30) | PIXA = 0.0103475 USD [pixa.markets WPIXA:SWAP.HIVE: pool spot 0.320945 HIVE (0 PIXA traded in 24h, under 1000), HIVE = 0.0322407 USD (Hive median)] → 1 PXS = 601.112 PIXA
Dry run: would publish 1.000 PXS = 601.112 PIXA for your-account
```

That hour Coinstore's book was too wide to read, which the third line says, so the feed rested on the pool alone. When both markets answer there is no warning, and the fourth line names each market and then `median PIXA = …`. Read that line before going further: it names the Big Mac your feed will use and the markets it read.

### Choose your Big Mac

The detected country is your server's, which may not be yours: a server rented abroad reports the Big Mac of its data centre's country. Two settings change that:

| Setting | Effect | Example |
|---|---|---|
| `--country=CH` | The pick-up price of that country in the price file. Two- or three-letter ISO codes. Each euro area country has its own row; `EUZ` is the median of those rows. A country without a row gets an estimate ([below](#if-your-country-has-no-price-yet)). | Switzerland: 7.50 CHF |
| `--bigmac-price="7.30 CHF"` | A price you observe yourself, with its currency. It overrides `--country`. Nobody can check it on chain, so say on your witness page where it comes from, and report it so that it can enter the price file. | 7.30 CHF |

Try a setting before you keep it:

```bash
docker run --rm pixarex/bigmac-feed:v1.6.0 --dry-run --once --witness=your-account --bigmac-price="7.30 CHF"
```

Expected output on 2026-12-16 at 22:09 UTC, its last two lines:

```text
Big Mac = 7.3 CHF (--bigmac-price) | PIXA = 0.0103475 USD [pixa.markets WPIXA:SWAP.HIVE: pool spot 0.320945 HIVE (0 PIXA traded in 24h, under 1000), HIVE = 0.0322407 USD (Hive median)] = 0.00901535 CHF | FX USD→CHF 0.87126 (ECB 2026-12-16) → 1 PXS = 809.730 PIXA
Dry run: would publish 1.000 PXS = 809.730 PIXA for your-account
```

To keep it, create `docker-compose.override.yml` in the setup's directory; `git pull` leaves that file alone. Compose replaces the whole `command` list, so repeat the repository's three lines before yours:

```yaml
services:
  bigmac-feed:
    command:
      - --witness=${WITNESS_ACCOUNT}
      - --rpc=http://pixacore:7777
      - --interval=1h
      - --country=CH
```

### If your country has no price yet

The price file has one row per country, 70 on 2026-12-16. In a country or territory without a row, v1.6.0 still publishes: it prices the Big Mac at the median of the rows of the same region, converted into your currency, and says so in its log each day it computes it. For a server in Montenegro on 2026-12-16:

```text
Big Mac price: no row for ME in the price file, so ME (estimate: median of ES, GR, HR, IT, PT, SI in Southern Europe) = 5.225 EUR is an estimate. Report the price you pay to replace it (see the README), or set --bigmac-price
```

An estimate is other countries' prices. Replace it with yours: read the price of a Big Mac on its own at your restaurant, at the counter or in the McDonald's app, and [report it](https://github.com/pixagram-blockchain/bigmac-feed#reporting-a-price). Once its row is in the file, every witness in your country reads it within the hour. Until then, `--bigmac-price` states the price you pay. `--estimate=false` makes the feed publish nothing in such a country, as v1.4.0 and v1.5.0 did.

### Start it

```bash
docker compose up -d --no-deps bigmac-feed
docker compose logs -f bigmac-feed
```

After any change to its settings, run `docker compose up -d --no-deps bigmac-feed` again; `docker compose restart` keeps the old command. Expected output, once an hour, with your Big Mac and that hour's numbers; on 2026-12-16 at 22:09 UTC, after the warning about Coinstore's book:

```text
Big Mac in US = 6.22 USD (pick-up price as of 2026-09-30) | PIXA = 0.0103475 USD [pixa.markets WPIXA:SWAP.HIVE: …] → 1 PXS = 601.112 PIXA
Feed published by your-account: 1.000 PXS = 601.112 PIXA
```

Until your registration in step 4 is in a block, every publish fails with an error from the node. When the feed publishes nothing, it says why:

| Log line | Meaning | What to do |
|---|---|---|
| `WARNING: no fair value: coinstore PIXAUSDT: spread … is wider than --max-spread 25.0%, no fair value` | The order book is too thin to read this hour | Nothing. The feed publishes from the pool. |
| `WARNING: no fair value: pixa.markets WPIXA:SWAP.HIVE: …` | The pool cannot be read this hour: the bridge is closed or its reserves do not cover WPIXA, or Pixa Markets' reading is more than 15 minutes old | Nothing. The feed publishes from the order book. |
| `ERROR: no PIXA fair value from any of the 2 market(s); nothing published, the chain keeps the previous feed` | No market gave a fair value this hour | Nothing. The chain keeps your previous feed for up to 7 days. If it lasts for days, raise it with the other witnesses before you set `--token-price`. |
| `ERROR: fx USD→…: …` | No exchange rate for your Big Mac's currency, and no saved rate younger than 96 hours | Check the server's outgoing connections. |
| `Big Mac price: no row for … in the price file, so … is an estimate` | Your country has no row in the price file | The feed publishes. [Report the price you pay](#if-your-country-has-no-price-yet), or declare it. |
| `ERROR: cannot tell which country this server is in (…): set --country or --bigmac-price` | None of the three services located your server | Set `--country`. |
| `ERROR: no pick-up price for … in the price file yet: …` | A country without a row, with `--estimate=false` or a feed older than v1.6.0 | Update the feed, or declare a price. |

## Keep it healthy

- **When your witness is scheduled,** which needs votes from 1% of all Pixa Power ([below](#before-you-announce)), `condenser_api.get_witness_schedule` lists it in `current_shuffled_witnesses`, and the node logs `Generated block #<n> with timestamp <time> at time <time>` at each of its turns. If it logs `Won't produce block because I don't have the private key for PIX…` instead, the key in `config.ini` does not match the one you registered: fix one of them and run `docker compose restart pixacore`.
- **Look daily** at the [witness status page](https://pixagram.com/witness-status/): your missed blocks, your feed's age, your version against the majority.
- **Let a machine watch.** The status project's check exits 0 when everything is healthy, 1 on a warning, 2 on a critical finding and 3 if it cannot fetch. It judges the whole network, so a warning may concern another witness. Run it on a machine that holds no keys, pinned to a version you have read, with Node.js 20 or newer. A cron line can alert you:

  ```bash
  */10 * * * * npx github:pixagram-blockchain/witness-status#a376149 --check >/dev/null 2>&1 || <your alert command>
  ```

- **Your own numbers,** from any machine:

  ```bash
  curl -s -X POST https://api.pixagram.com -H 'Content-Type: application/json' \
    -d '{"jsonrpc":"2.0","method":"condenser_api.get_witness_by_account","params":["your-account"],"id":1}'
  ```

  `total_missed` should stay flat; `running_version` should match the other witnesses.
- **Short maintenance.** Restart right after your node has produced a block, with `docker compose restart pixacore`, so it is back within seconds.
- **Longer maintenance: a standby node.** Run a second synced node with its **own** signing key. Move to it by running `register-witness.js` with the standby's public key, do the work, and move back the same way. Never let two nodes sign with the same key at the same time: that can harm the chain, not just you.
- **Upgrades** follow [Run a Node](run-a-node.md#upgrade-to-a-new-hived-version). Running the new version is how your node signals support for its hardfork. The one for hardfork 32 is [below](#upgrade-to-1321-for-hardfork-32).
- **Back up keys, not the chain.** `config.ini`, `.env` and your key store cannot be downloaded again; the chain can.

## Upgrade to 1.32.1 for hardfork 32

Hardfork 32 is set for 2026-12-31 12:00 UTC. It starts then if at least 17 of the 21 scheduled witnesses run 1.32.1, and otherwise as soon as the seventeenth does ([Hardfork 32](../07-governance/hardfork-32.md#when-it-applies)). A node on 1.31.1 stops at the hardfork, and from then on the network refuses blocks signed by a witness on an older version. Until it starts, a 1.32.1 node follows the old rules, so upgrade now and don't wait for the day. You can go back to 1.31.1, also with one replay, until the hardfork, and not after it.

```bash
git pull &&                                # pixarex/pixacore:1.32.1
grep 'pixarex/pixacore:1.32.1' docker-compose.yml &&   # shows the new image, or it ends here
docker compose pull pixacore &&            # the old node keeps producing while the image downloads
docker compose stop pixacore &&
HIVED_EXTRA_ARGS="--force-replay --exit-before-sync" docker compose run --rm --no-deps pixacore &&
docker compose up -d                       # the node and the price feed
```

- **Do it right after one of your blocks,** and run `git pull && docker compose pull pixacore` beforehand, so that the download is done by then. The replay reads the block log on your own disk. For 3.3 million blocks it took one minute on a server with 4 cores, and up to three on a busy one, so a witness misses one to three blocks.
- **Paste it as one block.** With `&&` a line runs only if the one before it worked. So if the image can't be downloaded, the old node keeps producing and nothing has changed. Try again later.
- **At the end `docker compose ps` has to show the node as `Up`.** Ctrl+C or a lost SSH connection during the replay leaves it off or restarting. Then paste the block again.
- **If your node is stopped and the new image can't be downloaded,** this starts the old one again, without a replay, as long as 1.32.1 has never run on your data: `sed -i 's#pixarex/pixacore:1.32.1#pixarex/pixacore:1.31.1#' docker-compose.yml && docker compose up -d`. Before the next try, `git checkout docker-compose.yml` takes that change back.
- **If `git pull` refuses, or the tag is not 1.32.1,** look at `git diff docker-compose.yml`. If only the tag of the `pixacore` image is changed, run `git checkout docker-compose.yml` and pull again. Move any other change, such as settings of the price feed, to `docker-compose.override.yml` first.
- **Don't leave out the replay.** The new node refuses the state file of 1.31.1 and stops with ``Inconsistency occurs. A new index is created, but other indexes are found in `shared_memory_file` file. A replay is needed.`` If you see this, run the last three lines above, from `docker compose stop pixacore` on.
- **Your files stay where they are:** `config.ini` with the signing key, `.env` and the block log are not touched.
- **Keep the node running on 2026-12-31 around 12:00 UTC,** with the right time (NTP). If only 17 witnesses have upgraded, the hardfork waits for each one of them that is away.
- **After the hardfork the same steps bring back a node left on 1.31.1.** It then fetches the blocks it missed, and your witness produces again once it has caught up.
- **Coming from 1.30.1,** go straight to 1.32.1, and read the points of the [move to 1.31.1](#upgrade-to-1311-for-hardfork-31) first: use `docker compose down --remove-orphans` instead of `stop`.

After your next block, check what your witness reports:

```bash
curl -s -X POST https://api.pixagram.com -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","method":"condenser_api.get_witness_by_account","params":["your-account"],"id":1}' \
  | grep -oE '"(running_version|hardfork_version_vote|hardfork_time_vote)":"[^"]*"'
```

Expected output:

```text
"running_version":"1.32.1"
"hardfork_version_vote":"1.32.0"
"hardfork_time_vote":"2026-12-31T12:00:00"
```

All three lines have to be there before the hardfork: a witness left on 1.31.1 is not counted toward the 17. The vote reads 1.32.0 because that is the version of the hardfork itself, not of the release. A node votes only until the hardfork starts, so a witness that upgrades afterwards keeps its earlier vote in the last two lines, and that does no harm.

## Your two lists, from hardfork 32

From hardfork 32 each witness can publish two lists of accounts. An account that 17 of the 21 counting witnesses name on the same list can no longer move value out (transfer blacklist), or no longer vote (vote blacklist). What each list stops, who counts and how a restriction ends is on [Hardfork 32](../07-governance/hardfork-32.md#the-two-witness-lists).

- **It is your decision and your signature.** An empty list is a complete answer. Your lists are public, with every change, for good.
- **Decide before the hardfork, publish after it.** The chain ignores a list that it gets before the hardfork, without an error, and it has to be sent again. The hardfork has started when `last_hardfork` in `database_api.get_hardfork_properties` is 32.
- **The chain wants your block-signing key for it.** The app does not have that key, so it asks for your active key: one transaction sets a signing key made for the moment, publishes the list and puts your real key back, as a whole or not at all. Never give either key to anyone who offers to publish a list for you.
- **Publish it in the app,** on your own witness page, once the hardfork has started. A program can do the same with `@pixagram/dpixa` 1.10.0.
- **Or publish it with `cli_wallet`** and the signing key ([the command](cli-wallet.md#the-witness-lists-from-release-1321)). The wallet needs the plugin `wallet_bridge_api` on your node, which the repository's `config.ini` does not load: add it to the `plugin` line, best together with the upgrade, so that you restart the node only once ([Use it online](cli-wallet.md#use-it-online)).
- **Check it afterwards, on another node than the one that took it,** and not before a minute has passed. A node shows a list as soon as it has received it, and one that has lost its connections keeps it to itself. The app and dpixa send through a public node, so ask your own node, with the second command, in the setup's directory. `cli_wallet` sends through your own, so ask a public node, with the first.

  ```bash
  curl -s -X POST https://api.pixagram.com -H 'Content-Type: application/json' \
    -d '{"jsonrpc":"2.0","method":"database_api.list_witness_blacklist","params":{"witness":"your-account","blacklist":"transfer","start":"","limit":1000},"id":1}'

  docker compose exec pixacore wget -qO- http://127.0.0.1:7777 \
    --post-data='{"jsonrpc":"2.0","method":"database_api.list_witness_blacklist","params":{"witness":"your-account","blacklist":"transfer","start":"","limit":1000},"id":1}'
  ```

- **17 names are enough, 18 are safer.** With exactly 17, each of these witnesses alone can free the account by taking the name off, even for the length of one transaction. With 18 it takes two.
- **Taking a name off counts at once.** If fewer than 17 are left, the account is free in the same block. Don't take a name off to put it back a moment later: if one of the 21 has just dropped out, the account can stay free.
- **Guard the signing key.** Whoever holds it can change your lists. If it leaks, register a new one with your active key ([step 4](#4-register-on-chain)), then look through both lists.

## Upgrade to 1.31.1 for hardfork 31

This is the record of that upgrade. The repository now pins 1.32.1: a node still on 1.30.1 goes straight there with the [section above](#upgrade-to-1321-for-hardfork-32), and the points below on the renamed service and on `docker-compose.override.yml` apply to it too. Hardfork 31 has been active since block 3,107,583 (2026-12-21 12:00 UTC) ([Hardfork 31](../07-governance/hardfork-31.md#when-it-applies)). A node on 1.30.1 stopped following the chain there, and the network refuses blocks signed by a witness on an older version.

```bash
git pull                                   # pixarex/pixacore:1.31.1, and the service's new name
docker compose pull pixacore               # the old node keeps producing while the image downloads
docker compose down --remove-orphans       # stops the node under its old name, and the price feed
HIVED_EXTRA_ARGS="--force-replay --exit-before-sync" docker compose run --rm --no-deps pixacore
docker compose up -d                       # the node and the price feed
```

- **Do it right after one of your blocks.** The replay takes about a minute on two cores, so the witness is away for about two minutes.
- **If the pull fails, stop there.** The old node is still producing and nothing has changed.
- **`down --remove-orphans` matters.** The service is renamed from `pixagram` to `pixacore`, so after `git pull` the compose file no longer knows the old one. Without `--remove-orphans` the old container keeps running and `docker compose up -d` reports that port 2001 is already allocated.
- **The repository's new name asks nothing of you.** It was named `witness` until December 2026. `git pull` in a clone made under that name works as before, because GitHub redirects it. Keep the directory under the name it has: Compose names the setup's network after it, and a second clone beside the running node would fight it for the container names. `git remote set-url origin https://github.com/pixagram-blockchain/pixa-node-witness.git` points the clone at the new name.
- **Your files stay where they are.** The data directory is still `pixagram/`: `config.ini` with the signing key, `.env` and the block log are not touched.
- **Change what calls the old names.** A script or a monitor that runs `docker compose … pixagram` or reads `witness_pixagram_container` has to say `pixacore` and `witness_pixacore_container`.
- **Check `docker-compose.override.yml` before you start,** if you have one. `git pull` does not touch it, so it still carries the old name. A feed section with `--rpc=http://pixagram:7777`, as earlier versions of this page gave it, has to say `--rpc=http://pixacore:7777`, or the feed no longer reaches the node and stops publishing. A section headed `pixagram:` has to be headed `pixacore:`, or Compose stops with `service "pixagram" has neither an image nor a build context specified`.

After your next block, check what your witness reports:

```bash
curl -s -X POST https://api.pixagram.com -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","method":"condenser_api.get_witness_by_account","params":["your-account"],"id":1}' \
  | grep -oE '"(running_version|hardfork_version_vote|hardfork_time_vote)":"[^"]*"'
```

Expected output:

```text
"running_version":"1.31.1"
"hardfork_version_vote":"1.31.0"
"hardfork_time_vote":"2026-12-21T12:00:00"
```

The hardfork vote reads 1.31.0 because a hardfork is named by its first two numbers. A witness left on 1.30.1 reports `running_version` 1.30.1 and is not counted toward the 17.

## Before you announce

- [ ] `get_witness_by_account` shows your signing key and URL, and once you are scheduled, your missed count stays flat.
- [ ] Your feed is published, less than an hour old, and its log line names the Big Mac and the markets you expect.
- [ ] `config.ini` and `.env` are `chmod 600`, backed up, and in no git commit.
- [ ] `timedatectl` reports a synchronized clock, and the offset is under 50 ms.
- [ ] Your witness URL says who runs the node, where, and how to reach you.
- [ ] Something other than you checks the node every ten minutes.

Then ask for votes: tell stakeholders why you run a witness and what you run besides it. They vote as shown in [Witnesses and DPoS](../07-governance/witnesses-and-dpos.md#how-to-vote). Since hardfork 30 your witness is scheduled only once accounts holding at least 1% of all Pixa Power have voted for it, so registering alone produces no blocks ([Witnesses and DPoS](../07-governance/witnesses-and-dpos.md#how-witnesses-are-elected)).

## Sources

- **Release 1.31.1:** the `pixa-node-witness` repository at commit [`c709729`](https://github.com/pixagram-blockchain/pixa-node-witness/tree/c709729f3431b6ace9c348c9f7e4c8cf238aa6cf), 2026-12-12: its [`README.md`](https://github.com/pixagram-blockchain/pixa-node-witness/blob/c709729f3431b6ace9c348c9f7e4c8cf238aa6cf/README.md#upgrading-to-1311-hardfork-31) and [`docker-compose.yml`](https://github.com/pixagram-blockchain/pixa-node-witness/blob/c709729f3431b6ace9c348c9f7e4c8cf238aa6cf/docker-compose.yml). Its node check started `pixarex/pixacore:1.31.1` from nothing and upgraded a running 1.30.1 node with the steps above on 2026-12-12; the upgraded node followed the head again 34 seconds after the upgrade began.
- **Repository** [`pixagram-blockchain/pixa-node-witness`](https://github.com/pixagram-blockchain/pixa-node-witness/tree/704a68f8225ba768226dea3495095e9b9cc0bd1c) at commit `704a68f`, 2026-10-30: [`README.md`](https://github.com/pixagram-blockchain/pixa-node-witness/blob/704a68f8225ba768226dea3495095e9b9cc0bd1c/README.md) (keys, clock incident, verification, the 1.30.1 upgrade), [`docker-compose.yml`](https://github.com/pixagram-blockchain/pixa-node-witness/blob/704a68f8225ba768226dea3495095e9b9cc0bd1c/docker-compose.yml), [`pixagram/config.ini`](https://github.com/pixagram-blockchain/pixa-node-witness/blob/704a68f8225ba768226dea3495095e9b9cc0bd1c/pixagram/config.ini). Since commit `e3b8841`, which the first version of this page described, only the image versions, the feed's settings and the README changed.
- **Feed:** [`bigmac-feed`](https://github.com/pixagram-blockchain/bigmac-feed/tree/474e3a0522e81c746acb892aaad0445eebdace53) v1.6.0 at commit `474e3a0`, 2026-12-15: [README](https://github.com/pixagram-blockchain/bigmac-feed/blob/474e3a0522e81c746acb892aaad0445eebdace53/README.md) and [`main.go`](https://github.com/pixagram-blockchain/bigmac-feed/blob/474e3a0522e81c746acb892aaad0445eebdace53/main.go) for the settings and log lines, [`chain.go:280-290`](https://github.com/pixagram-blockchain/bigmac-feed/blob/474e3a0522e81c746acb892aaad0445eebdace53/chain.go#L280-L290) for the line logged after each publish, [`estimate.go`](https://github.com/pixagram-blockchain/bigmac-feed/blob/474e3a0522e81c746acb892aaad0445eebdace53/estimate.go) for the estimate. The repository pins it since [pull request 9](https://github.com/pixagram-blockchain/pixa-node-witness/pull/9); it pinned v1.5.0 from commit [`1ef85bc`](https://github.com/pixagram-blockchain/pixa-node-witness/commit/1ef85bcc9f5fb4ac4d062362e57cb8036b718c54), 2026-12-14. The dry runs above were made on 2026-12-16 at 22:09 UTC with the program built from that commit, which carries the tag `v1.6.0`, and reached Coinstore, Pixa Markets, a Hive node, the exchange-rate services, the price file and the location service read-only. The image itself was not run: the test machine had no Docker. Docker Hub listed `pixarex/bigmac-feed:v1.6.0`, pushed on 2026-12-15 at 10:39 UTC. The lines of step 5 that need a key, `Feed published by …`, were not produced by a run. The superseded [`bigmac-feed-agnostic`](https://github.com/pixagram-blockchain/bigmac-feed-agnostic/tree/96b9d4a1f1a203d1fedbf603e7769f005c77cfba) is at commit `96b9d4a`.
- **Registration:** the `witness_update` above, signed by dpixa, matched the public node's serialization (`condenser_api.get_transaction_hex`) on 2026-10-05. Validation of the properties: [`hive_operations.cpp:312-336`](https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/protocol/hive_operations.cpp#L312-L336) at commit `48f75a2`.
- **Log lines:** [`witness_plugin.cpp:342`](https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/plugins/witness/witness_plugin.cpp#L342), [427](https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/plugins/witness/witness_plugin.cpp#L427) and [625](https://github.com/pixagram-blockchain/pixacore/blob/48f75a28840c24e5a5b42ccb4f94dc8668ecb443/libraries/plugins/witness/witness_plugin.cpp#L625).
- **Live values,** 2026-10-05: `condenser_api.get_witnesses_by_vote` and `condenser_api.get_chain_properties`; the number of scheduled witnesses, `condenser_api.get_witness_schedule` at block 2,975,821 on 2026-12-16.
- **Monitoring:** [`witness-status`](https://github.com/pixagram-blockchain/witness-status/tree/a376149c1c04e97d1b2391d4394699c6dc8c202c) at commit `a376149`.
- **The same procedure on the developer site:** pixa.org, [Run a Pixagram node](https://pixa.org/witness.html), node operator guide version 1.0, 2026-09-05.
