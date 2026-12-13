# What to Validate After a Game Soft Launch

[Article index](../README.md)

A successful store submission proves neither acquisition nor recurring player value. A soft launch is an opportunity to distinguish those uncertainties, not an automatic justification for the next feature.

## Define the questions before reading the dashboard

- Acquisition: are suitable players reaching and installing the game?
- Activation: do they understand and complete the initial experience?
- Engagement: do they voluntarily repeat a level or explore another mode?
- Retention: do they return in later sessions?
- Commerce: do they choose to spend, and does the cost of serving them support that behavior?

Choose an observation window and denominators for each. Small samples are useful for finding problems but may not support reliable retention or conversion estimates. Separate internal testing from real user activity.

## Event semantics matter

An illustrative stage-start event can refer to a first progression attempt or a voluntary replay. Combining those modes can hide onboarding friction or inflate apparent progression. Use a stable mode field consistently across start, completion, failure, restart, and quit events. Test every path, including the successful replay, rather than assuming a common event name guarantees consistent data.

Check three boundaries independently: the client created the intended event, the analytics provider received it, and the report aggregated it as intended. Respect the user's collection preferences.

## Decide what to learn next

If acquisition is too small, do not diagnose gameplay from nonexistent player sessions. If players arrive but quit before the tutorial ends, investigate that journey. If the core journey works but people do not return, test a retention hypothesis before funding a large content expansion.

## Separate acquisition tests from market evidence

When the available audience is too small, investigate acquisition and measurement before concluding that gameplay or monetization needs redesign. Low-cost discovery experiments may include store listing improvements and suitable community outreach. Track their results rather than assuming they will produce installs.

Installations by the development team or invited acquaintances can be useful for checking instrumentation and flows. Label them as such; they are not automatically representative market demand. Delay retention judgments and large content investments until the relevant evidence is available.

## Separate regional availability from demand

Adding regions to a store configuration is an acquisition experiment, not evidence of increased reach or retention. Track the decision, submission, approval, actual availability, and installation as separate states. Check applicable regional obligations and product availability before expansion.

Compare acquisition cohorts by region, platform, and release period rather than treating newly available markets as equivalent to existing ones. If no paid promotion is planned, measure organic discovery separately and retain the uncertainty associated with a small audience.

## Limits

This is a measurement design, not a report of any game's performance. Event logs do not establish motivation without complementary observation or feedback.

Related: [Low-Cost Operations and Demand Validation](low-cost-operations-and-demand-validation.md).
