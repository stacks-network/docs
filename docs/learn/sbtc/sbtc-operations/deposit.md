---
description: Converting BTC to sBTC.
---

# Deposit

The deposit operation enables users to mint sBTC, anchored to the BTC they have placed in the threshold wallet on the Bitcoin chain. This process can be completed within a single Bitcoin block, streamlining the user experience.

## Process Overview

<div data-with-frame="true"><img src="../../.gitbook/assets/Stacks_graphic - 64.png" alt="deposit diagram"></div>

The deposit process begins when a user signs a Bitcoin transaction that sends BTC to a Taproot address built for that deposit. The depositor (usually through the application they are using to deposit) then initiates an API call referencing that Bitcoin transaction, ideally before broadcasting it. This call triggers the Emily API, which relays deposit information to the sBTC Signers. These signers verify and process the deposit. Once verified, an equivalent amount of sBTC is minted on the Stacks blockchain.

The Taproot address can be spent in two ways:

{% stepper %}
{% step %}
**Deposit script**

A script that lets the signers spend the funds.
{% endstep %}

{% step %}
**Reclaim script**

A time lock that allows the depositor to reclaim the funds if the signers don't process the deposit.
{% endstep %}
{% endstepper %}

To build a deposit, see [Depositing: Pegging BTC into sBTC](https://app.gitbook.com/s/Zz9BLmTU9oydDpL3qiUh/more-guides/sbtc/bridging-bitcoin/btc-to-sbtc).

For more information on deposit and withdrawal confirmation times and why deposits can be so fast, check out the [Deposit and Withdrawal Times](deposit-vs-withdrawal-times.md) doc.

## Bitcoin Deposit Requirements

For a deposit to be considered valid, it must adhere to specific requirements:

* The deposit must be made to a taproot address.
* The output must be spendable by a consensus threshold of signers.
* The deposit must follow a format that prevents short-term clawbacks, ensuring the security and integrity of the system.

## User Experience

From a user's perspective, the deposit process is straightforward:

1. Initiate a BTC transaction to the specified address.
2. Wait for the transaction to be confirmed on the Bitcoin blockchain.
3. Receive the equivalent amount of sBTC in the Stacks wallet once the deposit is verified and processed.

To enhance the user experience, an sBTC bridge web application is currently in development which will provide an intuitive interface for users to track the status of their deposit operations, allowing users to stay informed throughout the process from initiation to completion.
