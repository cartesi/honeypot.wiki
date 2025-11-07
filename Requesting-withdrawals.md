The Honeypot application supports two actions: deposits and withdrawals.
While anyone can deposit tokens, only a trusted party can withdraw them.
We call this trusted party the _ERC-20 Wallet_ of the application.

To submit a withdrawal request, the ERC-20 Wallet must send an input with an empty payload
(represented as the hexstring `0x`) to the Honeypot application.
This is possible by sending the following transaction:

```yaml
From: ERC-20 Wallet ⚠️
To: InputBox Contract ⚠️
Function: "addInput(address,bytes)"
Arguments:
- Application Contract Address ⚠️
- "0x"
```

For the fields with the ⚠️ sign, you can find the appropriate addresses in the [[Deployments]] page.
These addresses may change depending on the Cartesi Rollups SDK version, Honeypot version, and network.