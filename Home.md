Welcome to the open tribunals mobile / tandapay mobile wiki!

# Overview of Open Tribunals Mobile
Open Tribunals mobile is a mobile application with a rich web3 integration for interacting with the TandaPay smart contract and organizing communities that use the TandaPay protocol.

Open Tribunal Mobile is built on top of Zulip Mobile, a free and open source chat application that uses a federated deployment approach and works similarly to slack. Zulip has excellent features for communication and community organization, and adding a TandaPay integration to it serves to be an ideal application and one-stop-shop for communication, community organization, and web3 interactions.

Features of Open Tribunals Mobile include:
- [x] A custom built-in ethereum wallet:
  - [x] can send/receive ethereum or any ERC-20 token, including a "MAX" button to transfer all funds that is gas-price aware
  - [x] can estimate gas prices and display the potential transaction fees to the user with EIP 1559
  - [x] supports QR code generation for receiving funds as well as QR code scanning for sending funds
  - [x] supports any ERC-20 token, with a few default options (USDC, USDT, DAI) + user-defined custom tokens
  - [x] supports any EVM compatible network, with a few defaults (mainnet, arbitrum, polygon) + user-defined custom rpc networks
  - [x] supports chronological transaction history including ERC20 token transfers
  - [x] supports securely generating new wallet mnemonic or importing existing ones
  - [x] supports detailed transaction information and block explorer integrations
  - [x] can be configured with an Alchemy API key (free to obtain) for enhanced transaction data and better performance 
  - [x] if an alchemy api key is provided, RPC urls will fall back to alchemy endpoints for better performance
  - [x] has a built-in integration with TandaPay so that TandaPay contract transactions show up in a user friendly manner
- [x] Configurable Network Settings:
  - [x] Can select which network you want to use among the defaults (ethereum, polygon, arbitrum), with sane default RPC providers that allow free use with no API key with rate limits that are generous enough for this use case.
  - [x] Can create a custom RPC configuration to connect to any provider or use a URL with an api-key for higher rate limits
  - [x] Can deploy the TandaPay contract or specify the address of it
  - [x] supports configuration of network performance settings
    - [x] can set a cache expiration time for cached data
    - [x] can configure delays to avoid exceeding rate limits
    - [x] can configure the number of retry attempts for graceful error handling if a network call fails
  - [x] displays information about the current network configuration
- [x] Configurable user-defined ERC-20 tokens:
  - [x] can specify custom token symbols, contract addresses, token names, and decimal counts
  - [x] shows what tokens are already configured and allows the user to copy their addresses
- [x] A rich TandaPay information display, with all of the information required to interact with the smart contract
- [x] A comprehensive dashboard for sending any transaction to the TandaPay smart contract
- [x] Heuristic guidance to suggest potentially relevant transactions to users and help them filter transactions for the ones that they are most likely to use to interact with the TandaPay smart contract, given it's current state
- [x] Macros to help users send sequences of transactions and reduce tedium when doing multi-step smart contract interactions
  - [x] Auto reorganize all members into valid subgroups workflow
  - [x] Adding required number of members to exit initialization state workflow
  - [x] Defining secretary successors workflow
  - [x] intelligent default state initialization macro
  - [x] exiting the initialization state workflow (chained macro)
- [x] a refined user onboarding experience using the existing server infrastructure, but with modifications to make sign-up go more smoothly within Open Tribunal Mobile's application