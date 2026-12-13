# Keep Rewarded In-App Surveys Separate from Store Reviews

[Article index](../README.md)

A survey can collect actionable feedback from players, but the reward must not buy a positive opinion or a store review. Treat feedback collection, reward settlement, and review requests as different responsibilities.

## Design the participation contract

If a survey offers a reward, explain it before the survey starts and grant it regardless of the submitted opinion. Make participation optional. Keep store review requests unrewarded and avoid requiring survey participation as a condition for requesting a review. A common menu position is a UI choice, not a reason to couple eligibility or rewards.

Do not condition a store review prompt on a positive survey answer. This is a design principle, not a legal or platform-policy determination; check the current store rules before implementation.

## Enforce the reward on the authoritative server

Use a durable account-level completion key and a single atomic operation for accepting the first valid response and granting its reward. Retries, repeated taps, account switching, and older app versions must not cause an additional grant. Changing the questionnaire schema should not silently reset an existing reward entitlement.

## Version the data, not the incentive

Validate answers against the questionnaire version. Free text needs an explicit purpose, clear user guidance, reasonable size limits, compatible client/server normalization, and defined deletion behavior. Test malformed Unicode, empty or unexpected text, repeated requests, and account deletion. Limit raw response access; remove account identifiers from analytical exports when they are not needed.

A successful server deployment, an emulator submission, an actual device submission, and updated public privacy disclosures are separate verification outcomes. Check them separately.

## Revalidate the contract when reusing it in another app

A previously tested survey pattern still needs product-specific verification. Expose the survey only when the current backend supports its contract, check account-switch and stale-response behavior, and verify that an accepted submission changes the correct authoritative balance only once. Test both repeated request identifiers and new identifiers for the same completed entitlement.

Check privacy disclosures and the applicable policy version separately from the code release. Verify actual text input, font coverage, long input clipping, and native keyboard behavior on target devices. A successful emulator or server test cannot establish every mobile interaction.

## Limits

An incentive can change who answers, and a survey is not a representative sample by default. Report that limitation and do not claim compliance or improved participation without evidence.

Related: [Idempotent Match Settlement](idempotent-match-settlement.md).
