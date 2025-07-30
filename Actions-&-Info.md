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

# Actions
<img width="508" height="307" alt="image" src="https://github.com/user-attachments/assets/8f3e164e-c42f-4267-ad32-f8a76aabaa75" />

The actions screen is divided into five sections. Complete setup just contains a single button that initiates a chain of macros to initialize the community and reach the default state. NOTE: Ensure that ALL members have been added before initializing the default state; if you aren't certain that you have added all members, just close the macro before sending that transaction. Individual Macros contains macros that perform specific actions; auto-reorg is especially useful because it can help you (as a secretary) reorganize your community after entering a fractured state.

The other three sections are raw transactions you can send to the smart contract; "suggested actions" will only appear sometimes, when there are actions being suggested, and this is just a  filter that can sometimes help you find transactions you might be looking for more quickly. It queries the on-chain state and determines what transactions might be possible to send. "Member Actions" and "Secretary Actions" are just raw smart contract actions that are divided based on what roles can send them; Any member of the community may send a Member Action; only the secretary may send a secretary action.

# Order of Operations / Period Timeline
## Community Setup
For community setup, the order of operations is as follows:
1. add members to the community. This step should be completed first. At least 12 members are required to be added to the community, and the macro will have you add exactly enough to reach 12. However, if you anticipate adding more than 12 members, *do not* proceed with the other steps.
2. create subgroups to divide members into, and assign the members to those subgroups. The auto reorganization feature will help you with this and do it automatically. Do this once you have added *all* members to your community.
3. define a secretary successor list. This can technically be done before creating subgroups / dividing members, but should ideally be done afterwards as a final step before initiating the default state.
4. initiate the default state, and set a coverage requirement. After you are certain that you have fully completed all of the prior states, only then do you run this transaction. Once you have run this, following the previous events can either fail or have different, unintended side effects because the contract operates differently in this state.

Once you have reached this point, you are almost ready to begin the first period. You have done the one time setup tasks, and at this point, members need to do the following, exactly in this order:
1. have members each sign the "join community" transaction. This will take an initial deposit from them, equal to 1.1x the base premium, and place it in their savings account
2. have members each sign the "approve subgroup" transaction. This will allow them to approve their subgroup assignments and be sorted into the subgroups that the secretary assigned them to, which is critical before initiating the first period.
3. have each member sign the "pay premium" transaction. This will take their base premium, and also enough to top up their savings account so that it is 1.2x the base premium. Mathematically, this works out to 1.1x the base premium again this time, just like the join transaction.
4. finally, the secretary may sign the "advance period" transaction. Now, the community is officially in the first period and the contract is operational.

The above process can be delayed until users are able to get their funds together, and in the mean time they can communicate with each other using the communication channel(s) they set up.

## Normal Period Timeline
- Refunds are issued after 3 days have elapsed, and before 4 days have elapsed. Anyone can send the "issue refunds" transaction, and it is critical to be sent to make refunds available for withdraw; if this transaction is missed, calling it in the subsequent period will technically work, but should never be done this way.
- secretaries can only inject funds or divide a shortfall in the first 3 days of a period
- Premiums are paid after at least 27 days have elapsed in the period; this means in the final 3 days, premiums can be paid, which give users coverage for the following period
- claims must be submitted no later than 14 days after the period has started
- claims must be whitelisted no later than 15 days after the period has started
- the period may be advanced after at least 30 days have elapsed, plus any additional days that were added