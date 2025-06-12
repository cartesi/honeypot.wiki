The Honeypot application supports two actions: deposits and withdrawals.
While anyone can deposit tokens, only a trusted party can withdraw them.
We call this trusted party the _ERC-20 Wallet_ of the application.

To submit a withdrawal request, the ERC-20 Wallet must send an input with an empty payload
(represented as the hexstring `0x`) to the Honeypot application.
This is possible by sending the following transaction:

- From: **ERC-20 Wallet** ⚠️
- To: **Input Box Contract** ⚠️
- Function: `addInput(address,bytes)`
- Arguments:
  1. **Application Contract Address** ⚠️
  2. Empty byte array (`0x`)

For the fields with the ⚠️ sign, you can find the appropriate addresses in the [[Deployments]] page.
These addresses may change depending on the Cartesi Rollups SDK version, Honeypot version, and network.