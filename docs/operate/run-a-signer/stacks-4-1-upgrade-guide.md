---
description: >-
  Upgrade guide for Stacks node, signer, miner and API operators. Epoch 4.1
  activated at Bitcoin block 979,500 and requires stacks-core 4.1.0.
---

# Stacks 4.1 Upgrade Guide

{% hint style="warning" %}
Epoch 4.1 activated on mainnet at Bitcoin block 979,500 on December 10, 2026. Every Stacks node, miner and signer must run `4.1.0`. A node still on 4.0.x diverged from the network at that block.
{% endhint %}

* **Audience:** Stacks node, miner, signer and API operators
* **Required release:** [`stacks-core` 4.1.0](https://github.com/stacks-network/stacks-core/releases/tag/4.1.0)
* **Activation:** Bitcoin block 979,500 on mainnet on December 10, 2026, set by SIP-046. Burn block 45,300 on testnet on December 3, 2026.
* **Last updated:** December 10, 2026

### Upgrade the node and the signer

Run both `stacks-node` and `stacks-signer` 4.1.0. 4.1.0 works with chainstate directories from 4.0.x, so the node does not need to resync.

Docker images, pinned by index digest:

```bash
# Debian (glibc)
docker pull ghcr.io/stacks-network/stacks-core:4.1.0@sha256:cfed9f75fac76b76247da59cd9a2479123e1243dae083e20c8248e3d875a1fb2
docker pull ghcr.io/stacks-network/stacks-signer:4.1.0@sha256:5fbccfed4bc5ae9b3175fa52c4169ae17da271be9e5662ee14c6d5f17a1fcc28

# Alpine (musl)
docker pull ghcr.io/stacks-network/stacks-core:4.1.0-alpine@sha256:7dc8c316f19024f50e340e2880d57f0d0425b9cc4b86b65a03c145dc55526ebb
docker pull ghcr.io/stacks-network/stacks-signer:4.1.0-alpine@sha256:5f81034cd6257471afe56d1d403d747ccdd6e65e6ab8d1eeb630554fe5f3e62f
```

Binaries and checksums are on the [4.1.0 release page](https://github.com/stacks-network/stacks-core/releases/tag/4.1.0).

Check the running versions after the restart:

```bash
stacks-node version
stacks-signer --version
```

Both print `4.1.0 (982320e, release build, ...)`.

### Upgrading from 4.0.5 or earlier

The 4.0.6 upgrade notes also apply:

* Upgrade the `stacks-node` before its signer, or both together. The 4.1.0 signer relies on the node's `GET /v3/blocks/{block_id}/view` endpoint and the `canonical` field on `/v3/sortitions`. Against an older node it stays safe but cannot release a block that a Bitcoin fork orphaned, which can stall a tenure after a reorg.
* On first start the node migrates its MARF databases, and you cannot roll back to 4.0.5 or earlier afterwards. Older binaries, including chainstate inspection and snapshot tools, cannot open the migrated databases, even read-only. If you need a way back, back up the chainstate directory before you start 4.1.0.

From 4.0.4 or earlier, the 4.0.5 config removals also apply. The node refuses to start with an `unknown field` error while its config sets `rpc_ssl`, `commit_anchor_block_within`, `node.name`, `max_microblocks`, `chain_liveness_poll_time_secs`, `max_neighbors_per_host`, `max_clients_per_host`, `soft_max_neighbors_per_host` or `full_inv_sync_interval`. `[burnchain] mode` is required. The signer no longer accepts `network = "mocknet"`.

### API operators

Upgrade the Stacks Blockchain API to [v9.10.1](https://github.com/hirosystems/stacks-blockchain-api/releases/tag/v9.10.1) or later.

### Testnet

Epoch 4.1 activated on testnet at burn block 45,300 on December 3, 2026. The testnet epoch schedule comes from the `[[burnchain.epochs]]` entries in each node's config file, not from the binary. A testnet node needs both of these, together:

1. Run `4.1.0`.
2. Add this entry after the existing `4.0` entry, then restart:

```toml
[[burnchain.epochs]]
epoch_name = "4.1"
start_height = 45300
```

A 4.1.0 testnet node without the entry exits at startup with `FATAL: no Epoch41 defined in epoch list`. Do not add the entry to a node still running 4.0.x. A testnet node left on 4.0.x forked away from testnet at burn block 45,300.

Mainnet nodes take their epoch heights from the binary, so mainnet configs need no change.

### What changed at activation

* **Miner commits.** From reward cycle 150, which starts at Bitcoin block 981,050, the PoX-5 recipient in a block-commit is the sBTC v2 deposit address. That address is a Taproot k-of-n multisig built from the sBTC registry's signer set and signature threshold. Cycle 149, in progress at activation, keeps the v1 address. If the registry returns no usable signer set, that cycle's commits pay the standard burn address. The node derives the address. [Verify Miner](../run-a-miner/verify-miner.md) shows how to check your commits.
* **Contract deploys.** From Epoch 4.1, every new contract must deploy as Clarity 7. You cannot deploy a new contract with an older Clarity version. Deploy with the unversioned `SmartContract` payload. The node rejects a `VersionedSmartContract` deploy, whichever version it names. Clarinet 4.2.0 and `@stacks/transactions` 7.8.0 send `SmartContract`.
* **Bitcoin operations.** The node rejects `stack-stx`, `delegate-stx` and `vote-for-aggregate-key` operations mined from Epoch 4.1. `transfer-stx` and `pre-stx` are unaffected.

Epoch 4.1 did not change emissions or tokenomics. Stakers did not need to re-enroll, and sBTC deposits and withdrawals were unaffected.

Every consensus change in Epoch 4.1 is listed on [Epoch 4.1 Consensus Changes](https://docs.stacks.co/reference/epoch-4-1-consensus-changes).

### References

* [SIP-046: Epoch 4.1](https://github.com/stacksgov/sips/blob/main/sips/sip-046/sip-046-epoch-41.md)
* [stacks-core 4.1.0 release](https://github.com/stacks-network/stacks-core/releases/tag/4.1.0)
* [stacks-core CHANGELOG at 4.1.0](https://github.com/stacks-network/stacks-core/blob/4.1.0/CHANGELOG.md)
* [Stacks Blockchain API v9.10.1](https://github.com/hirosystems/stacks-blockchain-api/releases/tag/v9.10.1)
