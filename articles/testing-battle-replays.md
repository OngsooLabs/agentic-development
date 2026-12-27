# How to Test a Battle Replay Across Devices

[Article index](../README.md)

Two machines can name the same winner even when they disagree about the fight. A shield might break one tick earlier, changing the score without changing the winner. If a server rebuilds battles from player inputs, the comparison needs to reflect what the server actually awards.

## Start with a replay you can explain

Take a small encounter in which a shield expires on the same tick as a hit. Specify the order of those events. Record the rules and content versions, initial loadout, random seed, and accepted inputs with their simulation ticks. A build number alone can be ambiguous when content updates independently.

Generate a record on a target device and replay it with the verification code used by the service. Keep a few deliberately difficult cases alongside a broader sweep of seeds. Include a timeout, a simultaneous defeat, and an action on the last eligible tick.

## Find the earliest disagreement

| Observation | What to compare next |
| --- | --- |
| State differs before the first input | Loaded content, equipment defaults, and initial random state |
| The same input lands on different ticks | Conversion from device input time to simulation ticks |
| Damage agrees until a shield expires | Event ordering and rounding at the boundary |
| Final state matches but scores differ | Scoring rules and the tick used to close the encounter |

For a simulation intended to reproduce exact values, compare a compact trace of relevant state after each step. When the trace differs, rerun the first divergent interval and inspect the actual values. Include timers and queued effects when they influence later decisions. A trace that covers only health will miss a cooldown drifting before the next attack.

## Report the path each test exercised

A phone-generated record replayed on a workstation exercises the phone runtime and the verifier. Submitting that record to a running service also exercises serialization, version checks, and request handling. A lost response followed by a retry introduces a further question about whether the reward was recorded once.

Keep separate counts for these paths. For each, name the producing runtime, verifying runtime, content version, scenarios, and mismatches. If only one device family ran the test, leave others unverified. When content changes, rerun the relevant cases and explain any change to expected outcomes before replacing the reference records.

For the reward side of the test, see [Idempotent Match Settlement](idempotent-match-settlement.md).
