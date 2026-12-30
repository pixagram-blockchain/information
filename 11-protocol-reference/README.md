# Protocol reference

What the Pixa chain accepts and what it does with it: every operation, the path a transaction takes from a wallet to the index, and the data the chain holds against the data that apps and indexers derive from it. Protocol constants stay on [Chain Parameters](../21-reference/chain-parameters.md).

| Page | What it covers |
|---|---|
| [Operations Reference](operations-reference.md) | All 50 operations: purpose, authority, fields and limits, effects, resource-credit cost, and what Pixa changed from Hive; the virtual operations the chain emits |
| [Transaction Lifecycle](transaction-lifecycle.md) | From construction to irreversibility and indexing, with the check and the error at each stage |
| [Data Model](data-model.md) | Blocks, transactions and state objects; what is canonical, what is derived, and what only the app knows |
| [Consensus and Block Production](consensus-and-block-production.md) | The round of 20 elected witnesses and one timeshare, what a node checks in a block, fork choice, irreversibility and hardfork activation, with the schedule of 2026-11-03 |
| Serialization and Wire Format | Planned; the essentials are in [Transaction Lifecycle](transaction-lifecycle.md#2-serialization) |
| Hardfork and Version Matrix | Planned; the chronology is on [Network Timeline](../20-history-and-design/network-timeline.md) |

Titles in plain text are planned pages, not yet written.

[All sections](../README.md#contents)
