---
description: >-
  The consensus and language changes in the Epoch 4.1 hard fork, for integrators
  and node operators.
---

# Epoch 4.1 Consensus Changes

Epoch 4.1 starts on mainnet at Bitcoin block 979,500 and on testnet at burn block 45,300. It ships Clarity 7, moves miner commits to the sBTC v2 deposit address, and rejects three defunct Bitcoin operations. From that block, a node running anything older than `4.1.0` diverges from consensus. For upgrading, see the [Stacks 4.1 Upgrade Guide](https://docs.stacks.co/operate/run-a-signer/stacks-4-1-upgrade-guide).

| SIP                                                                                                                                                                                 | Scope                    |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------ |
| [SIP-046](https://github.com/stacksgov/sips/blob/main/sips/sip-046/sip-046-epoch-41.md), Epoch 4.1: Clarity 7, sBTC deposit address v2, and rejection of defunct Bitcoin operations | All changes on this page |

Items marked "not mentioned in the SIP-046 text" are Epoch 4.1 changes in `stacks-core` 4.1.0 that the SIP text does not describe.

SIP-046's vote closed at Bitcoin block 978,350. 83,760,171 staked STX and 41,079,790 liquid STX voted, and 100% of both was in favor.

## New contracts must deploy as Clarity 7

From Epoch 4.1, every new contract must deploy as Clarity 7. You cannot deploy a new contract with an older Clarity version.

* Deploy with the unversioned `SmartContract` payload. The node deploys it as Clarity 7.
* The node rejects a deploy that uses the `VersionedSmartContract` payload, whichever version it names.
* Check that your deployment tooling sends `SmartContract`. Clarinet 4.2.0 and `@stacks/transactions` 7.8.0 send it. Clarinet 4.1.0 and earlier, and `@stacks/transactions` before 7.8.0, send `VersionedSmartContract` by default.

Contracts deployed before Epoch 4.1 keep their Clarity version and execute unchanged.

The node also rejects a contract named `__transient`, a legacy name with no remaining use. (stacks-core 4.0.6; not mentioned in the SIP-046 text)

## Clarity 7

Clarity 7 tightens contract analysis and type checking. Analysis changes apply only to contracts deployed from Epoch 4.1. Runtime changes apply to every contract.

From Epoch 4.1, analysis rejects:

* tuples with different fields where one type is inferred, as in the branches of `if`, the arguments of `is-eq` or a `list`
* a `fold` whose initial value does not fit its result type, which an empty sequence returns unchanged
* calls with the wrong number of arguments to user-defined functions, and to `map-set`, `map-insert`, `map-delete`, `var-set` and `get-block-info?`
* `replace-at?` with an element that is empty at analysis time
* a local binding with the same name as a top-level definition, in every case
* a new `define-trait` method with a reserved name. A function may use a reserved name only to implement a method of a trait from an older Clarity version.

Analysis also tracks the `contract-name` argument of `contract-call?` as a dependency when it sorts definitions, which can change the analysis cost of a contract. (not mentioned in the SIP-046 text)

At runtime, from Epoch 4.1:

* Contract principals inside Clarity values are limited to 40-byte contract names, matching deployed contracts. `from-consensus-buff?` returns `none` for a longer name, and `principal-destruct?` aborts with a runtime error. A transaction carrying one in its arguments, recipient or NFT post-condition is invalid. Long names already in chainstate stay readable.
* `from-consensus-buff?` returns `none` for a tuple that does not have exactly the declared fields.
* `concat` fails its transaction with `ValueTooLarge` when the result would exceed the maximum value size. (not mentioned in the SIP-046 text)
* A call to a Clarity 2 or later function no longer fails with `ValueTooLarge` when a list argument's bound is larger than its length. A `filter` result can carry such a bound. Calls in contracts deployed earlier can now succeed. (stacks-core 4.0.5; not mentioned in the SIP-046 text)
* If a local variable and a global constant share a name despite the analysis checks, the global wins, as the type checker already assumed.
* A contract can call `contract-call?` through a trait it defines while it deploys.
* A contract-call transaction that targets a `define-read-only` function fails with `NoSuchPublicFunction`, like one that targets a `define-private` function. (not mentioned in the SIP-046 text)
* Contract analysis runs the type check before the read-only check, so a contract that fails analysis is always charged for type checking.
* Cost and memory charges count the contract and trait identifiers carried by trait values and contract principals.

These failures become includable, so the transaction lands in a block as failed and pays its fee:

* an empty `replace-at?` element at runtime
* `restrict-assets?` with `with-all-assets-unsafe`

`block-reward` before its value is written now returns `none` instead of making the transaction rejectable.

## Miner commits pay the sBTC v2 deposit address

From cycle 150 on mainnet, which starts at Bitcoin block 981,050, the PoX-5 recipient in a block-commit is the sBTC v2 deposit address. Cycle 150 is the first reward cycle whose prepare phase starts in Epoch 4.1. The node builds the address as a Taproot k-of-n multisig from the signer set and signature threshold in the sBTC registry (`get-current-signer-data`). The v1 address came from the aggregate public key. Cycle 149, in progress at Bitcoin block 979,500, keeps the v1 address. If the registry returns no usable signer set, that cycle's commits pay the standard burn address. Tooling that watches PoX-5 deposits needs the new address format. [Verify Miner](https://docs.stacks.co/operate/run-a-miner/verify-miner) shows how to check a commit.

## Defunct Bitcoin operations are rejected

The node rejects `stack-stx`, `delegate-stx` and `vote-for-aggregate-key` operations mined in a Bitcoin block from Epoch 4.1. They target `pox-4` and `.signers-voting`, which `pox-5` superseded. The sortition DB does not record them, so they are not in the consensus hash, and `vote-for-aggregate-key` no longer produces a receipt. The node still accepts operations mined before Epoch 4.1, so history replays unchanged. `transfer-stx` and `pre-stx` are unaffected.

## Blocks may hold exactly 2 MiB of transactions

From Epoch 4.1 a Nakamoto block may carry exactly 2 MiB of transaction data. Earlier epochs reject a block that reaches the limit. (not mentioned in the SIP-046 text)

## Sortition sampling

From Epoch 4.1, sortition draws the winning block-commit and the null miner's challenge from separate, domain-separated digests of the sortition hash and VRF seed. (not mentioned in the SIP-046 text)

## Block-commits must have a parent

From Epoch 4.1 the node accepts a block-commit whose parent is `(height > 0, vtxindex 0)` only if that parent block-commit exists. Epochs 3.0 to 4.0 accepted such commits without a parent, a leftover of the removed shadow-block mechanism, and keep doing so when history replays. Building off genesis `(0, 0)` is unaffected. (stacks-core 4.0.5; not mentioned in the SIP-046 text)
