# Wallet Settings

Wallet settings are located in [[The-Wallet]]

# Network Settings

## Network Selection
<img width="471" height="531" alt="image" src="https://github.com/user-attachments/assets/520a3b63-0561-4cc3-ab07-e12c7d6c0f29" />

The first option you have in network settings is the option to select a network. By default, the networks supported include Ethereum, Polygon, Arbitrum One, and Sepolia testnet. By default, these use public RPC endpoints, which are as follows:
- Mainnet: https://eth.merkle.io
- Arbitrum: https://arb1.arbitrum.io/rpc
- Polygon: https://polygon-rpc.com
- Sepolia: https://sepolia.drpc.org

These may have lower rate limits, so instead, if you configure an alchemy API key in [[The-Wallet]], then the alchemy endpoint will be used which has higher rate limits.

## Custom RPC configuration
<img width="463" height="733" alt="image" src="https://github.com/user-attachments/assets/2396811e-2116-4b86-8d54-4d59b8e3ac00" />

The next option you have is to create a custom RPC configuration. With this, you'll have to provide a name, RPC url endpoint, a chain ID, and a multicall contract address. The block explorer is technically optional but should be provided anyways if possible. The native token defaults to ETH which is fine for almost all circumstances, but can be changed.

## Contract Address Configuration
<img width="463" height="501" alt="image" src="https://github.com/user-attachments/assets/7b49da66-8393-4f81-a51c-1745824e2729" />

This is where you can either specify the address of your community's TandaPay protocol, or deploy a new instance of the contract. This is described in more detail in [[QuickStart]] but otherwise is pretty self explanatory. You enter an address if you're joining a new community. This is probably shared in the Zulip server that your community is using and is in a channel, so you can just copy it from there. If you're setting up a community and will be the secretary, you will use "Deploy Contract"

## Manual ERC20 Approval
<img width="466" height="658" alt="image" src="https://github.com/user-attachments/assets/a241ce63-7d19-4a26-9a80-a29b01aca86a" />

Here, you can send an ERC20 approve transaction. This is helpful if you're trying to execute a smart contract action and, for whatever reason, the ERC20 amount calculation doesn't work or you just want to bypass it and be able to send transactions faster instead of having to wait for the ERC20 amount calculation to complete.

For the spender, this will usually be populated with your contract address automatically if you enter Network Settings and already have one configured; otherwise, just paste it in here.

You'll have to select which ERC20 token you're approving spending for, and after that, it's the basic estimate gas -> send transaction workflow. For the amount, you can either specify an amount (in smallest units) or you can press "MAX" which is just the maximum value that can be entered. Generally, if you're using this feature, the **recommended** approach is just to use the MAX button; this was specifically designed for that, the amount field was an additional consideration for users who do want more control.

## Network Performance Settings
<img height="800" alt="image" src="https://github.com/user-attachments/assets/071456c9-fb85-4bdf-a1d0-e7ed1116f9d1" />

This setting should generally be left alone, it controls how the RPC requests work in some areas under the hood.

# Manage Tokens
<img height="800" alt="image" src="https://github.com/user-attachments/assets/7a9ce6ae-c589-4892-b112-6e23a82bb608" />

In the "Manage Tokens" settings screen, it's pretty much exactly how it sounds; you can configure custom ERC20 tokens in here. Once you have done so, it will show up in your wallet, and if it's the payment token for your TandaPay community, then some additional features will be enabled that display information a bit more nicely in some areas.

To configure a token, you'll need to add the token symbol, the contract address for the token on the network you have selected, and an identifying name for the token. You also need to specify how many decimals it has: be careful about this, most tokens use 18 but certain ones use a different amount (USDC, for instance, uses 6)

<img width="459" height="191" alt="image" src="https://github.com/user-attachments/assets/65d93eae-7f52-496e-9ea4-ee4eb7f0fe32" />

You can remove it by pressing the "Remove" button seen above on the token card. Once you have added a token, it will appear in the list. It will also appear in your wallet:

<img width="460" height="280" alt="image" src="https://github.com/user-attachments/assets/62571606-d419-42e3-95cf-fba85cb0f31c" />

