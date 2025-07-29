# The Wallet
<img height="800" alt="image" src="https://github.com/user-attachments/assets/349c8eb5-9486-438f-a7f4-6ae5368b1f18" />

When you first open the wallet menu, you will be presented with a Wallet Setup screen. Here, you'll want to click "Set up wallet".

## Wallet Setup
<img height="800" alt="image" src="https://github.com/user-attachments/assets/731c5ad8-f3d2-4758-a1d0-cda191925b3f" />

You can either create a new wallet or import an existing wallet here.
- If you create a new wallet, a new mnemonic will be securely generated and stored on your device. Be sure to save this mnemonic
- You can also import an existing wallet. You can import any valid Ethereum mnemonic (even if it's longer than 12 words)

When getting started, let's just assume you want to generate a new wallet

<img height="800" alt="image" src="https://github.com/user-attachments/assets/e264bca9-e99e-431d-955d-f75755d11b1e" />

Here, just click "Generate Wallet". This operation will take a few seconds to complete as the device generates a secure random wallet.

<img height="800" alt="image" src="https://github.com/user-attachments/assets/55457c0c-6475-44b9-bb93-086925ff97b9" />

When the operation completes, you will see a recovery phrase and be given the option to copy it to the clipboard, or proceed by pressing "I've written it down". After saving your mnemonic, proceed to the next screen.

*note: the mnemonic shown above is an example*

<img height="800" alt="image" src="https://github.com/user-attachments/assets/3e4ffc12-6e55-4002-bb1b-d10f2c46b92f" />

After you have generated and saved the mnemonic, you will be presented with a challenge to solve. If you fail this challenge, go back and see the mnemonic again, then try again. Otherwise, after you complete it, the "Verify & Continue" button will light up and you will be able to continue to the next screen. This challenge is to ensure that you saved your mnemonic.

**Alternatively,if you want to import a wallet:**

<img height="800" alt="image" src="https://github.com/user-attachments/assets/f6d164cd-34b1-4802-8a37-e76e9d07b9bb" />

In here, you can import a wallet; you can use a 12 word recovery phrase, which is what this app generates, but technically pasting any valid mnemonic will work.

*Note:* you may have to wait a few seconds after pasting in a mnemonic for the app to validate it and for the "import wallet" button to light up

## Wallet Overview
<img height="800" alt="image" src="https://github.com/user-attachments/assets/31ae8b05-8f0e-43d8-bb22-82492d8e6f3c" />

Once you have set up your wallet, you will be able to view your balance, send/receive funds, open your account on the block explorer, or view your transactions if you have an Alchemy API key.

If you're just getting started, the next step is to configure an API key. Press "Configure API Key" in the transactions section to get started.

# Wallet Settings / Alchemy API Configuration
<img height="800" alt="image" src="https://github.com/user-attachments/assets/8166ffaa-290d-4e63-bc4e-7dd5f04d64cb" />

Upon clicking "Configure API key", you will be brought to the Wallet Settings. Here you can configure the API key or reveal your mnemonic again, which is encrypted and protected with biometrics
- Note: you can also access this any time from "Main Menu" > "TandaPay Settings" > "Wallet Settings"

Additionally, you can reveal your mnemonic again in here

## Getting an Alchemy API Key
Configuring an Alchemy API key is *optional but recommended*. Getting an alchemy api key is free, and it allows you to see your transaction history as well as get higher rate limits. If you don't configure one, the application will still work, but the feature set will be more limited and you may run into occasional issues with rate limits depending on your activities and what RPC url you're using.

To get an Alchemy API Key, visit: https://www.alchemy.com/

Here, you need to create a free account and sign in. After you have done that, go to: https://dashboard.alchemy.com/apps

**Step 1: click "Create New App"**

<img width="1282" height="677" alt="image" src="https://github.com/user-attachments/assets/35513c58-bb7d-4d4e-8de7-29bd20c1dde1" />

First, you'll want to just click "Create New App"

**Step 2: name/description**

<img width="1256" height="690" alt="image" src="https://github.com/user-attachments/assets/d56ec262-d5a2-46a5-b9f7-4a0f67ea7767" />

Next, you will want to enter a name and description for your app. This can be anything, but ideally you just name it something you can remember and add a description mentioning that you use it with Open Tribunals Mobile. Leaving the use case as "DeFI" should be fine.

**Step 3: Choose Chains**

<img width="1256" height="692" alt="image" src="https://github.com/user-attachments/assets/9d9fe8f2-1ac4-4c06-8745-208753f36f53" />

Next, you will have to enable chains. The recommendation is just to enable all EVM chains, that will work with pretty much any chain you might configure within the application. 

**Step 4: Activate Services**

<img width="1258" height="713" alt="image" src="https://github.com/user-attachments/assets/b2a3747d-d0b3-4fef-8e28-fb703855b6bc" />

Here, you will want to just select every service. That will ensure that the application works. At a minimum, the Transfers API definitely has to be selected as well as the primary four recommended services shown in the screenshot above, but activating them all will just ensure functionality.

**Step 5: Copy API Key**

<img width="1260" height="686" alt="image" src="https://github.com/user-attachments/assets/cb8890a1-9522-4469-b934-0ce9d3ef784d" />

Here, you will finally be on your new alchemy application you created, and you will be presented with an API key. Copy that API key and enter it into open tribunals mobile.

<img width="1261" height="581" alt="image" src="https://github.com/user-attachments/assets/f90a2b5d-f0eb-4f94-8007-95febc264260" />

If you need to access this API key again, you can always revisit: https://dashboard.alchemy.com/apps . On that screen, you will see that the app we just created is visible; by clicking on it, we can see the API key again, change settings with it, and copy it.

**Step 6: Enter API Key into Open Tribunals Mobile**

<img height="800" alt="image" src="https://github.com/user-attachments/assets/4dec1584-31e2-4e6a-8f23-f74f81e80a0a" />

At this point, just paste your API key into the Alchemy API Key field, and click "Save API Key"

**Step 7: Final Confirmation**

<img height="800" alt="image" src="https://github.com/user-attachments/assets/3686016a-3db5-452b-b329-bdf89ddeaa08" />

After you have successfully configured your API key, your wallet should now either say "No Transactions Found" (expected if it is a fresh wallet) or it should show your transaction history.

---

# Transactions
<img height="800" alt="image" src="https://github.com/user-attachments/assets/a51b8535-293e-4b25-9652-a76f01c1853e" />

Once you have configured an alchemy API key and you do have transactions, your recent transactions will show up in the transaction feed.

<img width="427" height="763" alt="image" src="https://github.com/user-attachments/assets/ca5a3e4f-3f3b-4451-9950-95de0898bbfd" />

Tapping on a transaction will also load more details about it. You can see the hash, block number, transaction type, net value changes, whether any contract function was invoked, and so on. You can scroll down on this screen to reveal more.

# Send/Receive

<img height="800" alt="image" src="https://github.com/user-attachments/assets/8fa2eeae-2eef-4249-b711-878eec8509c6" />
<img height="800" alt="image" src="https://github.com/user-attachments/assets/f1f9621a-7474-4f0a-be55-38abc46b5eda" />

The wallet send/receive screens are shown above. For the send screen, you may scan a QR code or enter an address, type the amount, estimate gas, and then you can send funds. For the receive screen, it reveals your address to you, as well as a QR code that others may scan. You can share your address as well.

# Balance, Token Picking, and Refresh Button
<img width="460" height="249" alt="image" src="https://github.com/user-attachments/assets/42b8ba9c-b054-4015-940a-02f30f05a5bc" />

At the top, in the wallet balance card, you can see your current balance, select a token (both the native token for the chain you have configured, or an ERC20 token) to see your balance in that token (send screen is also based on your selected token), and you can also refresh the page to reload the balance as well as the transaction history.

# Block Explorer

Finally, you can open the block explorer using the "Open Block Explorer" button, and also you can see a specific transaction on the explorer by pressing the "View in explorer" button on the transaction