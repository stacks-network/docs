# Depositing: Pegging BTC into sBTC

## Intro

This guides shows how you can integrate the deposit (peg-in) flow from your front-end app to allow users to peg BTC into sBTC on the Stacks network. For more information about sBTC and an explainer of its architecture, check out the general sBTC section [here](https://app.gitbook.com/s/H74xqoobupBWwBsVMJhK/sbtc) in the Learn category.

{% hint style="warning" %}
This guide builds V2 deposits and needs `sbtc` 0.4.0 or later, which requires Node.js 22.12 or later.

Don't use `sbtc` 0.3.2 or earlier for new mainnet deposits. Those versions only build V1 deposits, and the mainnet registry no longer holds the V1 signers' key. The address they return looks valid, but the signers can't sweep it, and the depositor can only get the BTC back by reclaiming it after the lock time. See [Migrating from V1](btc-to-sbtc.md#migrating-from-v1).
{% endhint %}

<details>

<summary>Full breakdown of the deposit (peg-in) flow explained</summary>

* **Create Deposit (Bitcoin) Transaction:**
  * Structure a Bitcoin transaction to send funds to the group of signers.
  * Use a specialized format that includes:
    * Deposit Script: Lets the signers spend the deposit. It commits to a hash of the _Stacks address_ the sBTC will be minted to and the _maximum fee_ (in satoshis) that can be deducted to pay Bitcoin miners when the deposit is swept.
    * Reclaim Script: Allows the sender to reclaim their funds if the transaction is not processed by the signers.
* **Sign the Transaction:**
  * Sign the transaction with the sender's private key, without broadcasting it yet.
* **Notify the sBTC API (Emily):**
  * Inform the API about the transaction by submitting its details. This step ensures that the signers are aware of the deposit and can track it.
* **Broadcast the Transaction:**
  * As soon as the API accepts the deposit, broadcast the transaction to the Bitcoin network (Bitcoin Regtest for Stacks Testnet).
* **Processing by Signers:** (_no action required_)
  * The signers retrieve and verify the deposit transaction from the Bitcoin blockchain.
  * Once verified, the signers mint the equivalent amount of sBTC on the Stacks network.
* **Receive sBTC (Stacks):** (_no action required_)
  * The minted sBTC is sent to the depositor's designated Stacks address, completing the deposit process.
  * sBTC is SIP-010 compatible and will show up in Stacks wallets and explorers.

</details>

### tl;dr

* We'll be implementing the deposit (peg-in) flow of bridging BTC into sBTC on a front-end app using the `sbtc` js library.
* The flow consists of building a P2TR deposit address, signing a transaction that sends BTC to that address, notifying the sBTC Signers of this deposit transaction, and then broadcasting it.
* Implementing this flow within your app is great for UX/UI control and supporting programmable Bitcoin.

### Steps

In this guide you'll touch on some of the steps above but its much simpler than you'd expect. Using the `sbtc` and `@stacks/connect` libraries, putting together the peg-in process from BTC into sBTC will simply involve the following steps:

1. Building the sBTC deposit address
2. Invoking the user's wallet to sign the bitcoin transaction
3. Notifying the sBTC signers
4. Broadcasting the bitcoin transaction
5. Confirm user's sBTC balance

### Key Tools To Use

* **sbtc**: A Javascript/Typescript package for integrating your own peg-in/out sbtc bridging flow.
* **Stacks Connect**: A front-end library for authenticating and interacting with Stacks-supported wallets.
* **@scure/btc-signer**: Parses the wallet's Bitcoin transaction. Use the same 2.4.x version as `sbtc`, because TypeScript rejects a `Transaction` from another version.

```bash
npm install sbtc@^0.4.0 @stacks/connect @stacks/common @scure/base @scure/btc-signer@~2.4.1
```

***

## Complete Code

If you’d like to skip the step-by-step walkthrough, here’s the complete code used in this guide.

{% code expandable="true" %}
```typescript
import { Transaction } from '@scure/btc-signer';
import { equalBytes } from '@scure/btc-signer/utils.js';
import { hexToBytes } from '@stacks/common';
import { request } from '@stacks/connect';
import { buildSbtcDepositAddressV2, MAINNET, SbtcApiClientMainnet } from 'sbtc';

const client = new SbtcApiClientMainnet();

// 1. Build the sBTC deposit address
const signerSet = await client.fetchSignerKeySet(); // the signers' public keys and signature threshold
const deposit = buildSbtcDepositAddressV2({
  ...signerSet,
  network: MAINNET,
  stacksAddress: 'SP14ZYP25NW67XZQWMCDQCGH9S178JT78QJYE6K37', // the address to send/mint the sBTC to
  reclaimPublicKey, // the depositor's 32-byte x-only public key, for reclaiming failed deposits
  reclaimLockTime: 950, // blocks to wait before the deposit can be reclaimed
  maxSignerFee: 20_000, // max bitcoin miner fee (in sats) to deduct for the sweep transaction
});

// Save these before the user sends any BTC. They're needed to notify the signers and to reclaim.
const { depositScript, reclaimScript, stacksAddress, maxSignerFee } = deposit;

// 2. Sign the transaction to the deposit address, without broadcasting it
const transfer = {
  recipients: [{ address: deposit.address, amount: 100_000 }],
  broadcast: false, // return the signed transaction instead of broadcasting it
};
// The @stacks/connect types don't include `broadcast` and `transaction` yet
const result = (await request('sendTransfer', transfer)) as { transaction?: string; txid?: string };

// Without `transaction`, the wallet has already broadcast it, so fetch it from the mempool.
// It can take a few seconds to show up there. Until then `fetchTxHex` returns an error message,
// so your app should retry until it gets the hex.
const transactionHex = result.transaction ?? (await client.fetchTxHex(result.txid!));
const transaction = Transaction.fromRaw(hexToBytes(transactionHex), {
  allowUnknownOutputs: true, // wallets may add data outputs
});

// 3. Notify the sBTC signers. This throws if Emily doesn't accept the deposit.
const vout = findDepositOutput(transaction, deposit.trOut.script);
const response = await client.notifySbtc({
  depositScript,
  reclaimScript,
  stacksAddress,
  maxSignerFee,
  transaction,
  vout,
});
console.log('Notify response:', response);

// 4. Broadcast the transaction as soon as Emily has accepted the deposit
const txid = (await client.broadcastTx(transaction)).trim();
if (txid !== transaction.id) throw new Error(`Broadcast failed: ${txid}`);

function findDepositOutput(tx: Transaction, depositOutputScript: Uint8Array) {
  for (let i = 0; i < tx.outputsLength; i++) {
    const { script } = tx.getOutput(i);
    if (script && equalBytes(script, depositOutputScript)) return i;
  }
  throw new Error('Deposit output not found in transaction');
}
```
{% endcode %}

***

## Walkthrough

{% hint style="info" %}
This guide assumes you have a front-end bootstrapped with the Stacks Connect library for wallet interactions. Head to the Stacks Connect guides before continuing with this guide.
{% endhint %}

{% stepper %}
{% step %}
#### Building the sBTC deposit address

You're not directly sending bitcoin to the public sBTC Signers' [bitcoin address](https://mempool.space/address/bc1prteug0t2rlvm8ynl8gdrtzp6gz2wc5ptw6h4fgc55rczg7e9fp3qjxy0sm), but rather sending to a custom P2TR address that both the user and sBTC Signers have control over. This custom P2TR address is special because it contains tapscripts that specify which parties are able to unlock the UTXOs via a script path spend.

The construction of these tapscripts is what ultimately generates the custom P2TR address that the user will be sending their UTXOs to. Constructing tapscripts, or bitcoin scripts in general, are complex and tricky. The `sbtc` library provides useful methods for abstracting away the complexities of working with taproot related functions.

```typescript
import { buildSbtcDepositAddressV2, MAINNET, SbtcApiClientMainnet } from 'sbtc';

// Initialize the sBTC API client based on network
const client = new SbtcApiClientMainnet();

// Read the signers' public keys and signature threshold from the sBTC registry
const signerSet = await client.fetchSignerKeySet();

// Build the deposit address with metadata
const deposit = buildSbtcDepositAddressV2({
  ...signerSet, // signerIdentityKeys and signaturesRequired
  network: MAINNET,
  stacksAddress: 'SP14ZYP25NW67XZQWMCDQCGH9S178JT78QJYE6K37', // the address to send/mint the sBTC to
  reclaimPublicKey, // the depositor's 32-byte x-only public key, for reclaiming failed deposits
  reclaimLockTime: 950, // optional, default value is 950 blocks
  maxSignerFee: 20_000, // optional, max bitcoin miner fee for the sweep, default value is 80,000 sats
});

// `deposit.address` is the deposit address (send funds here, aka the deposit address as an output)
```

Fetch the signer set each time you build an address. It changes when the signers rotate their keys. Pass it as it is: `buildSbtcDepositAddressV2` derives the signers' Bitcoin keys from it.

`reclaimPublicKey` must belong to a key that the depositor can sign with later, such as the `publicKey` of their Bitcoin address from [`getAddresses`](https://app.gitbook.com/s/GVj1Z9vMuEOMe7oH7Wnq/stacks.js/stacks-connect/methods/getaddresses). It is 64 hex characters. If the wallet gives you a 33-byte compressed public key, drop its first byte (`02` or `03`).

{% hint style="info" %}
Despite its name, `maxSignerFee` isn't paid to the signers. It caps the bitcoin miner fee for sweeping the deposit into the signers' UTXO. The signers don't take a cut. The deposit's share of the actual miner fee is deducted from the amount of sBTC that will be minted. If `maxSignerFee` is too low for the current fee rate, the signers leave the deposit pending. See [How are fees dealt with?](btc-to-sbtc.md#how-are-fees-dealt-with) for how to size it.
{% endhint %}

The `buildSbtcDepositAddressV2` will return with a schema of:

```
deposit {
    stacksAddress: string;
    maxSignerFee: number;
    depositScript: string;
    reclaimScript: string;
    trOut: P2TROut;
    address: string; // the custom P2TR address to deposit bitcoin to
}
```

{% hint style="warning" %}
Save `depositScript`, `reclaimScript`, `stacksAddress` and `maxSignerFee` before the user sends any BTC. You need all four values to notify the signers, and both scripts to reclaim the deposit.
{% endhint %}
{% endstep %}

{% step %}
#### Sign the bitcoin transaction

Invoke the user's Stacks wallet to sign the deposit bitcoin transaction. Don't broadcast it yet, because the signers should know about the deposit first.

The string literal `sendTransfer` method will invoke the user's wallet to construct a bitcoin transaction. Be certain that the user's Stacks-supported wallet also supports `sendTransfer` as it is part of [WBIP005](https://wbips.netlify.app/wbips/WBIP005) for default Bitcoin methods. With `broadcast: false`, the result contains the signed `transaction` as hex.

```typescript
import { request } from '@stacks/connect';

const transfer = {
  recipients: [{ address: deposit.address, amount: 100_000 }],
  broadcast: false, // return the signed transaction instead of broadcasting it
};
// The @stacks/connect types don't include `broadcast` and `transaction` yet
const result = (await request('sendTransfer', transfer)) as { transaction?: string; txid?: string };
```

Each deposit must be at least 10,000 sats. The current limits are at [`https://sbtc-emily.com/limits`](https://sbtc-emily.com/limits).
{% endstep %}

{% step %}
#### Notify the sBTC Signers

Notify the sBTC Signers via the Emily API before you broadcast the transaction. If the transaction hasn't been broadcast and Emily rejects the deposit or can't be reached, no BTC has moved and the user can try again.

```typescript
import { Transaction } from '@scure/btc-signer';
import { equalBytes } from '@scure/btc-signer/utils.js';
import { hexToBytes } from '@stacks/common';

// Without `transaction`, the wallet has already broadcast it, so fetch it from the mempool.
// It can take a few seconds to show up there. Until then `fetchTxHex` returns an error message,
// so your app should retry until it gets the hex.
const transactionHex = result.transaction ?? (await client.fetchTxHex(result.txid!));
const transaction = Transaction.fromRaw(hexToBytes(transactionHex), {
  allowUnknownOutputs: true, // wallets may add data outputs
});

// The wallet chooses the output order, so look the deposit output up
const vout = findDepositOutput(transaction, deposit.trOut.script);

// NOTIFY THE SIGNERS
const response = await client.notifySbtc({
  depositScript: deposit.depositScript,
  reclaimScript: deposit.reclaimScript,
  stacksAddress: deposit.stacksAddress,
  maxSignerFee: deposit.maxSignerFee,
  transaction,
  vout,
});
console.log('Notify response:', response);

function findDepositOutput(tx: Transaction, depositOutputScript: Uint8Array) {
  for (let i = 0; i < tx.outputsLength; i++) {
    const { script } = tx.getOutput(i);
    if (script && equalBytes(script, depositOutputScript)) return i;
  }
  throw new Error('Deposit output not found in transaction');
}
```

Note that `notifySbtc` throws if `stacksAddress` or `maxSignerFee` is missing or doesn't match the deposit script, and if Emily rejects the request.

{% hint style="warning" %}
If `notifySbtc` throws, don't broadcast the transaction. If the wallet didn't return a `transaction`, the BTC has likely already been sent, so keep retrying, both to fetch the transaction and to notify Emily, until `notifySbtc` succeeds. The signers can't process a deposit that Emily doesn't know about, and notifying Emily twice about the same deposit is safe.
{% endhint %}

The `notifySbtc` method will return with a schema of:

{% code expandable="true" %}
```
export type SbtcApiNotifyResponse = {
    version?: 'v1' | 'v2';
    bitcoinTxid: string;
    bitcoinTxOutputIndex: number;
    recipient: string;
    amount: number;
    lastUpdateHeight: number;
    lastUpdateBlockHash: string;
    status: string;
    statusMessage: string;
    parameters: {
        maxFee: number;
        lockTime: number;
    };
    reclaimScript: string;
    depositScript: string;
};
```
{% endcode %}
{% endstep %}

{% step %}
#### Broadcast the bitcoin transaction

Broadcast the transaction immediately after `notifySbtc` returns successfully. If the wallet has already broadcast it, broadcasting it again while it is in the mempool is harmless.

```typescript
const txid = (await client.broadcastTx(transaction)).trim();
if (txid !== transaction.id) throw new Error(`Broadcast failed: ${txid}`);
```

If the broadcast fails, try again soon. You don't need to notify Emily a second time, but note that she gives up on deposits that don't reach the Bitcoin network within about a day. The signers don't act on the deposit until the transaction confirms.
{% endstep %}

{% step %}
#### Confirm user's sBTC balance

The user should expect to receive their newly minted sBTC in about 20 minutes, or within 1 to 2 confirmations on the Bitcoin chain. Poll the user's specified `stacksAddress` to check if they've received sBTC and display that to the user on the front-end.

The API client comes with a `fetchSbtcBalance` method that can help with this:

```typescript
const balance = await client.fetchSbtcBalance('SP3FGQ8Z7JY9BWYZ5WM53E0M9NK7WHJF0691NZ159');
// 1000000n (in sats)
```

You could also fetch the deposit data from the API client. This will return data pertaining to the 3 total transactions that make up the entire deposit (peg-in) flow:

1. \[Bitcoin] Initial bitcoin deposit by the user ([example](https://mempool.space/tx/7226e5d6fc6da907146262bf1250d481f73f817ba7ec5a5a6e868e37d177054b))
2. \[Bitcoin] Sweep bitcoin transaction by the Signers ([example](https://mempool.space/tx/065abc9195e901501c608bd4a03756e331b6f79e18e96ad96f282f61d9f8141b))
3. \[Stacks] Mint sBTC by the Signers ([example](https://explorer.hiro.so/txid/0xdd0d4e7685177ca4ef75ec5e8cfa1e32915fea75783e68f90da4ca9c13114394?chain=mainnet))

{% code expandable="true" %}
```typescript
// https://sbtc-emily.com/deposit/<initial-deposit-txid>/<output-index>
const depositInfo = await client.fetchDeposit({ txid, vout }); // txid and output index of the initial bitcoin deposit

// example depositInfo result below
{
  "version": "v2",
  "bitcoinTxid": "7226e5d6fc6da907146262bf1250d481f73f817ba7ec5a5a6e868e37d177054b",
  "bitcoinTxOutputIndex": 0,
  "recipient": "0516bd1ddda40adcae687eaa20d0e41fbb61307c9c85",
  "amount": 25696334,
  "lastUpdateHeight": 9796965,
  "lastUpdateBlockHash": "65940c1cd5e779b28d59dea1c0a7eb7d9e3dba736111505cb6645ded6e0a72a9",
  "status": "confirmed",
  "statusMessage": "Included in block 65940c1cd5e779b28d59dea1c0a7eb7d9e3dba736111505cb6645ded6e0a72a9",
  "parameters": {
    "maxFee": 80000,
    "lockTime": 950
  },
  "reclaimScript": "02b603b2752059e7c11f12bd584ed22408431557e853e4f5bb8a06712cc95d59796eaa1e33e6ac",
  "depositScript": "82012088a8203b8718ec2bc02c9a947ebe5a838b7071c92a866b93befba6c931a67253b27ec588...",
  "fulfillment": {
    "BitcoinTxid": "065abc9195e901501c608bd4a03756e331b6f79e18e96ad96f282f61d9f8141b",
    "BitcoinTxIndex": 0,
    "StacksTxid": "dd0d4e7685177ca4ef75ec5e8cfa1e32915fea75783e68f90da4ca9c13114394",
    "BitcoinBlockHash": "0000000000000000000026c6f6f3b5b19d86512b4ed6de73a410077bb3a77e0b",
    "BitcoinBlockHeight": 981303,
    "BtcFee": 401
  }
}
```
{% endcode %}
{% endstep %}
{% endstepper %}

And that's all to it. You've successfully allowed your app to handle incoming BTC to be pegged into sBTC onto the Stacks network.

***

## Reclaiming a deposit

If the signers don't sweep a deposit, the depositor can take the BTC back once `reclaimLockTime` blocks have passed since the deposit confirmed. Build the reclaim transaction from the scripts you saved. Don't rebuild them from the current signer set, which may have changed since the deposit. Then ask the depositor's wallet to sign it as a PSBT.

```typescript
import { base64 } from '@scure/base';
import { Transaction } from '@scure/btc-signer';
import { request } from '@stacks/connect';
import { buildSbtcReclaimTxV2, MAINNET } from 'sbtc';

const reclaim = buildSbtcReclaimTxV2({
  network: MAINNET,
  depositScript, // the original deposit script
  reclaimScript, // the original reclaim script
  txid, // the deposit transaction
  vout, // the deposit output index
  amountSats: 100_000, // the exact amount of the deposit output
  bitcoinAddress, // where to send the reclaimed BTC
  feeRate: await client.fetchFeeRate('medium'),
});

const signed = await request('signPsbt', {
  psbt: base64.encode(reclaim.toPSBT()),
  signInputs: [{ index: 0, address: reclaimAddress }], // the wallet address that `reclaimPublicKey` came from
  broadcast: false,
});

const reclaimTx = Transaction.fromPSBT(base64.decode(signed.psbt), {
  allowUnknownInputs: true, // needed to finalize the reclaim script
});
reclaimTx.finalize();

const reclaimTxid = (await client.broadcastTx(reclaimTx)).trim();
if (reclaimTxid !== reclaimTx.id) throw new Error(`Broadcast failed: ${reclaimTxid}`);
```

***

## Migrating from V1

V2 deposits replace the signers' single aggregate key with a k-of-n multisig of their individual keys.

| V1 | V2 |
| --- | --- |
| `buildSbtcDepositAddress`, `buildSbtcDepositTx`, `buildSbtcDepositTr`, `buildSbtcDepositScript` | The same name with a `V2` suffix |
| `fetchSignersPublicKey()` returns the aggregate key | `fetchSignerKeySet()` returns `signerIdentityKeys` and `signaturesRequired` |
| `sbtcDepositHelper` selects UTXOs and adds change | Let the wallet fund the deposit, as in this guide. To select UTXOs yourself, use `buildSbtcDepositTxV2` with [`paymentInfo`](https://app.gitbook.com/s/GVj1Z9vMuEOMe7oH7Wnq/stacks.js/sbtc#paymentinfo) |
| The deposit script contains the Stacks address and maximum fee | The deposit script contains their hash. Pass `stacksAddress` and `maxSignerFee` to `notifySbtc` |
| The reclaim script uses `OP_DROP` | The reclaim script uses `OP_VERIFY` |
| `buildSbtcReclaimTx` rebuilds the scripts from the deposit parameters | `buildSbtcReclaimTxV2` takes the original `depositScript` and `reclaimScript` |

On mainnet, the first key rotation after the signers dropped V1 replaced the registry's `current-aggregate-pubkey` with a marker: `0xff` followed by a Bitcoin block hash. The marker isn't a public key. `sbtc` 0.4.0 throws when `fetchSignersPublicKey()` reads it, while 0.3.2 returns the block hash as if it were a key.

To reclaim an existing V1 deposit, keep using `buildSbtcReclaimTx` with the parameters the deposit was made with, including the original `signersPublicKey`.

***

## Additional Insights

### What scripts make up the custom P2TR bitcoin address?

As mentioned above, you're not directly sending bitcoin to the public sBTC Signers' [bitcoin address](https://mempool.space/address/bc1prteug0t2rlvm8ynl8gdrtzp6gz2wc5ptw6h4fgc55rczg7e9fp3qjxy0sm), but rather sending to a custom P2TR address that both the user and sBTC Signers have control over. This custom P2TR address contains 2 scripts. The internal key is a public key that nobody has the private key for, so there is no key path spend and one of the scripts must be used:

<div data-with-frame="true"><figure><img src="../../../.gitbook/assets/custom-taproot-deposit-address.jpeg" alt=""><figcaption></figcaption></figure></div>

#### Deposit script

{% hint style="info" %}
`sbtc` does everything in this section for you, including deriving the signers' keys. You only need these details to build deposits without the library, or to check its output.
{% endhint %}

The deposit script is used by the sBTC Signers to "sweep" the deposited UTXO into the UTXO that holds the entire balance of deposited bitcoin. So in a way they are consolidating all UTXOs into one single UTXO.

It has two parts. The first is a hash lock that commits to the Stacks address and the maximum fee. The second is a k-of-n multisig of the signers' keys:

```
OP_SIZE 32 OP_EQUALVERIFY
OP_SHA256 <commitment> OP_EQUALVERIFY
<key 1> OP_CHECKSIG
<key 2> OP_CHECKSIGADD
...
<key n> OP_CHECKSIGADD
<signatures required> OP_NUMEQUAL
```

**Commitment.** `recipient` is the [SIP-005](https://github.com/stacksgov/sips/blob/main/sips/sip-005/sip-005-blocks-and-transactions.md) serialization of the Stacks principal, and `||` is concatenation. The signers reveal the preimage when they sweep the deposit.

```
preimage   = SHA256(max fee as 8 big-endian bytes || recipient)
commitment = SHA256(preimage)
```

**Signer keys.** The registry's `get-current-signer-data` function returns each signer's compressed identity key and the signature threshold. The keys in the script are [BIP-32](https://github.com/bitcoin/bips/blob/master/bip-0032.mediawiki) children of the identity keys:

* The parent is an extended public key made of the identity key and the chain code `SHA256("sbtc/signer/chain-code/v1" || identity key)`.
* The child is at the unhardened path `/0/0`.
* The script uses the 32-byte x-only form of each child key, with duplicates removed and the keys sorted in ascending byte order.

**Internal key.** V2 deposits use `4a30b2e461b280c0b13a03799096ab1256589153fc4b9c8cead16dc0b6420697`. The deposit and reclaim scripts are the only two leaves of the Taproot tree, both at depth 1.

For reference, this is how the deposit script is constructed:

{% code expandable="true" %}
```typescript
import { HDKey } from '@scure/bip32';
import * as btc from '@scure/btc-signer';
import { concatBytes, sha256 } from '@scure/btc-signer/utils.js';
import { bytesToHex, hexToBytes } from '@stacks/common';
import { Cl } from '@stacks/transactions';
import * as P from 'micro-packed';

const CHAIN_CODE_DOMAIN = new TextEncoder().encode('sbtc/signer/chain-code/v1');

function deriveSigningKey(identityKey: string): string {
  const publicKey = hexToBytes(identityKey);
  const chainCode = sha256(concatBytes(CHAIN_CODE_DOMAIN, publicKey));
  const child = new HDKey({ publicKey, chainCode }).deriveChild(0).deriveChild(0);
  return bytesToHex(child.publicKey!.slice(1)); // x-only
}

export function buildDepositScriptV2(opts: {
  stacksAddress: string;
  maxSignerFee: number;
  signerIdentityKeys: string[];
  signaturesRequired: number;
}) {
  const maxFeeBytes = P.U64BE.encode(BigInt(opts.maxSignerFee));
  const recipientBytes = hexToBytes(Cl.serialize(Cl.address(opts.stacksAddress)));
  const commitment = sha256(sha256(concatBytes(maxFeeBytes, recipientBytes)));

  const script: btc.ScriptType = [
    'SIZE',
    btc.ScriptNum().encode(32n),
    'EQUALVERIFY',
    'SHA256',
    commitment,
    'EQUALVERIFY',
  ];

  const signingKeys = [...new Set(opts.signerIdentityKeys.map(deriveSigningKey))].sort();
  signingKeys.forEach((key, index) => {
    script.push(hexToBytes(key), index === 0 ? 'CHECKSIG' : 'CHECKSIGADD');
  });
  script.push(opts.signaturesRequired, 'NUMEQUAL');

  return btc.Script.encode(script);
}
```
{% endcode %}

This version leaves out the input checks that the library's `buildSbtcDepositScriptV2` makes.

#### Reclaim script

The reclaim script allows the initial depositor to reclaim their UTXOs. This is the form that `sbtc.js` builds:

```
<lock time> OP_CHECKSEQUENCEVERIFY OP_VERIFY
<reclaim public key> OP_CHECKSIG
```

The signers require the script to start with `<lock time> OP_CHECKSEQUENCEVERIFY`. What comes after that is up to the depositor, so it could be a multisig instead of a single key. Some V2 deposits have `OP_DROP` in place of `OP_VERIFY`, like V1 deposits do. The signers accept both, and `buildSbtcReclaimTxV2` can reclaim both.

The lock time is a number of Bitcoin blocks, from 1 to 65,535, counted from the block that confirmed the deposit. Never use 0, because `OP_VERIFY` would always fail and the deposit could not be reclaimed.

We recommend a lock time of at most 1,000 blocks. If the sBTC signers are using default settings, they only look for deposits confirmed in the last 1,000 Bitcoin blocks, so they're unlikely to sweep an older one. Avoid very short lock times too, because the signers won't sweep a deposit that is about to become reclaimable. The default of 950 blocks is a good choice.

The construction of the reclaim script:

{% code expandable="true" %}
```typescript
export function buildReclaimScriptV2(opts: {
  reclaimLockTime: number;
  reclaimPublicKey: string;
}) {
  if (opts.reclaimLockTime < 1) throw new Error('Lock time must be at least 1 block');

  const reclaimLockTime =
    opts.reclaimLockTime <= 16
      ? opts.reclaimLockTime // number if can be encoded as a OP_<n>
      : btc.ScriptNum().encode(BigInt(opts.reclaimLockTime));
  const publicKeyBytes = hexToBytes(opts.reclaimPublicKey);

  if (publicKeyBytes.length !== 32) throw new Error('Public key must be 32 bytes (schnorr)');

  return btc.Script.encode([
    reclaimLockTime,
    'CHECKSEQUENCEVERIFY',
    'VERIFY',
    publicKeyBytes,
    'CHECKSIG',
  ]);
}
```
{% endcode %}

Behind the scenes, these two script construction methods are being abstracted away by `buildSbtcDepositAddressV2` which you've implemented on the front-end.

#### Output descriptor

A V2 deposit address can also be written as an output descriptor, for tools that support [miniscript](https://bitcoin.sipa.be/miniscript/):

```
tr(
  4a30b2e461b280c0b13a03799096ab1256589153fc4b9c8cead16dc0b6420697,
  {
    and_v(v:sha256(<commitment>),multi_a(<signatures required>,<key 1>,<key 2>,...,<key n>)),
    and_v(v:older(<lock time>),pk(<reclaim public key>))
  }
)
```

The descriptor covers both scripts. The first `and_v` is the deposit script, and its placeholders have the same values as in the deposit script above, with the keys in the same order. The second `and_v` is the reclaim script. They compile to exactly the scripts above, so the descriptor gives the same address as `buildSbtcDepositAddressV2`.

### How are fees dealt with?

**During deposits**

The signers don't charge a fee. The only deduction is the bitcoin miner fee for the transaction that sweeps the deposit into the signers' UTXO, and `maxSignerFee` is the most that can be deducted for it. Depending on network congestion, specify a maximum your users would be willing to spend. The default value will be 80,000 sats. The deposit's share of the actual miner fee is deducted from the amount of sBTC that will be minted.

**During withdrawals**

The fees specified in `max-fee` of the function `initiate-withdrawal-request` of the [`.sbtc-withdrawal`](https://explorer.hiro.so/txid/SM3VDXK3WZZSA84XXFKAFAF15NNZX32CTSG82JFQ4.sbtc-withdrawal?chain=mainnet) contract are referring to the fees paid for the Bitcoin withdrawal transaction.

#### How to estimate how much in fees one should spend?

The signers only sweep a request whose maximum fee covers a sweep transaction containing just that request. For both deposits and withdrawals, that is \~825 vbytes with the current 11-of-15 signer set. Multiply it by the prevailing sats per vbyte fee rate to get the minimum.

For example, at 5 sats per vbyte, a deposit needs a `maxSignerFee` of at least 4,125 sats, and a withdrawal needs the same `max-fee`. Leave room for the fee rate to rise before the sweep.

The amount actually deducted is usually lower, because one sweep transaction can service many deposits and withdrawals. Its miner fee is split evenly between the requests it services.
