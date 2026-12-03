# Voting

A DAO's voting configuration determines the rules of the voting process. Things like the passing threshold and voting duration.

## How to update the voting configuration

To change the voting configuration of a DAO, you must submit a [governance proposal](../proposals/what.md) containing the `Update Voting Config` action from the `DAO Governance` category.

If you have multiple choice proposals enabled, you will instead see two different actions, one labeled `Update Single Choice Voting Config` and the other `Update Multiple Choice Voting Config`. You may configure each proposal type (single and multiple choice) separately, though they should probably be kept in sync so the voting experience is consistent.

## Parameters

You can update all of these parameters with the action(s) mentioned above at any time.

### Passing threshold and quorum

The _**passing threshold**_ is the `Yes` threshold needed to pass a proposal. It defaults to majority (i.e. any votes above 50%). It sounds simple, but it gets tricky very fast because it works differently depending on whether or not the quorum is enabled. In both cases, `Abstain` votes are left out of the passing threshold calculation, and a proposal where every vote cast is `Abstain` fails.

The _**quorum**_ is the proportion of all voting power that must vote for a proposal to be **passable**. It defaults to 20%. For single choice proposals, quorum can be disabled.

#### Multiple choice proposals

Multiple choice proposals use quorum in the same way, but they do not have a passing threshold. Instead, as long as the quorum is met, whichever option received more votes (i.e. the plurality of votes) wins. You cannot disable quorum for multiple choice proposals.

Read on to understand how passing threshold and quorum affect each other for single choice proposals.

#### With quorum enabled

If your DAO has a quorum set, the passing threshold is only calculated among **those who voted `Yes` or `No`**. `Abstain` votes count towards the quorum, but not towards the passing threshold.

For example, with a quorum of 40% and a passing threshold of 75%, a proposal could pass with only 30% of the total voting power having voted `Yes`. Imagine: 40% of the total voting power votes on the proposal, with 30% voting `Yes` and 10% voting `No`. Quorum is met. Of the `Yes` and `No` votes, 75% (30 out of 40) are `Yes`, so the proposal passes once voting ends, even though only 30% of the _total_ voting power voted `Yes`.

Now imagine the same proposal, but with 15% voting `Yes`, 5% voting `No`, and 20% voting `Abstain`. Quorum is still met, since all 40% of the votes count towards it. `Yes` makes up 75% (15 out of 20) of the `Yes` and `No` votes, so the proposal passes once voting ends, even though only 15% of the _total_ voting power voted `Yes`.

{% hint style="info" %}
If voting is still open, a proposal with a quorum can only pass early once the passing threshold is met among all voting power except `Abstain` votes, since the outcome can no longer change. In the second example above, for instance, that would require 60% of the total voting power to vote `Yes` (75% of the 80% that did not abstain), so the proposal only passes when voting ends.
{% endhint %}

Setting quorum to 0% means that any single voter can pass a proposal by themself. _This is different from disabling quorum._

{% hint style="info" %}
Enabling a quorum helps when there is a risk of low participation in a DAO. Large token-based DAOs likely face this risk as membership is fluid and attention is finite. Setting a quorum low enough ensures that the DAO cannot be locked due to lack of sufficient participation. However, setting a quorum too low can lead to proposals passing that do not represent enough member's preferences (if not enough people are paying attention).
{% endhint %}

#### With quorum disabled

If your DAO has no quorum set, the passing threshold is calculated among **all voting power except `Abstain` votes**. This is considered an absolute threshold. Voting power that does not vote at all still counts, so not voting works against the proposal, just like voting `No`. `Abstain` votes are removed from the calculation entirely.

For example, with a passing threshold of 67% and nobody abstaining, a proposal will pass once 67% of the total voting power has voted `Yes`.

With abstentions, the threshold is calculated among the remaining voting power. For example, with a passing threshold of 80%, imagine 60% of the total voting power votes `Yes`, 30% votes `Abstain`, and the remaining 10% votes `No` or does not vote. Removing the `Abstain` votes leaves 70% of the voting power, and `Yes` makes up 85.7% (60 out of 70) of it, so the proposal passes. Without the `Abstain` votes, 60% `Yes` would not have been enough to pass.

If the passing threshold is set to majority, `Yes` must be more than 50% of all voting power except `Abstain` votes.

{% hint style="info" %}
**Why does `Abstain` work this way?** `Abstain` means "present, but neutral." With an absolute threshold, every bit of voting power that does not vote `Yes` already works against the proposal. If `Abstain` stayed in the calculation, it would have exactly the same effect as voting `No` or not voting at all, so there would be no reason for the option to exist. Removing `Abstain` votes from the calculation is what lets members participate without taking a side. This behavior matches the [cw3 proposal logic](https://github.com/CosmWasm/cw-plus/blob/main/packages/cw3/src/proposal.rs) in cw-plus, which DAO DAO's voting is based on.
{% endhint %}

{% hint style="warning" %}
Because of this, abstaining makes a proposal **easier** to pass than not voting at all. If you oppose a proposal, vote `No`.
{% endhint %}

{% hint style="warning" %}
Threshold and quorum can be very confusing. Please be careful and check your understanding with others before making any changes.
{% endhint %}

### Only members execute

If enabled, only members may execute passed proposals. If disabled, anyone can. This defaults to enabled.

### Voting duration

This is the maximum time proposals remain open for voting.

### Allow revoting

If enabled, votes can be changed before the voting duration ends. This defaults to disabled.

{% hint style="info" %}
When this is enabled, proposals always remain open for their entire duration. This is because the proposal outcome cannot be determined if votes can be changed.

When this is disabled, proposals will pass or fail early if sufficient voters cast votes to determine an outcome.
{% endhint %}
