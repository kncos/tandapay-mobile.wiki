# Joining a communication channel
## Welcome Page
<img height="800" alt="image" src="https://github.com/user-attachments/assets/203454de-4086-44a7-bd0c-592d0703715f" />

Upon first opening the app, you will be greeted with the above page. Here, you can enter a server URL which will be used for communication. Open Tribunals mobile is based on Zulip, so it uses Zulip server and is totally compatible.

A version of Zulip Server which is known to be compatible is at https://github.com/joshuad31/tandapay-server, but this application should work with any instance of Zulip server 8 or higher.

## Log In Page
<img height="800" alt="image" src="https://github.com/user-attachments/assets/b31be057-f584-4fdb-be04-d527cc605196" />

After entering a server URL on the welcome page, you will be on the Log In page. Here, you can either sign in with one of the available sign in options, or you can click the "sign up" button which will redirect you to the server's registration page in your browser

## Main Tabs
<img height="800" alt="image" src="https://github.com/user-attachments/assets/d380d618-c166-436a-9ba7-c4f131003bfa" />

Once you have successfully joined a server, from here, this application behaves exactly like Zulip Mobile.
- You can learn more about Zulip Mobile at: https://zulip.com/
- More technical documentation about Zulip and associated ecosystem is at: https://zulip.readthedocs.io/en/latest/

At the bottom of the screen, there are four tabs:
- inbox: shows your inbox with all of the activity you're subscribed to in the server
- channels: shows different communication channels within the server where discussions are happening
- direct messages: here you can view and send/receive direct messages
- profile: Here, you can set your status, configure some settings, or switch to a different account. But most importantly, this is where you will navigate to access the **Open Tribunals Menu**.

# Open Tribunals
<img height="800" alt="image" src="https://github.com/user-attachments/assets/96b63994-08df-47e1-b316-58696f28fe4a" />

All of the unique features to Open Tribunals Mobile are located within the Open Tribunals / TandaPay menu. It should be noted that this application was originally called TandaPay, and was rebranded to Open Tribunals.

## The Main Menu
<img width="527" height="410" alt="image" src="https://github.com/user-attachments/assets/0efe072e-117c-4069-9064-ca554e8ddee7" />

On the main menu, you have four distinct options:
- **Wallet**: This is where you can use your Ethereum wallet; you can send/receive funds, see your balance, and see your transaction history here
- **TandaPay Info**: Once you have configured an Open Tribunals / TandaPay protocol contract address, here you will be able to view information that is relevant to your community
- **TandaPay Actions**: Once you have configured an Open Tribunals / TandaPay protocol contract address, here you will be able to perform actions on the contract.
- **TandaPay Settings**: Here, you will configure numerous settings such as for your wallet, your network, your alchemy API key, custom ERC20 tokens, and more.

To get the application set up, the first place you want to go is to the Wallet

## The Wallet
<img height="800" alt="image" src="https://github.com/user-attachments/assets/349c8eb5-9486-438f-a7f4-6ae5368b1f18" />

When you first open the wallet menu, you will be presented with a Wallet Setup screen. Here, you'll want to click "Set up wallet".

### Wallet Setup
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

### Wallet Overview
<img height="800" alt="image" src="https://github.com/user-attachments/assets/31ae8b05-8f0e-43d8-bb22-82492d8e6f3c" />

Once you have set up your wallet, you will be able to view your balance, send/receive funds, open your account on the block explorer, or view your transactions if you have an Alchemy API key.

If you're just getting started, the next step is to configure an API key. Press "Configure API Key" in the transactions section to get started.

## Wallet Settings / Alchemy API Configuration
<img height="800" alt="image" src="https://github.com/user-attachments/assets/8166ffaa-290d-4e63-bc4e-7dd5f04d64cb" />

Upon clicking "Configure API key", you will be brought to the Wallet Settings. Here you can configure the API key or reveal your mnemonic again, which is encrypted and protected with biometrics
- Note: you can also access this any time from "Main Menu" > "TandaPay Settings" > "Wallet Settings"

### Getting an Alchemy API Key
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

# Testing on Sepolia TestNet
To actually test out the application without using real funds, you can use the Sepolia Test Network. This is a pre-configured network option within the Network Settings which you can select. It is recommended that you have an alchemy API key to use this.

## Configure Network
<img height="800" alt="image" src="https://github.com/user-attachments/assets/578da165-603a-4762-89be-f7cefed298e5" />

First, you'll want to go to "main menu" > "settings" > "network settings" and switch your network to "Sepolia". 

## Getting tokens
<img height="800" alt="image" src="https://github.com/user-attachments/assets/e1c2f422-abf2-4404-82ab-4e80819c4438" />

To get tokens, you'll need to get your wallet address to enter into the faucets first. Go to "wallet" > "receive" to reveal your address, and copy it to your clipboard.

To get Sepolia Ether, you will want to go to: https://cloud.google.com/application/web3/faucet/ethereum/sepolia
<img width="888" height="418" alt="image" src="https://github.com/user-attachments/assets/8d425d2a-b32c-4128-a80c-c1160ba8506b" />

To get an ERC20 token for testing purposes, you'll want to go to: https://faucet.circle.com/
<img width="703" height="526" alt="image" src="https://github.com/user-attachments/assets/40cebf13-1e4e-4b9d-ac56-4325bbcd1fb8" />

Once you have entered your address and received tokens, your wallet should look something like this:

<img height="800" alt="image" src="https://github.com/user-attachments/assets/a2e6a21d-c3fe-486d-96e4-68405ad7bba0" />

Once you have reached this point, you are ready to start sending transactions or deploy the smart contract.

## Deploy the TandaPay Contract
<img height="800" alt="image" src="https://github.com/user-attachments/assets/3d25bed3-282b-4986-ba1c-bc92c7ffcd77" />

The functionality for deploying a smart contract is in the "Network Settings" menu. In here, you will be able to either:
1. Enter an existing contract address if you're joining a new community
2. Deploy the contract if you're setting up a new community

For testing purposes, we'll assume you're setting up a new community. If you're just using this guide to get started with an existing community, instead you will want to just enter the contract address and press "Save"

<img width="434" height="810" alt="image" src="https://github.com/user-attachments/assets/6ed6db03-dcbb-4e19-a886-8a7899fd0516" />

Upon clicking "Deploy Contract", you will see the screen above. Here, you'll select an ERC20 token and enter your own address as the secretary address. The secretary is the Ethereum account that has permission to manage the protocol contract. Once you have filled out the form, press the "Estimate Cost" button to estimate the gas costs.

<img width="419" height="378" alt="image" src="https://github.com/user-attachments/assets/43ca73f8-52c3-481b-9b8c-16b4cd1e107c" />

After the gas estimation is done, it will give you an approximation for how much the gas will cost, and you can then press "Deploy Contract" to deploy the contract.
- *Note*: Deploying the contract can take some time, depending on your network connection and on-chain conditions.
- *Note*: If your balance is too low, deployment might fail even if your balance is above the estimated cost due to fluctuating gas prices. Try to have some margin of error where you have significantly more testnet ether than what it costs to deploy.

<img width="457" height="496" alt="image" src="https://github.com/user-attachments/assets/157a17d4-f148-4e96-a276-e973a0a8c806" />

After you have deployed the contract or entered an existing contract address, the contract address field will be populated with the new deployment. At this point, you have a community address configured, meaning that the info screen and the actions screen are now functional.

<img height="800" alt="image" src="https://github.com/user-attachments/assets/5f6d9786-c112-4edd-aba8-e68b08b4dc25" />

You'll see the contract deployment transaction in your wallet if you deployed the contract.

<img height="800" alt="image" src="https://github.com/user-attachments/assets/6f2cb538-1672-4d92-8e53-f572e36e8367" />

Navigating to "Main Menu" > "TandaPay Info", you will see this screen. This contains all of the on-chain information about your Open Tribunal community. Even though you deployed the contract, you aren't a member automatically, you will have to add yourself as a member. But you are saved as the secretary, so you will be able to interact with the contract and alter its state by adding new members, dividing them into subgroups, and so on...

## Sending Transactions to the Contract
<img height="800" alt="image" src="https://github.com/user-attachments/assets/2db08ef9-9db0-4d9a-9adc-c8b1846db890" />

The "TandaPay Actions" screen has several features:
- A "Complete Setup" helper, which is a sequence of macros, which themselves are a sequence of transactions. This helper is intelligent, and it reads data about your community and determines what transactions you should run to get things up and running.
- Individual Macros, which are macros that can help you with common tasks:
  - Add Required Members will check how many members you have and allow you to add members until you get to the minimum threshold (12).
  - Auto Reorganization will look at the status of all of the members and subgroups in your community, and run an algorithm to sort them all into valid subgroups between size 4 and 7, and it will give you the transactions required to do so
  - Define Expected Successor List will allow you to define a secretary successor list based on the size of your community
  - Initiate Default State will analyze the community to determine whether or not it's ready to go into the default state. You'll have to set a coverage requirement here.
- Suggested Actions, this will appear sometimes if there are suggested actions. It's a helper that queries information about the TandaPay community to determine what transactions you might want to send. It basically just serves as a filter
- Member Actions, these are raw transactions that can be sent to the protocol contract by any member. You can use these to override the macros and get more fine-grained control over the contract
- Secretary Actions, these are raw transactions that can be sent to the protocol contract by the secretary.

## Changing State 
If you would like to see the state of the TandaPay community change, here are the steps you should follow

### Step 1:
Gather at least 12 valid Ethereum addresses that you can use to populate your community with mock members. To just see the state of the contract change, you don't have to actually send transactions as them, but if you were setting up a real community, they would perform several actions themselves to properly join it. Some sample addresses you may use are:
```
(0) 0xA726263b90717e431EE068230bA5623469a5D5D9
(1) 0xBa2b5379CA0cF0ee8318E373Be29077261AF77e6
(2) 0x69c49CeF2a8511708d6B69Ff5e52fD01648C96Ba
(3) 0xb05B547b0D91fe2207B045748D8202D56E28494B
(4) 0x513Aed15F72c96E2F7aB2B51870BAF0E2779E29e
(5) 0x0038Dbb66ADfde33be12809fb461B99202530623
(6) 0x780706AF2Da223D2315ECD13b65D779D6Cd76040
(7) 0x07508Ce88229BE676B0df99F45B36B76582De2dC
(8) 0xB42F33417FEB6542C2766885647905043986a3Ab
(9) 0xe97e0a7848D95571B0d05065ca3Cc33999Baa2DC
(10) 0x1a9CC6e470D322F510edaBbbAD59EA6B80Ec87D5
(11) 0x1f2067cD4841F1ED475ff67E6BE4188C1Bb6aEfb
```

These are just for convenience, but you may just want to use your own if you intend to switch what wallet mnemonic you have loaded so you can see the community from the perspective of each individual user.

### Step 2:
Navigate to the Actions screen and click on "Complete Community Setup"
<img height="800" alt="image" src="https://github.com/user-attachments/assets/f44660bb-8c38-4570-8347-60c93e595059" />
<img height="800" alt="image" src="https://github.com/user-attachments/assets/c1e449bb-8227-45ec-9059-03f8748c62da" />

Once you click on it, you will see the "Add Required Members" macro. If you have a fresh community, it will have you execute 12 transactions; one for each of the 12 members that need to be added to reach the minimum required community size. **Note: you have to add yourself as well, even if you deployed the contract and specified your address as the secretary address**

<img height="800" alt="image" src="https://github.com/user-attachments/assets/b8623955-4bf6-442a-811e-43e843108f52" />

You will enter the addresses in the "Member Wallet Address" field, then click "Estimate Gas", and after you have the estimation, click "Execute" at the bottom. Then, it will bring you to the next transaction. This will take a few minutes to complete. 

### Step 3:
<img width="430" height="756" alt="image" src="https://github.com/user-attachments/assets/380f3bf6-9042-4fd1-9fe9-7897112e4e9d" />

After you have added all 12 members, you will get to see the Auto Reorganization macro in action. It will appear automatically after you completed the prior 12 transactions. Click "Continue" once you reach this screen.

<img width="429" height="393" alt="image" src="https://github.com/user-attachments/assets/3a17d050-ea69-4ba6-93d1-641de70b3c11" />

It will first have you create subgroups so that you have enough groups to contain all of the members. If you started fresh, you will send 3 of these transactions.

<img width="428" height="737" alt="image" src="https://github.com/user-attachments/assets/16a021ee-0b3c-4b0d-b7e7-525069a83b19" />

After that, you will assign each member to a subgroup; the beauty of this macro is that it fills out the information for you if its available. So you'll see that all you have to do is click "Estimate Gas" and "Execute" until all of the transactions are sent. No need to fill out the forms manually!

### Step 4:
<img width="417" height="468" alt="image" src="https://github.com/user-attachments/assets/798a64e5-d859-43aa-92a7-70c4b2ed4ce0" />
<img width="421" height="667" alt="image" src="https://github.com/user-attachments/assets/e6346dc5-e3be-43b3-87af-e0bdb9acb7db" />


After all of the members have been added and you sorted them into subgroups, you can then define the secretary successor list.

### Step 5:
<img width="453" height="512" alt="image" src="https://github.com/user-attachments/assets/82c5a731-0f2b-431b-8835-4ffe05b62d3f" />

The last step it will have you do is just to enter the total coverage amount. In this screen, you just enter the amount of ERC20 token you want for the entire community to be covered. This will be divided among all community members in their premium payments each month.

## Summary
<img height="800" alt="image" src="https://github.com/user-attachments/assets/1f068b15-6a43-43c1-84cf-2921d5a663b5" />

At the end, your community will look something like this shown above. You're in period 0 because you haven't left the initial period yet. Before you do that, if you have set up a real community, all of your members should send the "Join Community" and "Approve Subgroup Assignment" transactions.

<img width="422" height="479" alt="image" src="https://github.com/user-attachments/assets/f5a2e21c-22ba-49f1-b9c9-677eda501754" />
<img width="417" height="624" alt="image" src="https://github.com/user-attachments/assets/f674736d-9c82-4646-84dc-a4e7fc1fab1f" />

When you do join the community and pay your initial deposit, when you pay a premium, or when you otherwise send a transaction that involves the transfer of ERC20 tokens, you will have a button that says "Calculate ERC20 amount" which you can press.

This button will calculate the ERC20 amount that needs to be approved for spending on the TandaPay contract.
- *note*: this is a fragile system; the contract developer didn't leave a way to query these values directly, so this system works by approving 0 spending, simulating the contract call (which will fail since 0 is approved), catching the error, parsing the error, and extracting the value from that. So, there is a backup method if it fails, in the UI element seen below which is in "Network Settings". That form is already filled out with your contract address as the spender, and you can manually approve an amount, or click "MAX" to just approve spending by the contract in general, allowing you to bypass the "Calculate ERC20 cost" option in the transactions shown above. *if you run "Calculate ERC20 amount" again, your approved amount will be reset back to 0*
<img width="448" height="629" alt="image" src="https://github.com/user-attachments/assets/14224c6b-9ec1-4e03-9125-3461c30a40a0" />

- *note*: If you are trying to estimate the ERC20 amount for a transaction that otherwise cannot be sent for some other reason (e.g., trying to join the community when already a member, trying to pay a premium outside the premiums payment window) then it will fail and give you a generic error message

