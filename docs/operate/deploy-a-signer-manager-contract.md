---
description: >-
  For signer-key holders and pool operators deploying and binding a
  signer-manager contract under PoX-5.
---

# Deploy a Signer Manager Contract

{% hint style="info" %}
All Clarity references on this page are pinned to [`pox-5.clar` at `stacks-core` 4.1.0](https://github.com/stacks-network/stacks-core/blob/4.1.0/stackslib/src/chainstate/stacks/boot/pox-5.clar) and to [`signer-manager-v2.clar` at `stacks-core` `4fea45d`](https://github.com/stacks-network/stacks-core/blob/4fea45dc49c981c416243198ecae77c4bc20e785/contrib/core-contract-tests/contracts/signer-manager-v2.clar). That file is the source of the [mainnet reference deployment](https://explorer.hiro.so/txid/SP1HQ49H7EQ42SFJYVHRM3T7JBW2GWTG98M53JHC1.signer-manager-v2?chain=mainnet).
{% endhint %}

### Who needs this page

Most integrators never write a signer-manager: they pick a signer and route through it, or they use the reference implementation as-is. This page is for the operator side: deploying a signer-manager contract and binding it to a signer key so stakers can route through it.

Doing all of it from the command line? Go straight to [Use stacks-cli to deploy the signer manager contract](deploy-a-signer-manager-contract.md#use-stacks-cli-to-deploy-the-signer-manager-contract), which covers deploy, grant, registration, admin rotation and revoke as one sequence.

### Which key does what

Four roles are involved and they do not have to be the same key. Only the staker's wallet holds the STX being locked.

| Role           | What it does                                                                                              | Holds the staked STX    | Rotation                                                                                                                       |
| -------------- | --------------------------------------------------------------------------------------------------------- | ----------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| **Signer key** | Signs the one-time SIP-018 grant binding the signer to a manager. Lives on the signer host.               | No                      | Keep it across upgrades. Its derived Stacks principal is the only one that can revoke the grant.                               |
| **Deployer**   | Broadcasts the contract deployment and becomes the first admin automatically.                             | No, only the deploy fee | Needed only if this account is not fit to stay admin. Deploy from a hardened account and it can remain admin with no rotation. |
| **Admin**      | Calls `update-fees`, `set-max-fees`, `withdraw-fees` and `update-admin`. Must be an EOA calling directly. | No                      | When rotating: add the cold admin first, remove the deployer second. `signer-manager-v2` refuses to remove the last admin.     |
| **Staker**     | Submits the PoX-5 `stake` transaction and delegates to the manager.                                       | Yes                     | Not applicable.                                                                                                                |

### What a signer is in PoX-5

* A signer is a **signer-manager contract**, identified in all contract state by its principal, with one associated signer key.
* Every staker (STX-only or bond participant) delegates to a signer-manager. A solo staker is a signer-manager with one member, so there is no separate "solo" signer set.
* The pox-5 contract hooks into the manager during staking actions via `validate-stake!`.
* Most operators do not need to write a contract at all. The reference signer-manager, `signer-manager-v2`, covers the common case: it accepts delegations, registers the signer key once, and handles reward accounting and onward distribution. Write your own only for custom needs, such as different fee logic or custom sBTC routing.

{% hint style="warning" %}
**"Immutable" applies to the code, not the terms.** A deployed contract's Clarity source can never change, but a manager's _parameters_ can. On `signer-manager-v2` an admin can raise the fee with `update-fees`, up to the ceiling that `get-max-fees-bips` returns. A new deployment starts with a ceiling of 10,000 bips. Until an admin lowers it with `set-max-fees`, `update-fees` accepts any fee up to 99.99%. Stakers should read a manager's admin set, fee and ceiling rather than assume its economics are fixed.
{% endhint %}

### The `signer-manager` trait

Your contract must implement one method:

```clarity
(define-trait signer-manager-trait (
    (validate-stake!
        ;; staker, first-index, num-indexes, amount-ustx, amount-sats, is-bond, signer-calldata
        (principal uint uint uint uint bool (optional (buff 500)))
        (response bool uint)
    )
))
```

* `first-index` is a reward cycle for STX-only flows and a bond index for bond flows.
* `num-indexes` is the cycle count for STX-only, or `u1` for a bond.
* `amount-sats` is `u0` for STX-only, or the BTC commitment for bond legs.
* It is invoked only through pox-5's internal `signer-manager-validate-stake` wrapper, which raises a reentrancy guard (`signer-manager-call-active`) for the duration of the call. Any attempt to re-enter pox-5 from inside your `validate-stake!` callback fails with `ERR_REENTRANT_CALL (u49)`.
* pox-5 settles per-staker rewards itself, so your contract does not need to track staker-level accounting.

Your contract must also gate `validate-stake!` so only pox-5 can call it. `signer-manager-v2` does this with:

```clarity
(define-private (authorize-pox-5)
    (ok (asserts! (is-eq contract-caller 'SP000000000000000000002Q6VF78.pox-5)
        ERR_UNAUTHORIZED_CALLER
    ))
)
```

#### `signer-calldata` is yours to define

pox-5 treats `signer-calldata` as opaque bytes. It forwards the buffer to `validate-stake!` and discards it, storing nothing and parsing nothing. Any meaning it carries is a convention your contract defines, and any value that must survive to claim time is state your contract has to persist itself.

`signer-manager-v2` uses it to store a staker's payout config. `parse-payout-config` deserializes the buffer with `from-consensus-buff?` into this tuple:

```clarity
{
    l1-withdrawal: (optional {
        pox-addr: { version: (buff 1), hashbytes: (buff 32) },
        l1-fee: uint,
        min-claim: uint,
    }),
    sbtc-recipient: (optional principal),
}
```

`check-payout-config` validates it, and `validate-stake!` stores it in the `payout-configs` map keyed by the staker principal. `l1-withdrawal` asks for a Bitcoin payout through an sBTC withdrawal. Its `l1-fee` is the withdrawal's maximum fee, and `min-claim` is the floor for payouts that someone other than the staker triggers. `sbtc-recipient` sends the sBTC to another principal on the same network. A config that sets both fails with `ERR_INVALID_PAYOUT_CONFIG (u1019)`. With neither, the staker receives sBTC.

At payout time `payout` reads the entry back. With `l1-withdrawal` it calls `sbtc-withdrawal::initiate-withdrawal-request`, and otherwise it transfers sBTC to `sbtc-recipient` or to the staker. The staker pays the full `l1-fee`. sBTC returns any unused part of it to the manager, not to the staker, and an admin collects it with `sweep-fee-refunds`.

Clients read the entry through `get-payout-config`, which answers `none` for a staker who has not set a config:

```clarity
(define-read-only (get-payout-config (staker principal))
    (map-get? payout-configs staker)
)
```

This is how an app shows a staker where their rewards will land.

**What your manager should accept**

Nothing in pox-5 forces your manager to accept any particular calldata, so you can write one as strict as you like. A manager that cannot parse the buffer it receives fails that staking transaction outright. Unless you mean to turn stakers away, accept these variants:

* Both `none` and `(some buffer)` arrive, depending on which reward asset the staker chose. Requiring either one breaks the stakers who chose the other.
* Deserialize `hashbytes` as `(buff 32)`. A 20-byte value fits that type and a 32-byte value does not fit `(buff 20)`, and `from-consensus-buff?` answers a type mismatch with `none`, which surfaces as `ERR_INVALID_CALLDATA`.
* A shape of your own needs clients that build it. `fastpool-max500-signer-manager` also accepts the first reference's two-field `{ pox-addr, max-fee }`, so clients built for that reference keep working. `signer-manager-v2` accepts only its own tuple and rejects the two-field shape with `ERR_INVALID_CALLDATA (u1003)`.
* Accept the full PoX address version range rather than the versions you have seen. Clients paying out to a Bitcoin lock send `0x04` with 20 bytes and `0x05` with 32; `check-pox-addr` already covers all of them.

**What the deployed managers do with it**

The convention is per contract, so calldata built for one manager is not portable to another. Read the contract you are staking to.

| Contract                         | Shape it deserializes                                                               | Stored in        | Read back with      | Changeable without a staking transaction |
| -------------------------------- | ----------------------------------------------------------------------------------- | ---------------- | ------------------- | ---------------------------------------- |
| `signer-manager-v2`              | `{ l1-withdrawal, sbtc-recipient }`, shown above. The two-field shape is rejected   | `payout-configs` | `get-payout-config` | Yes, via `set-payout-config`             |
| `fastpool-1-signer-manager`      | `{ pox-addr, max-fee }`                                                             | `pox-addrs`      | `get-pox-addr`      | No                                       |
| `xverse-signer-manager-1`        | `{ pox-addr, max-fee }`                                                             | `pox-addrs`      | `get-pox-addr`      | No                                       |
| `fastpool-max500-signer-manager` | `{ pox-addr, max-fee, min-claim }`, and the two-field shape above is still accepted | `payout-configs` | `get-payout-config` | Yes, via `set-payout-config`             |
| `native-pool-signer-manager`     | None. The buffer is ignored entirely                                                | Nothing          | Nothing             | Not applicable                           |

**A manager can decline the feature.** `native-pool-signer-manager` never parses the buffer, so every staker on it is paid in sBTC and there is no Bitcoin payout to elect. Supplying calldata there is not an error and has no effect.

**A shape can be extended compatibly.** `fastpool-max500-signer-manager` accepts its own three-field tuple and the reference implementation's two-field one, filling in `min-claim` with `max-fee` plus 547 when it is absent. That default is the lowest value it will accept, so a staker rolling over from a reference-implementation signer gets no meaningful floor until they set one.

**Where the value can be changed differs.** On the first reference implementation the only writer is `validate-stake!`, so changing a payout address means another staking transaction, which is refused during the prepare phase. `fastpool-max500-signer-manager` and `signer-manager-v2` add `set-payout-config` and `clear-payout-config` as direct staker calls. Both assert `contract-caller` equals `tx-sender`, so an operator or an intermediary contract cannot call them for a staker.

`validate-stake!` fires again on every `stake-update`, so a second call overwrites whatever the first stored, giving stakers rotation for free.

A later call with calldata of `none` behaves differently per manager. The first reference manager **deletes** the stored entry, so a staker who re-stakes without resupplying their address reverts to sBTC payouts with no error. `signer-manager-v2` keeps the stored config.

### Deploy your contract

Deploy `signer-manager-v2`, the current reference signer-manager. Its reference deployments carry the exact code for each network:

| Network | Reference deployment                                                                                                                                                     |
| ------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Mainnet | [`SP1HQ49H7EQ42SFJYVHRM3T7JBW2GWTG98M53JHC1.signer-manager-v2`](https://explorer.hiro.so/txid/SP1HQ49H7EQ42SFJYVHRM3T7JBW2GWTG98M53JHC1.signer-manager-v2?chain=mainnet) |
| Testnet | [`ST1HQ49H7EQ42SFJYVHRM3T7JBW2GWTG98Q0EC0GM.signer-manager-v2`](https://explorer.hiro.so/txid/ST1HQ49H7EQ42SFJYVHRM3T7JBW2GWTG98Q0EC0GM.signer-manager-v2?chain=testnet) |

Copy the source of the deployment for your network from the explorer and deploy that file. Both deployments are [`signer-manager-v2.clar` at `stacks-core` `4fea45d`](https://github.com/stacks-network/stacks-core/blob/4fea45dc49c981c416243198ecae77c4bc20e785/contrib/core-contract-tests/contracts/signer-manager-v2.clar) with that network's pox-5 and sBTC principals.

* Stakers choose where rewards go: a Bitcoin address through an sBTC withdrawal, or sBTC to themselves or another principal on the same network. Anyone can trigger a staker's payout, but only the staker can trigger a Bitcoin payout below their `min-claim` floor.
* `settle-staker-rewards` moves a staker's rewards into a pending balance, and `payout` pays the balance out. Small rewards accumulate and pay one Bitcoin fee instead of one per cycle.
* The admin sets a fee ceiling with `set-max-fees`. The ceiling can only be lowered, and `update-fees` rejects any fee above it. A new deployment starts at 10,000 bips, so set the ceiling right after deploying. Stakers read it with `get-max-fees-bips`.
* `update-admin` refuses to remove the last admin (`ERR_LAST_ADMIN (u1018)`), so the contract always has one.
* Anyone can retry a rejected sBTC withdrawal with `retry-failed-withdrawal`, or return it to the staker's pending balance with `reclaim-failed-withdrawal`.
* Payout configs, `withdraw-fees` and `sweep-fee-refunds` reject a recipient on another network, where sBTC could never move again, and the manager itself (`ERR_INVALID_RECIPIENT (u1022)`).
* An optional allowlist, off by default, limits who can stake. Turning it on unstakes nobody, but stakers who are not listed can no longer extend or update their stake.

#### Other signer-managers on mainnet

The trait allows other designs, and operators have deployed them. Each deployment is immutable, so read the one you stake to or deploy:

* [`fastpool-max500-signer-manager`](https://explorer.hiro.so/txid/SPMPMA1V6P430M8C91QS1G9XJ95S59JS1TZFZ4Q4.fastpool-max500-signer-manager?chain=mainnet) caps the fee at 500 bips (`MAX_FEE_BIPS u500`, 5%) and blocks an admin from removing themselves (`ERR_CANNOT_REMOVE_SELF`), so it cannot be left with no admin. It delays fee increases by two reward cycles and credits unused sBTC withdrawal fees back to stakers. The tighter limits matter most for a public pool, where stakers hand STX to an operator they do not know. `signer-manager-v2` adopted several of its changes and replaced the fixed cap with an admin-set ceiling.
* [`native-pool-signer-manager`](https://explorer.hiro.so/txid/SP4SZE494VC2YC5JYG7AYFQ44F5Q4PYV7DVMDPBG.native-pool-signer-manager?chain=mainnet) is a different contract implementing the same trait rather than a variant of the reference. It gates entry on an external allowlist, takes no fee of its own, offers no Bitcoin payout election, and its `claim-staker-rewards` takes no staker argument, so each staker claims for themselves and nobody can claim on their behalf.
* [`juice-pool-sbtc-signer`](https://explorer.hiro.so/txid/SPV9K21TBFAK4KNRJXF5DFP8N7W46G4V9RCJDC22.juice-pool-sbtc-signer?chain=mainnet) pays rewards in STX and accepts STX-only stakes, not bonds. Its swap vault converts the sBTC rewards to STX in chunks, split across several routes, to limit slippage. After 432 Bitcoin blocks (about three days), `emergency-recover` ends a batch, and stakers receive any part not yet converted in sBTC.

Managers built from the first reference implementation are listed under [History: the first reference signer-manager](deploy-a-signer-manager-contract.md#history-the-first-reference-signer-manager).

Because each deployment is immutable, "the reference implementation" is not one thing on chain. It is whichever revision its operator deployed on the day they deployed. More managers will appear, and they differ in more than these properties. Read the one you deploy.

The fee ceiling and the admin model are properties of the contract you deploy, not of pox-5, and they cannot be changed afterwards.

Mainnet and testnet builds are not interchangeable. The embedded pox-5 boot principal and the sBTC contract addresses differ, so a mainnet build fails analysis on testnet.

{% hint style="danger" %}
Do not deploy the `stacks-core` test fixture under `contrib/core-contract-tests/`. Its pox-5 and sBTC principals do not match mainnet. Confirm the deployed principal on-chain afterwards. A transaction ID confirms submission, not success.
{% endhint %}

The deployer of `signer-manager-v2` becomes its first admin automatically (`(map-set admins tx-sender true)`).

### Grant the signer-manager permission: `grant-signer-key`

The grant comes first. Registration re-checks it, so a manager cannot register a key it has not already been granted. [Generate a Signer Signature](staking-stx/generate-signer-signature.md) has the `stacks-signer` command that produces one.

{% stepper %}
{% step %}
#### Build the SIP-018 grant message

`get-signer-grant-message-hash` hashes a slim tuple under a domain pinned to pox-5:

```clarity
(define-constant POX_5_SIGNER_DOMAIN {
    name: "pox-5-signer",
    version: "1.0.0",
    chain-id: chain-id,
})

;; hashed alongside:
{
    topic: "grant-authorization",
    signer-manager: signer-manager,
    auth-id: auth-id,
}
```

The grant binds a signer key to a signer-manager and **nothing else**: no `max-amount`, `period`, `reward-cycle`, or `pox-addr`. The on-chain grant map is keyed only on `{ signer-key, signer-manager }`; replay protection adds `auth-id` in a separate map.
{% endstep %}

{% step %}
#### Sign it off-chain, then submit from the manager

The signer-key holder signs the hash off-chain with `signSignerGrant`. The **signer-manager contract** then submits `grant-signer-key`, and `contract-caller` must be the manager itself:

```clarity
;; Only the signer contract itself can call this function to grant a signer key
(asserts! (is-eq contract-caller signer-manager)
    ERR_UNAUTHORIZED_SIGNER_REGISTRATION
)
```

`signer-manager-v2` wraps both calls in a single `register-self` entrypoint, submitting `grant-signer-key` and then `register-signer`. It rejects a trait argument other than its own principal with `ERR_INVALID_SIGNER_MANAGER (u1023)`.
{% endstep %}

{% step %}
#### Verify before submitting

* `fetchEligibleGrantSignerKey`: preflight, returns the failure reasons the call would hit
* `fetchSignerGrantMessageHash`: cross-check the hash against the chain
* `fetchVerifySignerKeyGrant`: is there already an active grant for this pair
* `fetchSignerKeyGrantUsed`: replay-guard check for a given `authId`
{% endstep %}
{% endstepper %}

```typescript
import {
  buildGrantSignerKey,
  fetchEligibleGrantSignerKey,
  signSignerGrant,
} from '@stacks/bitcoin-staking';

const signerSignature = signSignerGrant({
  signerManager,
  authId,
  chainId,
  privateKey: signer.privateKey,
});

const eligible = await fetchEligibleGrantSignerKey({
  signerKey: signer.publicKey,
  signerManager,
  authId,
  signerSignature,
  network,
});
if (!eligible.ok) {
  throw new Error('grant-signer-key would fail: u' + eligible.reasons.join(', u'));
}

const tx = await buildGrantSignerKey({
  signerKey: signer.publicKey,
  signerManager,
  authId,
  publicKey: user.stxPublicKey,
  signerSignature,
  fee: 10_000n,
  nonce,
  network,
});
```

{% hint style="danger" %}
Generate the signature on the signer host. Never paste a signer private key or seed phrase into a website, chat, or email.
{% endhint %}

{% hint style="info" %}
Builders in `@stacks/bitcoin-staking` attach no post-conditions and default to `Deny` mode. Any transaction you build that moves an asset needs explicit post-conditions.
{% endhint %}

### Register the signer key: `register-signer`

With the grant in place, the signer-manager contract calls `pox-5::register-signer` to bind itself to the signer key.

```clarity
;; Only the signer contract itself can register itself
(asserts! (is-eq contract-caller signer)
    ERR_UNAUTHORIZED_SIGNER_REGISTRATION
)
```

Same caller rule as the grant: `contract-caller` must equal the signer-manager. It cannot be forwarded through an intermediary contract, and it cannot be sent by an EOA on the manager's behalf. Violating this aborts with `ERR_UNAUTHORIZED_SIGNER_REGISTRATION (u26)`.

Read the registered key back on-chain with `get-signer-info`, or via `fetchSignerInfo` in the SDK.

### Revoke a grant: `revoke-signer-grant`

Takes `signer-manager` first, then `signer-key`. It must be sent **directly** by the Stacks principal derived from the signer key. `contract-caller` is the authorization, so it cannot be forwarded through an intermediary contract, and no SIP-018 message is needed:

```clarity
(asserts!
    (is-eq
        (unwrap-panic (principal-construct?
            (if is-in-mainnet
                STACKS_ADDR_VERSION_MAINNET
                STACKS_ADDR_VERSION_TESTNET
            )
            (hash160 signer-key)
        ))
        contract-caller
    )
    ERR_UNAUTHORIZED
)
```

Calling from any other principal fails with `ERR_UNAUTHORIZED (u1)`.

Revoking is not a kill switch. It blocks future `register-signer` calls for that pair, and because every new-stake entrypoint re-checks the grant, it also stops an already-registered manager accepting **new** stake. Existing positions are left alone: the manager's `signers` entry stays intact so outstanding obligations can still be settled, and those positions wind down as their bonds and stakes expire.

### Error codes

From pox-5:

| Code  | Constant                               | Meaning                                                                                                      |
| ----- | -------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| `u1`  | `ERR_UNAUTHORIZED`                     | `revoke-signer-grant` sent by a principal other than the one derived from the signer key.                    |
| `u12` | `ERR_SIGNER_KEY_GRANT_USED`            | Replay protection. `(signer-key, signer-manager, auth-id)` already used.                                     |
| `u13` | `ERR_INVALID_SIGNATURE_RECOVER`        | Could not recover a public key from the 65-byte RSV signature.                                               |
| `u14` | `ERR_INVALID_SIGNATURE_PUBKEY`         | Recovered pubkey does not match the `signer-key` argument.                                                   |
| `u17` | `ERR_SIGNER_KEY_GRANT_NOT_FOUND`       | A staking or registration entrypoint ran against a `(signer-manager, signer-key)` pair with no active grant. |
| `u26` | `ERR_UNAUTHORIZED_SIGNER_REGISTRATION` | `register-signer` or `grant-signer-key` invoked with `contract-caller != signer-manager`.                    |
| `u49` | `ERR_REENTRANT_CALL`                   | Reentrant call into pox-5 while a `signer-manager-validate-stake` call was in flight.                        |

`signer-manager-v2` has its own separate error namespace, which you will hit during setup and distribution rather than staking:

| Code    | Constant                         | Meaning                                                                                                                  |
| ------- | -------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| `u1001` | `ERR_NO_CLAIMABLE_REWARDS`       | Nothing to settle for the staker in that cycle.                                                                          |
| `u1002` | `ERR_UNAUTHORIZED_ADMIN`         | An admin-only call from a non-admin.                                                                                     |
| `u1003` | `ERR_INVALID_CALLDATA`           | `signer-calldata` did not deserialize into the payout config tuple.                                                      |
| `u1004` | `ERR_INVALID_POX_ADDR`           | The payout Bitcoin address fails the sBTC withdrawal contract's `validate-recipient`, or its version is not 1 byte.      |
| `u1005` | `ERR_INVALID_FEES_BIPS`          | A fee of `u10000` bips or more.                                                                                          |
| `u1006` | `ERR_UNAUTHORIZED_CALLER`        | `validate-stake!` invoked by something other than pox-5, or an admin or staker function called through another contract. |
| `u1007` | `ERR_INSUFFICIENT_FEES`          | Attempted to withdraw more fees than have accrued.                                                                       |
| `u1008` | `ERR_UNKNOWN_WITHDRAWAL_REQUEST` | Settlement or reclaim referenced a withdrawal request the manager has no record of.                                      |
| `u1009` | `ERR_WITHDRAWAL_NOT_REJECTED`    | Reclaim attempted on a withdrawal the sBTC registry has not rejected.                                                    |
| `u1010` | `ERR_NO_REFUNDS`                 | Nothing available to sweep.                                                                                              |
| `u1011` | `ERR_WITHDRAWAL_NOT_ACCEPTED`    | Settlement attempted on a withdrawal the sBTC registry has not accepted.                                                 |
| `u1012` | `ERR_INSUFFICIENT_PENDING`       | Payout with a pending balance of zero.                                                                                   |
| `u1013` | `ERR_BELOW_MIN_CLAIM`            | Someone other than the staker triggered a Bitcoin payout below the staker's `min-claim`.                                 |
| `u1014` | `ERR_BELOW_DUST_LIMIT`           | After `l1-fee`, the Bitcoin payout does not exceed the sBTC dust limit of 546 sats.                                      |
| `u1015` | `ERR_NOT_ALLOWLISTED`            | The allowlist is on and the staker is not listed.                                                                        |
| `u1016` | `ERR_FEES_ABOVE_MAX`             | `update-fees` above the ceiling, or `set-max-fees` below the current fee.                                                |
| `u1017` | `ERR_MAX_FEES_INCREASE`          | `set-max-fees` above the current ceiling.                                                                                |
| `u1018` | `ERR_LAST_ADMIN`                 | `update-admin` would remove the last admin.                                                                              |
| `u1019` | `ERR_INVALID_PAYOUT_CONFIG`      | A payout config sets both `l1-withdrawal` and `sbtc-recipient`.                                                          |
| `u1020` | `ERR_INSUFFICIENT_RESERVE`       | The staker has rewards in pox-5 that the cycle's reserve does not cover. Call `claim-rewards` for the cycle first.       |
| `u1021` | `ERR_ADMIN_UNCHANGED`            | `update-admin` would not change the admin's status.                                                                      |
| `u1022` | `ERR_INVALID_RECIPIENT`          | A payout or fee recipient is on another network, or is the manager itself.                                               |
| `u1023` | `ERR_INVALID_SIGNER_MANAGER`     | `register-self` was given a signer-manager other than its own principal.                                                 |

The first reference manager uses `u1001` through `u1011` under the same constant names. Other managers do not share the namespace. `fastpool-max500-signer-manager` uses `u1012` through `u1017` for different errors: its `u1015` is `ERR_CANNOT_REMOVE_SELF`, where `signer-manager-v2` uses `u1015` for `ERR_NOT_ALLOWLISTED`. `native-pool-signer-manager` uses `u37001` through `u37003` and reuses none of the codes above. Do not map a manager error by number without knowing which contract produced it.

### Signer fees

A signer-manager may take a commission on the rewards it distributes. This is contract-level logic, not a pox-5 protocol feature: pox-5 settles per-staker rewards to the manager, and the manager decides whether to retain a fee before onward distribution.

In `signer-manager-v2`:

* `update-fees` sets the fee, in basis points, up to the ceiling. Admin-only. The default at deploy is `u0`. A fee of `u10000` or more fails with `ERR_INVALID_FEES_BIPS (u1005)`, and a fee above the ceiling fails with `ERR_FEES_ABOVE_MAX (u1016)`.
* `set-max-fees` lowers the ceiling permanently. Admin-only. It cannot raise the ceiling (`ERR_MAX_FEES_INCREASE (u1017)`) or set it below the current fee. A new deployment starts at `u10000`, so until an admin lowers it, `update-fees` accepts any fee from 0% to 99.99%.
* The first `claim-rewards` call for a reward cycle records the fee for that cycle, and `get-fee-bips-for-cycle` reads it back. A fee change applies to every cycle that `claim-rewards` has not pulled yet, including rewards earned before the change.
* `withdraw-fees` collects accrued fees, taking an amount and a recipient. Admin-only, and capped at what has accrued.

Admin calls require a direct call from an admin EOA: `authorize-admin` asserts `(is-eq contract-caller tx-sender)`, so admin actions cannot be proxied through another contract.

The fee is a percentage of sBTC rewards, deducted before payout, including before an sBTC-to-L1 BTC withdrawal. It applies to both bond participants and STX-only stakers. [Take a Signer Fee](take-a-signer-fee.md) covers the operator workflow in detail.

### Use stacks-cli to deploy the signer manager contract

`stacks-cli` is the binary from `stacks-core`. It ships in the node image alongside `stacks-signer`, so there is nothing to build.

You need the `signer-manager-v2` source for your network, a hot key to deploy with, and a cold key to hand admin control to. **Fund the cold key too**: it signs the last steps and pays those fees itself.

The CLI cannot sign with a hardware wallet or a multisig, so the deploying key is always hot and the rotation in steps 4 and 5 is part of the deployment rather than an optional hardening pass.

Examples use `docker`. For Fedora, RHEL and immutable Linux, see the note at the end of this section.

#### Setup

```bash
IMG=ghcr.io/stacks-network/stacks-core:4.1.0@sha256:cfed9f75fac76b76247da59cd9a2479123e1243dae083e20c8248e3d875a1fb2
read -rs STX_SK && export STX_SK
```

`read -rs` takes the key without echoing it and keeps it out of shell history.

Both variables live only in the current shell. Re-run this block in a new terminal. If you forget, the failure gives no hint: with `$IMG` empty, the runtime reads the next word as the image name and reports `short-name resolution enforced but cannot prompt without a TTY`.

#### How broadcasting works

Every command below writes a signed transaction as hex to stdout and stops. The CLI never broadcasts. Each step therefore ends the same way:

```bash
python3 -c "import binascii;open('tx.bin','wb').write(binascii.unhexlify(open('tx.hex').read().strip()))"
curl -sS -X POST -H "Content-Type: application/octet-stream" --data-binary @tx.bin \
  https://api.mainnet.hiro.so/v2/transactions   # or your own node RPC
```

A transaction ID confirms submission, not success. Confirm each step landed before starting the next, and increment the nonce as you go.

#### 1. Deploy

```bash
docker run --rm -e STX_SK -v ./signer-manager.clar:/tmp/sm.clar:ro $IMG \
  stacks-cli publish "$STX_SK" <fee> <nonce> <contract-name> /tmp/sm.clar > tx.hex
```

Five positionals in that order. Add `--testnet` for the default testnet, or `--testnet=0x<chain-id>` for a custom one.

Broadcast, then confirm the contract published.

#### 2. Generate the signer-key grant

Run this on the signer host, where the key and config already live.

```bash
docker run --rm -v /etc/stacks-signer/config.toml:/tmp/signer.toml:ro $IMG \
  stacks-signer generate-staking-signature \
  --config /tmp/signer.toml \
  --signer-manager <deployer-address>.<contract-name> \
  --auth-id <unique-uint> \
  --json
```

Output is JSON containing `signerKey`, `signerSignature` and `authId`. It contains no private key, which is what makes it safe to move to wherever you build the next transaction.

`auth-id` is a replay guard. The tuple of signer key, signer manager and auth-id can be consumed once.

**The grant is bound to the network in your config.** There is no chain-id flag; it comes from the `network` field. A grant generated against the wrong network aborts at the next step with `ERR_INVALID_SIGNATURE_PUBKEY (u14)`, which reads as a wrong-key problem and sends you looking in the wrong place.

#### 3. Register the manager against the signer key

Admin-only, so run it while the deploying key is still the admin. The three values come from step 2.

```bash
docker run --rm -e STX_SK $IMG \
  stacks-cli contract-call "$STX_SK" <fee> <nonce> \
  <deployer-address> <contract-name> register-self \
  -e \'<deployer-address>.<contract-name> \
  -e 0x<signerKey> \
  -e u<authId> \
  -e 0x<signerSignature> > tx.hex
```

The first argument is a trait reference, passed as the contract's own principal.

#### 4. Add the cold admin, from the hot deploy key

```bash
docker run --rm -e STX_SK $IMG \
  stacks-cli contract-call "$STX_SK" <fee> <nonce> \
  <deployer-address> <contract-name> update-admin \
  -e \'SP<COLD-ADMIN-PRINCIPAL> -e true > tx.hex
```

Arguments come in flag and value pairs, `-e` to evaluate or `-x` for a hex-serialized Clarity value. The backslash-escaped apostrophe is the form the tool's own help uses for a principal literal.

#### 5. Remove the hot key, from the cold admin

Load the cold key into `STX_SK` and repeat with `false`. This proves the cold key can sign and retires the hot key in one call.

```bash
docker run --rm -e STX_SK $IMG \
  stacks-cli contract-call "$STX_SK" <fee> <nonce> \
  <deployer-address> <contract-name> update-admin \
  -e \'SP<HOT-DEPLOYER-PRINCIPAL> -e false > tx.hex
```

**Keep the signer key.** Rotating admin does not transfer everything. Revoking a grant is authorized by the signer key, not by admin status, so a cold admin cannot revoke.

`signer-manager-v2` rejects the removal of the last admin with `ERR_LAST_ADMIN (u1018)`, so no order of these calls leaves the contract without an admin.

#### 6. Set the fee ceiling, from the cold admin

```bash
docker run --rm -e STX_SK $IMG \
  stacks-cli contract-call "$STX_SK" <fee> <nonce> \
  <deployer-address> <contract-name> set-max-fees \
  -e u500 > tx.hex
```

`u500` caps the fee at 5%. Use the ceiling you commit to your stakers, because it can only go down afterwards. Read it back with `get-max-fees-bips`.

#### Revoking, from the CLI

Not part of setup. This call goes to `pox-5`, not to your manager, and is authorized by the signer key rather than by admin status.

```bash
docker run --rm -e STX_SK $IMG \
  stacks-cli contract-call "$STX_SK" <fee> <nonce> \
  SP000000000000000000002Q6VF78 pox-5 revoke-signer-grant \
  -e \'<deployer-address>.<contract-name> \
  -e 0x<signerKey> > tx.hex
```

Argument order is `signer-manager` then `signer-key`, the reverse of `grant-signer-key`. Getting it backwards aborts with `ERR_UNAUTHORIZED (u1)`, which looks like a permissions problem.

**The registration is expected to persist.** `get-signer-info` still resolves your manager to that signer key after a successful revoke. Check grant state, not registration. See [Revoke a grant](deploy-a-signer-manager-contract.md#revoke-a-grant-revoke-signer-grant) for why.

#### On Fedora, RHEL and immutable Linux

Substitute `podman` for `docker`. The commands are otherwise identical, with one exception.

SELinux relabels bind mounts, so the two steps that mount a file, the deploy and the grant, need `z`:

```bash
podman run --rm -e STX_SK -v ./signer-manager.clar:/tmp/sm.clar:ro,z $IMG \
  stacks-cli publish "$STX_SK" <fee> <nonce> <contract-name> /tmp/sm.clar > tx.hex
```

Without it the container cannot read the file and the tool reports `IO error reading CLI input: Permission denied (os error 13)`.

#### Which key does which call

`register-self`, `update-admin`, `update-fees`, `set-max-fees`, `withdraw-fees`, `sweep-fee-refunds`, `set-use-allowlist`, `set-allowlisted` and `set-token-uri` are admin-gated. `revoke-signer-grant` is gated on the signer key. In a normal setup those are different keys and different people.

Admin calls cannot be proxied: `authorize-admin` asserts `contract-caller` equals `tx-sender`, so an admin action must be a direct top-level call from the admin principal. A CLI-signed transaction satisfies this; a call routed through another contract does not.

#### Why there is no Clarity version flag

`publish` emits payload type `0x01` (`SmartContract`) with no version byte. The node deploys it as Clarity 7, the only version a new contract can use since Epoch 4.1. The node rejects payload type `0x06` (`VersionedSmartContract`), whichever version it names.

### What changed from PoX-4

If you operated under PoX-4, three things are different.

A signer used to be a `{ btcRewardAddress, signerKey }` tuple in a reward set. It is now a contract principal with one associated signer key.

PoX-4 scoped every staking call with a per-transaction signer signature carrying an amount, a period, and a pox-addr. PoX-5 replaces all of that with the one-time grant above, which carries a signer-manager and an `auth-id` and nothing else. See [Generate a Signer Signature](staking-stx/generate-signer-signature.md).

Reward routing has moved out of the protocol. `register-for-bond` carries no `pox-addr` argument, and pox-5 pays sBTC to the manager rather than BTC to an address in a reward set. Electing a native BTC payout is now a signer-manager concern, handled through `signer-calldata`.

### History: the first reference signer-manager

The first reference, `signer-manager.clar`, shipped with PoX-5 in `stacks-core` 4.0.0. It accepts any fee from 0 to 99.99%, lets an admin remove any admin including themselves, and pays each claim out on its own. Managers deployed from it remain valid and keep working:

* [`fastpool-1-signer-manager`](https://explorer.hiro.so/txid/SP21YTSM60CAY6D011EZVEVNKXVW8FVZE198XEFFP.fastpool-1-signer-manager?chain=mainnet) matches the [signer-sidekick build of the first reference](https://github.com/stx-labs/signer-sidekick/blob/11f8ff79e309db14357c4adfbbe31e1aeb7cd17e/contracts/reference-manager/generated/mainnet/signer-manager.clar).
* [`xverse-signer-manager-1`](https://explorer.hiro.so/txid/SP8HK160YD5GHXP69VGA0TC7AQJ1X4CDW3XVERSE.xverse-signer-manager-1?chain=mainnet) is an **earlier revision** of the first reference, with identical behavior for stakers. The one difference is for integrators: its `claim-staker-rewards` returns only the amount claimed, where later revisions return `{ earned, withdrawal-request }`. Code that reads the sBTC withdrawal request ID from the call return will not work against it.

Its calldata is the two-field `{ pox-addr: { version, hashbytes }, max-fee }`. `validate-stake!` validates the address with `check-pox-addr` and stores it in a `pox-addrs` map keyed by the staker principal. Clients read it with `get-pox-addr`, which returns `(optional { pox-addr: { version: (buff 1), hashbytes: (buff 32) }, max-fee: uint })`. At claim time `claim-staker-rewards` calls `sbtc-withdrawal::initiate-withdrawal-request` when an entry exists, and transfers sBTC directly when none does. `max-fee` is the fee ceiling it passes to the sBTC withdrawal contract.

The first reference has no on-chain guard against removing the last admin. `(update-admin tx-sender false)` as the only admin permanently bricks every admin function, including `withdraw-fees`, and any accrued sBTC becomes unreachable. On these managers the rotation order in steps 4 and 5 is the only protection. A wallet that is not an admin fails with `ERR_UNAUTHORIZED_ADMIN (u1002)` and changes nothing, so whoever succeeds at the removal is not the last admin.
