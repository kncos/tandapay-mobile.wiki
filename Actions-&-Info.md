# Info

<img height="800" alt="image" src="https://github.com/user-attachments/assets/55c179df-aa55-4f9d-976e-88557b084337" />

The info screen is relatively simple, and it has the information you need to interact with the contract. If you visit this page after switching networks, you need to press the "refresh" button. The information displayed includes:

The state, which is the current status of the community; this can be initialization, default, fractured, or collapsed

The current network (just shows which network you have selected, which is relevant to know what network the contract address is on, payment token, etc.)

An abbreviated contract address; this is pulled from your network settings, so the abbreviated version is just to get a quick glance and make sure you have the right address

The base premium; this is the premium you pay assuming you don't have any shortfalls in your savings account, or otherwise just the lowest amount your premium can ever be

total coverage; this is the total amount of base premiums paid by the entire group. essentially (base premium * number of members)

payment token address; this is the address of the payment token being used in the contract. this can help you configure a custom token if needed

members; this shows the number of members on this screen. If there are members in your community (once you set it up), you can press the "VIEW" button to see each member and their status

subgroups; this shows the number of subgroups in the community. If there are subgroups (once the community is set up), you can press the "VIEW" button to see each subgroup and its status, as well as each member in it

The current period information; this will show you the time elapsed, time remaining, which period Id you're in, and how many claims have occurred. For claims, if you press the "VIEW" button, you will be able to see information about them, such as the address that made said claim

You can see your status at the bottom. Once you have a community set up, you will see your member ID, your role within the community, your status, and what subgroup you're in. You also see whether your premium is paid and whether coverage is eligible; the status can be "Valid (covered)" while the "coverage eligible" is "no"; the reason for this is that your status is updated immediately, whereas premium paid and coverage eligible update when the period is advanced. So, those refer to *this* period, and your status is basically whether or not you're in good standing right this instance. These values are queried directly from the smart contract. Your status will also include how much funds are in your community and savings escrow. It also shows whether you have pending refunds, and what refunds have been issued and if they are available to withdraw.

