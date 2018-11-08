## Staking

### Written by Kenta Iwasaki, Heyang Zhou.

The minimum default stake that must be made to upgrade node into becoming a validator is **2500 PERLs**. This minimum default stake is still tentative, and is subject to vote by the community.

To place a stake, you may either use Lens or via. the command-line type the command:

```shell
> Enter a message: ps 2500
Success! Your stake placement transaction ID: <..>
```

Likewise, should you wish to revert/withdraw your stake back into PERLs, you may either use Lens or execute the following command via. the command-line:

```shell
> Enter a message: ws 2500
Success! Your stake withdrawal transaction ID: <..>
```

All PERL amounts (2500) specified in the examples above may be changed accordingly. The system will reject any attempts to stake less than 2500 PERLs.

## Validator Rewards

Transaction fees are denominated to validators as a form of compensation for the hard work of validators responsibly filtering out Byzantine transactions/preventing Byzantine activity for the network.

Tentatively, transaction fees right now are either **2 PERLs**, or **5% of the value of a monetary transaction**; whichever one is larger.

One primary problem in rewarding validators is figuring out which validators rightfully deserve the transaction fees of a transaction that is validated, with respect to the amount of stake they deposited into the network.

Wavelet addresses this incentive system in a particularly novel way by making use of heuristics derived from the directed-acyclic-graph of transactions each node stores.

To illustrate how this system works, firstly, let's denote a transaction T that has just been accepted by the network.

Then:
1. We grab transaction T's ancestors for the last Kᵥ depths (Kᵥ is tentatively set to 5).
2. We filter out all ancestral transactions that are from the same sender as T.
3. If there are no transactions left, we do not deduct any transaction fee or reward any validators.
4. We grab a list of all transaction senders from the list of filtered ancestral transactions we obtained.
6. We make use of BLAKE-2b and hash together the list of filtered transactions IDs to construct an entropy source E in selecting a validator to reward.
7. We grab the last 16 bits of E as some threshold value X'.
8. We model a weighted uniform distribution by a random variable X, and select whichever validator has a weight X ≥ X' as a reward recipient.
9. We transfer transaction fees from T's sender to said validator reward recipient.

Assessing this incentive mechanism, we notice that:

1. Validators are incentivized to continually build valid transactions to have a chance of attaining a reward.
2. It is difficult for users to selectively build transactions on top of certain graph paths to enforce a Sybil attack where they can easily be refunded their transaction fee.
3. Validators willingly voting positively for malicious transactions will not in the eyes of honest validators attain any validator reward.

## Disclaimer

This page is still a work-in-progress; if any questions about said mechanism comes into mind, please do open a Github issue.


