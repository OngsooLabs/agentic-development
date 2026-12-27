# Simulating Game Progression Before Monetizing It

[Article index](../README.md)

An economy can pass every arithmetic test and still produce an undesirable progression experience. Simulating it is useful when the model exposes its assumptions rather than pretending to predict human spending.

## Model the whole progression loop

Represent income from first clears, repeated play, recurring missions, and challenge rewards alongside spending on upgrades and item combinations. A simulator that grants upgrade materials without charging the corresponding currency will overestimate progression.

Compare explicit play and purchase profiles. Keep their starting state, rules, reward schedule, and random seeds comparable. Measure how long a profile is blocked at each progression milestone, not only the total time to finish.

An illustrative profile may spend currency on whichever upgrade gives the largest predicted improvement. Real players may choose differently, play irregularly, or stop altogether. Record these assumptions.

## Inspect trade-offs, not just aggregate targets

A paid profile may progress faster overall while getting stuck longer at one milestone. A change to recurring income can fix one bottleneck and leave another untouched. Examine the milestone distribution and each source and sink before changing rewards, prices, or encounter difficulty.

A combat-power score can be useful for guidance, but it may fail across character matchups or interacting effects. Calibrate it with representative battles, retain the measurement version, and report the error rather than presenting the score as a guaranteed win probability.

Keep experiments reproducible, compare alternatives against a fixed baseline, and retain rejected results. An accepted exception to a target remains an exception, not a passing measurement.

## Follow an upgrade through a save migration

Suppose a crafting update replaces stacks of duplicate items with one owned item and a pool of materials. A useful accounting check is to convert both representations into the same base unit. Include the value of the equipped item exactly once. Load the migrated save a second time to detect a refund that repeats.

Now reverse the order of two rewards, a rare item and a bundle of common copies. Check the grade, leftover materials, and currency after each step. A player who crafts before the rare drop may pay a fee the other player avoids. Both can finish with the same item and reach the next upgrade on different days.

For each profile, report the first day it reaches each milestone and the share that never reaches it during the simulation. A median calculated only among successful runs can make a slower progression path look faster.

## Let retries change who reaches the next encounter

A model that waits for a target win rate before advancing assumes a patient player. Someone who retries immediately can reach a later encounter with fewer resources and a weaker collection. A streak of losses there may have begun with an unusually early win several encounters back.

Run the same reward schedule with a waiting policy and a retry policy. At each first clear record attempts, elapsed days, deck strength, and unused resources. Include players who never clear the encounter. Compare the next encounter twice, first with the states each policy produced and then with matched starting strength.

The same distinction matters for bundles. Converting every reward into a common currency gives a nominal comparison. To test whether a bundle actually saves time, start from the same inventory, spend the same amount in each run, and measure time to the next useful upgrade. Report leftover resources that could not be spent because another ingredient was missing.

## Distinguish simulated purchases from real commerce

A test purchase service can exercise product limits, subscription periods, daily claims, reward presentation, and rejected operations. It cannot establish willingness to pay, store receipt correctness, refunds, or production entitlement settlement.

Real commerce needs its own transaction ownership, idempotency, atomic reward settlement, authoritative time, recovery, and platform tests. Do not infer these guarantees from a local wallet or a simulation.

## Limits

This is an illustrative development workflow, not a prediction of player behavior or a recommendation for particular prices. Human playtests and real market evidence are required to evaluate effort, fairness, retention, and revenue.

Related: [Designing Game Progression Without Random Unlocks](progression-without-random-unlocks.md).
