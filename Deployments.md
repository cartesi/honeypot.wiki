The Honeypot application has been deployed several times already. The following table lists all deployments so far.

| Back-end | Node | Network | Application contract | ERC-20 portal | ERC-20 token | ERC-20 wallet |
| :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| [v1.0.0](https://github.com/cartesi/honeypot/releases/tag/v1.0.0) | Ref. Node [v1.0.0](https://github.com/cartesi/rollups-node/releases/tag/v1.0.0-node) | Ethereum Sepolia | [`0x4cA...09d8`](https://sepolia.etherscan.io/address/0x4cA2f6935200b9a782A78f408F640F17B29809d8) [:mag:](https://sepolia.cartesiscan.io/applications/0x4cA2f6935200b9a782A78f408F640F17B29809d8) | [`0x9C21...a1DB`](https://sepolia.etherscan.io/address/0x9C21AEb2093C32DDbC53eEF24B873BDCd1aDa1DB) | [`0xa46e...c9f2`](https://sepolia.etherscan.io/address/0xa46e0A31a1c248160aCBa9dD354c72E52C92c9f2) | [`0xcA31...0b6D`](https://sepolia.etherscan.io/address/0xcA312b0aA927E8177c19A81acE2E508193F90b6D) |
| [v1.0.0](https://github.com/cartesi/honeypot/releases/tag/v1.0.0) | Ref. Node [v1.0.0](https://github.com/cartesi/rollups-node/releases/tag/v1.0.0-node) | Ethereum Mainnet | [`0x0974...C366`](https://etherscan.io/address/0x0974CC873dF893B302f6be7ecf4F9D4b1A15C366) [:mag:](https://cartesiscan.io/applications/0x0974CC873dF893B302f6be7ecf4F9D4b1A15C366) | [`0x9C21...a1DB`](https://etherscan.io/address/0x9C21AEb2093C32DDbC53eEF24B873BDCd1aDa1DB) | [CTSI](https://etherscan.io/address/0x491604c0FDF08347Dd1fa4Ee062a822A5DD06B5D) | [`0x6024...2Ff5`](https://etherscan.io/address/0x60247492F1538Ed4520e61aE41ca2A8447592Ff5) |
| [v2.0.0](https://github.com/cartesi/honeypot/releases/tag/v2.0.0) | PRT Node _v1.0.0_ | Ethereum Sepolia | [`0xA1eB...9A7f`](https://sepolia.etherscan.io/address/0xA1eB675bCfd270FD4961D3cd6175699A8F3A9A7f) [:mag:](https://preview.cartesiscan.io/applications/0xA1eB675bCfd270FD4961D3cd6175699A8F3A9A7f/v2) | [`0xc700...0051`](https://sepolia.etherscan.io/address/0xc700D6aDd016eECd59d989C028214Eaa0fCC0051) | [`0xdfC2...AE5b`](https://sepolia.etherscan.io/address/0xdfC2e94264261a1F9d2a754Cf20055Bc6287AE5b) | [`0xcA31...0b6D`](https://sepolia.etherscan.io/address/0xcA312b0aA927E8177c19A81acE2E508193F90b6D) |

Each column is explained below:

- **Back-end:** The version of the Honeypot application back-end (as listed [here](https://github.com/cartesi/honeypot/tags))
- **Node:** The version of the node responsible for running the machine and interacting with the blockchain
- **Network**: The blockchain network used as the base layer for the Cartesi Rollups contracts
- **Application contract**: The contract responsible for holding the ERC-20 tokens and executing withdrawals
  - Observation: The :mag: icon links to the Cartesiscan page of the application
- **ERC-20 portal**: The contract responsible for locking the ERC-20 tokens in the application contract
- **ERC-20 token**: The ERC-20 token contract used by the application for deposits and withdrawals
- **ERC-20 wallet**: The Ethereum account authorized to request a withdrawal