# sbtc

Build and manage sBTC deposits and withdrawals on Bitcoin and Stacks.

The `sbtc` package provides functions for creating sBTC deposits on Bitcoin and interacting with the sBTC protocol across Bitcoin and Stacks networks.

## Installation

```bash
npm install sbtc@^0.4.0 @scure/btc-signer@~2.4.1
```

The complete deposit example uses `@scure/btc-signer` directly. Use the same 2.4.x version as `sbtc`, because TypeScript rejects a `Transaction` from another version.

This page covers `sbtc` 0.4.0 and later, which requires Node.js 22.12 or later.

{% hint style="warning" %}
Use the V2 functions for new deposits. Don't use `sbtc` 0.3.2 or earlier for new mainnet deposits: those versions only build V1 deposits, and the mainnet registry no longer holds the V1 signers' key. The signers can't sweep the resulting address, and the depositor has to wait for the reclaim lock time to get the BTC back.
{% endhint %}

For a walkthrough, see [Depositing: Pegging BTC into sBTC](https://app.gitbook.com/s/Zz9BLmTU9oydDpL3qiUh/more-guides/sbtc/bridging-bitcoin/btc-to-sbtc).

## Deposit functions

### buildSbtcDepositAddressV2

`buildSbtcDepositAddressV2` creates a Bitcoin address for an sBTC deposit, along with the scripts and metadata needed to notify the signers and to reclaim the deposit.

Signature

```ts
function buildSbtcDepositAddressV2(options: SbtcDepositAddressV2Options): {
  address: string;
  depositScript: string;
  reclaimScript: string;
  stacksAddress: string;
  maxSignerFee: number;
  trOut: P2TROut;
}
```

Parameters

| Name                 | Type                | Required | Description                                                                              |
| -------------------- | ------------------- | -------- | ---------------------------------------------------------------------------------------- |
| `signerIdentityKeys` | `readonly string[]` | Yes      | Compressed public keys of the signers, from `fetchSignerKeySet`                          |
| `signaturesRequired` | `number`            | Yes      | Number of signatures needed to spend the deposit, from `fetchSignerKeySet`               |
| `stacksAddress`      | `string`            | Yes      | Stacks address or contract to receive sBTC                                               |
| `reclaimPublicKey`   | `string`            | Yes      | 32-byte x-only public key for reclaiming the deposit, as 64 hex characters               |
| `maxSignerFee`       | `number`            | No       | Most that can be deducted for the Bitcoin miner fee when the deposit is swept, in sats (default: 80,000). The signers don't take a cut |
| `reclaimLockTime`    | `number`            | No       | Blocks to wait after confirmation before reclaiming, from 0 to 65,535 (default: 950). Avoid very short lock times, because the signers won't sweep a deposit that is about to become reclaimable |
| `network`            | `BitcoinNetwork`    | No       | Bitcoin network to use (default: `MAINNET`)                                              |

Example

```ts
import { buildSbtcDepositAddressV2, SbtcApiClientMainnet } from 'sbtc';

const client = new SbtcApiClientMainnet();

const deposit = buildSbtcDepositAddressV2({
  ...(await client.fetchSignerKeySet()),
  stacksAddress: 'SP3FGQ8Z7JY9BWYZ5WM53E0M9NK7WHJF0691NZ159',
  reclaimPublicKey,
  maxSignerFee: 20_000 // Max Bitcoin miner fee deducted from the deposit
});

// Sign a transaction that pays deposit.address, call client.notifySbtc, then broadcast it
```

Save `depositScript`, `reclaimScript`, `stacksAddress` and `maxSignerFee` before sending any BTC. The deposit script only contains a hash of the Stacks address and maximum fee, so they can't be recovered from the Bitcoin transaction.

### buildSbtcDepositTxV2

`buildSbtcDepositTxV2` creates a Bitcoin transaction that contains only the deposit output. Your wallet must add the inputs, transaction fee and change. To add them yourself, use [`paymentInfo`](sbtc.md#paymentinfo).

Signature

```ts
function buildSbtcDepositTxV2(options: SbtcDepositTxV2Options): {
  transaction: Transaction;
  // ...and every field buildSbtcDepositAddressV2 returns
}
```

Parameters

Takes every parameter of `buildSbtcDepositAddressV2`, plus:

| Name         | Type               | Required | Description                   |
| ------------ | ------------------ | -------- | ----------------------------- |
| `amountSats` | `number \| bigint` | Yes      | Amount to deposit in satoshis |

Example

```ts
import { buildSbtcDepositTxV2, SbtcApiClientMainnet } from 'sbtc';

const client = new SbtcApiClientMainnet();

const deposit = buildSbtcDepositTxV2({
  ...(await client.fetchSignerKeySet()),
  amountSats: 100_000,
  stacksAddress: 'SP3FGQ8Z7JY9BWYZ5WM53E0M9NK7WHJF0691NZ159',
  reclaimPublicKey
});

// Pass the PSBT to your wallet to fund and sign
const psbt = deposit.transaction.toPSBT();
```

### paymentInfo

`paymentInfo` selects UTXOs to pay for a transaction's outputs and fee. Use it with `buildSbtcDepositTxV2` when your app funds the deposit itself. If the user's wallet funds the deposit, the wallet does this for you.

Signature

```ts
function paymentInfo(options: {
  tx: Transaction;
  feeRate: number;
  utxos: UtxoWithTx[];
  utxoToSpendable: Partial<SpendableByScriptTypes>;
}): Promise<{
  inputs: TransactionInputUpdate[];
  totalSats: bigint;
  changeSats: bigint;
}>
```

Parameters

| Name              | Type                              | Required | Description                                                                                                                                                                                                            |
| ----------------- | --------------------------------- | -------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `tx`              | `Transaction`                     | Yes      | Transaction with the outputs to pay for                                                                                                                                                                                |
| `feeRate`         | `number`                          | Yes      | Fee rate in sat/vbyte                                                                                                                                                                                                  |
| `utxos`           | `UtxoWithTx[]`                    | Yes      | UTXOs to choose from, for example from `fetchUtxos`. They're used in the order given                                                                                                                                   |
| `utxoToSpendable` | `Partial<SpendableByScriptTypes>` | Yes      | How to spend each address type. `DEFAULT_UTXO_TO_SPENDABLE` covers Native SegWit (P2WPKH). For P2SH addresses, add `sh: shUtxoToSpendable.bind(null, network, paymentPublicKey)`. UTXOs of any other type are skipped |

It throws `Not enough funds` if the UTXOs can't cover the outputs and the fee.

Example

```ts
import {
  buildSbtcDepositTxV2,
  DEFAULT_UTXO_TO_SPENDABLE,
  dustMinimum,
  MAINNET,
  paymentInfo,
  SbtcApiClientMainnet,
  VSIZE_INPUT_P2WPKH
} from 'sbtc';

const client = new SbtcApiClientMainnet();
const paymentAddress = 'bc1qw508d6qejxtdg4y5r3zarvary0c5xw7kv8f3t4';

const { transaction, ...deposit } = buildSbtcDepositTxV2({
  ...(await client.fetchSignerKeySet()),
  amountSats: 100_000,
  stacksAddress: 'SP3FGQ8Z7JY9BWYZ5WM53E0M9NK7WHJF0691NZ159',
  reclaimPublicKey
});

// Select the UTXOs and add them as inputs
const feeRate = await client.fetchFeeRate('medium');
const payment = await paymentInfo({
  tx: transaction,
  feeRate,
  utxos: await client.fetchUtxos(paymentAddress),
  utxoToSpendable: DEFAULT_UTXO_TO_SPENDABLE
});
for (const input of payment.inputs) transaction.addInput(input);

// Add a change output, after paying for its size. 68 vbytes is more than any standard output needs
const change = payment.changeSats - BigInt(Math.ceil(VSIZE_INPUT_P2WPKH * feeRate));
if (change > Math.max(546, dustMinimum(VSIZE_INPUT_P2WPKH, feeRate))) {
  transaction.addOutputAddress(paymentAddress, change, MAINNET);
}
```

{% hint style="warning" %}
`paymentInfo` doesn't add the inputs or the change output. If you leave out the change output, the rest of the selected BTC goes to miners.
{% endhint %}

### buildSbtcReclaimTxV2

`buildSbtcReclaimTxV2` creates the transaction that returns an unswept deposit to the depositor. Bitcoin nodes accept it once `reclaimLockTime` blocks have passed since the deposit confirmed.

Signature

```ts
function buildSbtcReclaimTxV2(options: SbtcReclaimTxV2Options): Transaction
```

Parameters

| Name             | Type               | Required | Description                                 |
| ---------------- | ------------------ | -------- | ------------------------------------------- |
| `depositScript`  | `string`           | Yes      | The original deposit script                 |
| `reclaimScript`  | `string`           | Yes      | The original reclaim script                 |
| `txid`           | `string`           | Yes      | Transaction ID of the deposit               |
| `vout`           | `number`           | No       | Output index of the deposit (default: 0)    |
| `amountSats`     | `number \| bigint` | Yes      | Exact amount of the deposit output          |
| `bitcoinAddress` | `string`           | Yes      | Address to send the reclaimed BTC to        |
| `feeRate`        | `number`           | Yes      | Fee rate in sat/vbyte                       |
| `network`        | `BitcoinNetwork`   | No       | Bitcoin network to use (default: `MAINNET`) |

Example

```ts
import { buildSbtcReclaimTxV2 } from 'sbtc';

const reclaim = buildSbtcReclaimTxV2({
  depositScript,
  reclaimScript,
  txid,
  vout,
  amountSats: 100_000,
  bitcoinAddress: 'bc1qw508d6qejxtdg4y5r3zarvary0c5xw7kv8f3t4',
  feeRate: await client.fetchFeeRate('medium')
});

const psbt = reclaim.toPSBT(); // for the depositor's wallet to sign
```

See [Reclaiming a deposit](https://app.gitbook.com/s/Zz9BLmTU9oydDpL3qiUh/more-guides/sbtc/bridging-bitcoin/btc-to-sbtc#reclaiming-a-deposit) for how to sign, finalize and broadcast it.

### Lower-level builders

| Function                   | Returns                                                        |
| -------------------------- | -------------------------------------------------------------- |
| `buildSbtcDepositScriptV2` | The deposit script, as bytes                                   |
| `buildSbtcDepositTrV2`     | The Taproot output, with the deposit and reclaim scripts       |
| `buildSbtcReclaimScript`   | The reclaim script, as bytes. V1 and V2 deposits both use it   |

### V1 functions

These functions are deprecated. They need the signers' aggregate public key, which the mainnet registry no longer holds.

| Deprecated                | Use instead                                                               |
| ------------------------- | ------------------------------------------------------------------------- |
| `buildSbtcDepositAddress` | `buildSbtcDepositAddressV2`                                               |
| `buildSbtcDepositTx`      | `buildSbtcDepositTxV2`                                                    |
| `buildSbtcDepositTr`      | `buildSbtcDepositTrV2`                                                    |
| `buildSbtcDepositScript`  | `buildSbtcDepositScriptV2`                                                |
| `sbtcDepositHelper`       | `buildSbtcDepositAddressV2` if the wallet funds the deposit, or `buildSbtcDepositTxV2` with [`paymentInfo`](sbtc.md#paymentinfo) to select UTXOs yourself |
| `buildSbtcReclaimTx`      | `buildSbtcReclaimTxV2`. Keep `buildSbtcReclaimTx` for existing V1 deposits |

## API clients

### SbtcApiClientMainnet

`SbtcApiClientMainnet` provides mainnet API access for sBTC operations.

```ts
import { SbtcApiClientMainnet } from 'sbtc';

const client = new SbtcApiClientMainnet();
```

### SbtcApiClientTestnet

`SbtcApiClientTestnet` provides testnet API access for sBTC operations.

```ts
import { SbtcApiClientTestnet } from 'sbtc';

const client = new SbtcApiClientTestnet();
```

### SbtcApiClientDevenv

`SbtcApiClientDevenv` provides local development API access.

```ts
import { SbtcApiClientDevenv } from 'sbtc';

const client = new SbtcApiClientDevenv();
```

## Client methods

### fetchSignerKeySet

`fetchSignerKeySet` retrieves the signers' public keys and signature threshold from the sBTC registry. Pass the result to the V2 deposit functions, which derive the signers' Bitcoin keys from it. Fetch it each time you build a deposit, because it changes when the signers rotate their keys.

```ts
const signerSet = await client.fetchSignerKeySet();
// { signerIdentityKeys: ['0208ab02f3...', ...], signaturesRequired: 11 }
```

### fetchSignersPublicKey

Deprecated. `fetchSignersPublicKey` retrieves the signers' V1 aggregate public key. It throws on mainnet, where the registry no longer holds one. Use `fetchSignerKeySet`.

### fetchSignersAddress

Deprecated. `fetchSignersAddress` derives a Bitcoin address from the V1 aggregate public key, so it also throws on mainnet.

### fetchFeeRate

`fetchFeeRate` retrieves current Bitcoin network fee rates.

```ts
const feeRate = await client.fetchFeeRate('medium');
// 15 (sat/vbyte)

// Also supports 'low' and 'high'
const lowFee = await client.fetchFeeRate('low');
const highFee = await client.fetchFeeRate('high');
```

### fetchUtxos

`fetchUtxos` retrieves unspent transaction outputs for a Bitcoin address.

```ts
const utxos = await client.fetchUtxos('bc1qw508d6qejxtdg4y5r3zarvary0c5xw7kv8f3t4');
// Array of UTXOs with transaction data
```

### broadcastTx

`broadcastTx` broadcasts a Bitcoin transaction to the network.

```ts
const txid = await client.broadcastTx(transaction);
// '7226e5d6...'
```

If the network rejects the transaction, `broadcastTx` returns the error message instead of throwing. Compare the result with `transaction.id` to check that it worked.

### notifySbtc

`notifySbtc` notifies the sBTC API about a deposit transaction. Call it before you broadcast the transaction, and broadcast as soon as it succeeds. If you can't get the transaction before it is broadcast, call it as soon as you can afterwards.

```ts
const response = await client.notifySbtc({
  depositScript,
  reclaimScript,
  stacksAddress,
  maxSignerFee,
  transaction,
  vout
});
// { version: 'v2', status: 'pending', bitcoinTxid: '7226e5d6...', ... }
```

| Name            | Type                    | Required | Description                                                    |
| --------------- | ----------------------- | -------- | -------------------------------------------------------------- |
| `depositScript` | `string`                | Yes      | Deposit script returned by the builder                         |
| `reclaimScript` | `string`                | Yes      | Reclaim script returned by the builder                         |
| `transaction`   | `Transaction \| string` | Yes      | The finalized Bitcoin transaction, or its hex                  |
| `vout`          | `number`                | No       | Output index of the deposit (default: 0)                       |
| `stacksAddress` | `string`                | V2 only  | Stacks address the deposit script commits to                   |
| `maxSignerFee`  | `number`                | V2 only  | Maximum fee the deposit script commits to                      |

For a V2 deposit, `notifySbtc` throws if `stacksAddress` or `maxSignerFee` is missing or doesn't match the deposit script, and if the API rejects the request.

### fetchDeposit

`fetchDeposit` retrieves the status of a deposit. It throws if the API doesn't know the deposit.

```ts
const deposit = await client.fetchDeposit({ txid, vout });
// { version: 'v2', status: 'confirmed', amount: 25696334, ... }
```

### fetchSbtcBalance

`fetchSbtcBalance` retrieves the sBTC balance for a Stacks address.

```ts
const balance = await client.fetchSbtcBalance('SP3FGQ8Z7JY9BWYZ5WM53E0M9NK7WHJF0691NZ159');
// 1000000n (in micro-sBTC)
```

## Configuration

### Client configuration options

| Name           | Type     | Description                                                            |
| -------------- | -------- | ---------------------------------------------------------------------- |
| `sbtcContract` | `string` | Address that deployed the sBTC contracts, or the token contract's full ID |
| `sbtcApiUrl`   | `string` | sBTC API (Emily) base URL                                              |
| `btcApiUrl`    | `string` | Bitcoin API base URL                                                   |
| `stxApiUrl`    | `string` | Stacks API base URL                                                    |

### Custom client configuration

```ts
import { SbtcApiClient } from 'sbtc';

const client = new SbtcApiClient({
  sbtcContract: 'SM3VDXK3WZZSA84XXFKAFAF15NNZX32CTSG82JFQ4',
  sbtcApiUrl: 'https://sbtc-emily.com',
  btcApiUrl: 'https://mempool.space/api',
  stxApiUrl: 'https://api.hiro.so'
});
```

## Complete deposit example

`fundAndSign` stands for your wallet's own API. It takes an unfunded PSBT, adds inputs, a fee and change, and returns the signed PSBT.

```ts
import { Transaction } from '@scure/btc-signer';
import { equalBytes } from '@scure/btc-signer/utils.js';
import { buildSbtcDepositTxV2, SbtcApiClientMainnet } from 'sbtc';

async function depositBtcForSbtc(
  reclaimPublicKey: string,
  fundAndSign: (psbt: Uint8Array) => Promise<Uint8Array>
) {
  const client = new SbtcApiClientMainnet();
  const stxAddress = 'SP3FGQ8Z7JY9BWYZ5WM53E0M9NK7WHJF0691NZ159';

  // 1. Create the deposit output
  const deposit = buildSbtcDepositTxV2({
    ...(await client.fetchSignerKeySet()),
    amountSats: 100_000,
    stacksAddress: stxAddress,
    reclaimPublicKey,
    maxSignerFee: 20_000
  });

  // 2. Save what you need to notify the signers and to reclaim
  const { depositScript, reclaimScript, stacksAddress, maxSignerFee } = deposit;

  // 3. Fund and sign the transaction
  const signedPsbt = await fundAndSign(deposit.transaction.toPSBT());
  const transaction = Transaction.fromPSBT(signedPsbt, { allowUnknownOutputs: true });
  if (!transaction.isFinal) transaction.finalize();

  // 4. Find the deposit output, since the wallet may reorder outputs
  let vout = 0;
  while (!equalBytes(transaction.getOutput(vout).script!, deposit.trOut.script)) vout++;

  // 5. Notify sBTC signers. This throws if the API doesn't accept the deposit
  await client.notifySbtc({
    depositScript,
    reclaimScript,
    stacksAddress,
    maxSignerFee,
    transaction,
    vout
  });

  // 6. Broadcast to Bitcoin network
  const txid = (await client.broadcastTx(transaction)).trim();
  if (txid !== transaction.id) throw new Error(`Broadcast failed: ${txid}`);
  console.log('Deposit submitted successfully:', txid);

  // 7. Check sBTC balance (after confirmation)
  const balance = await client.fetchSbtcBalance(stxAddress);
  console.log('sBTC balance:', balance);
}
```
