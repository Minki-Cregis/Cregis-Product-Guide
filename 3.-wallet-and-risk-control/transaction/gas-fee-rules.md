# Cregis On-Chain Transaction Gas Fee Deduction Rules Explanation

This document explains how on-chain transaction fees are covered, where fees are deducted from, and the related processing rules under different scenarios on the Cregis platform. It helps customers understand how transaction fees are calculated and deducted for different operations.

## **1. Basic Information About Gas Fees**

### **What Is a Gas Fee?**

A gas fee is a fee that users must pay to the blockchain network when initiating an on-chain transaction. It is used to incentivize network validators or nodes to process and confirm transactions.Different blockchain networks have different fee mechanisms. Gas fees may be paid using the network's native token or covered by consuming on-chain resources.

### **Main Methods of Covering Gas Fees**

The Cregis platform currently supports the following two methods:

**Method 1: Paid by the Sender Address**

The address initiating the transaction uses its own on-chain balance or resources to pay the transaction fee.Examples:

* Transactions on the Ethereum network are paid for with ETH from the sender address.
* Transactions on BNB Chain are paid for with BNB from the sender address.
* Transactions on the TRON network are paid for by consuming the sender address's resources or burning TRX.

**Method 2: Energy Sponsorship on the TRON Network**

For eligible transactions on the TRON network, Cregis can help cover the energy required for transactions by providing energy resources.The corresponding sponsorship fees are deducted from the Team Subscription Account according to Cregis's Energy Sponsorship fee rules.

## **2. Gas Fee Deduction Rules**

<table data-search="false"><thead><tr><th>Sender Address Type</th><th>Transaction Token Type</th><th>Business Scenarios</th><th width="463.76953125">Gas Fee Deduction Rules</th></tr></thead><tbody><tr><td>Wallet Address</td><td>Non-TRON Network</td><td>All</td><td>The gas fee is deducted from the sender address. If the address has insufficient balance, the transaction fails.</td></tr><tr><td>Wallet Address</td><td>TRC20 Tokens</td><td>All</td><td>The sender address's own resources are consumed first. If insufficient, Cregis energy sponsorship is used. If energy sponsorship is unavailable, TRX from the sender address is burned to cover the fee. If the available resources and TRX are still insufficient, the transaction fails.</td></tr><tr><td>Wallet Address</td><td>TRX</td><td>All</td><td>The sender address's bandwidth is consumed first. If insufficient, TRX from the sender address is burned to obtain Bandwidth. If neither method provides sufficient resources, the transaction fails.</td></tr><tr><td>Sub-Address</td><td>Non-TRON Network</td><td>Manual Transfer / API Payout</td><td>The gas fee is deducted from the Sub-Address. If the address has insufficient balance, the transaction fails.</td></tr><tr><td>Sub-Address</td><td>Non-TRON Network</td><td>Collections</td><td>The Sub-Address's own balance is used to pay the gas fees. If insufficient, the system automatically transfers gas fees from the collection receiving address to the Sub-Address's. If the available balance is still insufficient, the transaction fails.</td></tr><tr><td>Sub-Address</td><td>TRC20 Tokens</td><td>All</td><td>Cregis energy sponsorship is used to cover the gas fee, which is deducted from the Team Account. If the Team Account has insufficient balance or energy sponsorship is unavailable, the transaction fails.</td></tr><tr><td>Sub-Address</td><td>TRX</td><td>All</td><td>The Sub-Address's bandwidth is consumed first. If insufficient, TRX from the Sub-Address's is burned to obtain Bandwidth. If neither method provides sufficient resources, the transaction fails.</td></tr></tbody></table>

## **3. TRON Network Energy, Bandwidth, and Account Activation Fee Handling Rules**

When executing transactions on the TRON network, two types of on-chain resources may be consumed: energy and bandwidth. In addition, if the transaction sender's address has not yet been activated, an account activation fee may also be required.Cregis handles energy, bandwidth, and account activation fees required for transactions as follows:

* **Energy:** Cregis provides energy sponsorship to help the transaction sender obtain the energy resources required for transaction execution. The associated fees are deducted from the team account.
* **Bandwidth:** The transaction sender is responsible for covering bandwidth consumption. If the sender's address does not have sufficient bandwidth or TRX to burn for Bandwidth, Cregis will transfer TRX to the corresponding address, allowing the address to burn TRX to obtain the required Bandwidth resources. The associated fees are deducted from the Team Account.
* **Account Activation Fee:**&#x49;f the transaction sender's address has not yet been activated and requires Cregis energy sponsorship, Cregis will first transfer TRX to the sender's address to activate it, enabling the address to use the energy sponsorship service. The associated fees will be deducted from the team account.

## **4. Are Network Fees Refunded When a Transaction Fails?**

Whether network fees are refunded after a transaction fails mainly depends on whether the transaction has been successfully included on-chain and whether the blockchain network has executed the transaction and consumed any network fees or on-chain resources.

### **Transaction Fails Before Being Included On-Chain**

If a transaction fails validation during the submission or broadcast stage and is not included in a block, no on-chain network fees are generally incurred. Therefore, there are no fees to be refunded.

### **Transaction Is Included On-Chain but Execution Fails**

If a transaction has been included in a block but encounters an error during execution, resulting in a failed transaction, the blockchain network may still charge the network fees or on-chain resource costs already consumed. Such fees are generally non-refundable.

**Note:** A failed transaction does not necessarily mean that the network fees will be refunded. Please refer to the transaction status and actual network fee consumption displayed on the relevant blockchain explorer.

## **5. Network Fee Records and Billing**

Customers can view network fee information associated with their business operations through the transaction records and Team Account billing statements provided by the Cregis platform. The specific information available for inquiry is subject to the details displayed in the corresponding business modules.

## **6. Important Notes**

* Different blockchain networks adopt different network fee mechanisms. The specific fees and deduction units are subject to the rules of the respective blockchain networks.
* On-chain network fees may fluctuate depending on factors such as network congestion and transaction complexity. The network fees displayed before transaction submission are generally estimated, and actual consumption may vary.
* A failed transaction does not necessarily mean that no network fees will be incurred.
* TRON energy sponsorship is only available for transactions that meet the service requirements of the Cregis platform. Actual availability is subject to the applicable service conditions.
