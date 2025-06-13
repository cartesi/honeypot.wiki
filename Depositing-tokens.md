The Honeypot application supports two actions: deposits and withdrawals.
Anyone can deposit tokens, but **only a trusted party can withdraw them**.
Users who wish to deposit tokens should first be made aware of the involved risks:

> [!WARNING]
> - For Authority-based deployments, deposited funds may be lost if the authority's private key is stolen or lost
> - For PRT-based deployments, deposited funds may be lost if...
>   - A resource-exhaustion attack is successful, allowing the settlement of the wrong commitment
>   - No commitment is submitted to the top tournament during the challenge period, which varies per network:
>     - Ethereum Mainnet: around 1 week and 1 hour
>     - Ethereum Sepolia: around 9 hours

Users who have accepted the risks above can deposit tokens through [CartesiScan](https://cartesiscan.io/).
Here is a step-by-step guide:

1. Go to the [[Deployments]] page.
2. Find the Honeypot deployment you want to interact with.
3. Click on the "CartesiScan" link next to the application contract address.
4. Connect your wallet.
5. Click on the "Send Transaction".
6. Choose "ERC-20 Deposit".
7. Enter the application contract address (found in the [[Deployments]] page).
8. Enter the ERC-20 token address (also found in the [[Deployments]] page).
9. Enter the amount of tokens you wish to deposit.
10. In case you haven't provided the ERC-20 portal enough allowance, click on "Approve" and sign the transaction.
11. Click on "Deposit" and sign the transaction.
12. Done! Your deposit should soon appear on CartesiScan.