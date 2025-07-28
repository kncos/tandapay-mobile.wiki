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

### Wallet Setup Screen
<img width="1080" height="2400" alt="image" src="https://github.com/user-attachments/assets/731c5ad8-f3d2-4758-a1d0-cda191925b3f" />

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