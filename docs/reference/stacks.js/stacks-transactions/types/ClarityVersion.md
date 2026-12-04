# ClarityVersion

Enum of Clarity language versions. A contract deploy does not need it. Leave `clarityVersion` unset and the node applies the current epoch's default Clarity version. Use the enum to read the version of an existing versioned deploy.

***

### Usage

Deploy without a version:

```ts
import { makeContractDeploy } from '@stacks/transactions';

const transaction = await makeContractDeploy({
  contractName: 'hello-world',
  codeBody: '(define-public (say-hello) (ok "hello world"))',
  senderKey: '<private-key-hex>',
  network: 'mainnet',
});
```

Read the version of a versioned deploy:

```ts
import { ClarityVersion, PayloadType } from '@stacks/transactions';

if (transaction.payload.payloadType === PayloadType.VersionedSmartContract) {
  console.log(ClarityVersion[transaction.payload.clarityVersion]);
}
```

#### Notes

* From `@stacks/transactions` 7.8.0, `makeContractDeploy` and `makeUnsignedContractDeploy` build an unversioned deploy by default. Earlier releases filled in `ClarityVersion.Clarity4`.
* The `clarityVersion` option is deprecated in 7.8.0. Setting it builds a versioned deploy (payload type `0x06`).
* From Epoch 4.1, every new contract must deploy as Clarity 7. You cannot deploy a new contract with an older Clarity version, and nodes reject a deploy that sets a Clarity version. Contracts deployed earlier keep their version.
* 7.8.0 has no `Clarity7` member.

[**Reference Link**](https://github.com/stx-labs/stacks.js/blob/d0b9f148cf2a52cef665cb7d2787dc160e0c5300/packages/transactions/src/constants.ts#L42-L55)

***

### Definition

```ts
enum ClarityVersion {
  Clarity1 = 1,
  Clarity2 = 2,
  Clarity3 = 3,
  Clarity4 = 4,
  Clarity5 = 5,
  Clarity6 = 6,
}
```

***

### Values

| Value      | Number | Description                                                                                                                                                                                                                                                                                                                                        |
| ---------- | ------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `Clarity1` | `1`    | Original Clarity version                                                                                                                                                                                                                                                                                                                           |
| `Clarity2` | `2`    | Clarity 2 with additional features                                                                                                                                                                                                                                                                                                                 |
| `Clarity3` | `3`    | Clarity 3 (Nakamoto)                                                                                                                                                                                                                                                                                                                               |
| `Clarity4` | `4`    | Clarity 4                                                                                                                                                                                                                                                                                                                                          |
| `Clarity5` | `5`    | Clarity 5, enabled with Stacks epoch 3.4                                                                                                                                                                                                                                                                                                           |
| `Clarity6` | `6`    | Clarity 6, enabled with Stacks epoch 4.0 (SIP-044). Adds `ed25519-verify`, `secp256k1-decompress?`, `get-bitcoin-tx-output?` and `verify-merkle-proof`, makes `concat` variadic, and replaces the `with-stacking` allowance with `with-staking` and `with-pox`. Details on [Epoch 4.0 Consensus Changes](../../../epoch-4-0-consensus-changes.md). |

***

### Availability

| Member     | Available from                                 |
| ---------- | ---------------------------------------------- |
| `Clarity4` | `@stacks/transactions` 7.3.0                   |
| `Clarity5` | `@stacks/transactions` 7.4.0, Stacks epoch 3.4 |
| `Clarity6` | `@stacks/transactions` 7.5.0, Stacks epoch 4.0 |
