# Cost-Aware Agent Orchestration

[Article index](../README.md)

**Delegation is a way to allocate work, not evidence that the work became cheaper.**

One capable agent can search, implement, run checks, and interpret results. That is simple, but broad discovery may consume context better reserved for implementation. Several agents can divide the work, but add input preparation, duplicated discovery, and integration overhead.

The design question is which work benefits from separation, and who remains responsible for accepting the result. This article describes a proposed allocation pattern, not measured token savings or a recommendation for a particular model.

## Separate execution from acceptance

A worker can discover relevant files without being authorized to change them. An implementation agent can modify a bounded area without choosing a new product direction. A coordinating agent can accept a result only within the authority it was given.

Think in roles rather than permanent model names:

| Role | Useful work | Boundary |
| --- | --- | --- |
| Mechanical tools | Search exact text, list changes, compare hashes, run defined checks | Tool output does not interpret the full requirement |
| Read-only discovery worker | Find candidate files, trace likely call paths, organize possible evidence | Candidate findings are not final conclusions |
| Implementation agent | Make an authorized, scoped change | Local completion does not settle integration or broader risks |
| Coordinating agent | Assign scope, connect results to the request, and check evidence | It must not invent authority or silently expand the task |

Roles do not require four separate agents. The same main agent may implement a small task and check its result. A separate implementation worker is useful only when the work is bounded enough to delegate.

An illustrative routing pattern is:

```text
Request and permitted scope
    -> Mechanical work? Use an appropriate tool.
    -> Broad discovery? Consider a read-only worker.
    -> Bounded independent implementation? Consider a coding worker.
    -> Integration and acceptance? Keep a clearly assigned owner.
```

These are branches of a decision, not stages every task must traverse.

## Let tools perform the mechanical steps

Use search, diff, schema checks, and test runners for operations they can check directly. An agent can choose relevant commands and interpret their results; it need not simulate those operations through prose.

Running a test is different from deciding whether that test covers the requirement. Similarly, listing changed files is different from deciding whether the change stayed in scope. Keeping those distinctions explicit avoids treating a summary as execution evidence.

## Give discovery workers a bounded question

A useful discovery request asks for relevant file locations, the suspected relationship between them, and evidence the main agent can inspect. It should not ask a read-only worker to modify code or make a final risk decision.

A tool-independent task brief can include:

```text
Goal and question:
Target revision or other fixed input:
Required context:
Permitted reading and editing scope:
Prohibited actions:
Acceptance conditions:
Checks to execute, if authorized:
Evidence to return:
Failures and unknowns to preserve:
Requested configuration and what can actually be observed:
```

Passing the whole conversation is not automatically better. Select the context needed for the question, while retaining constraints that materially affect the work.

A compact return should preserve evidence pointers and uncertainty, not just a confident conclusion. If the main agent must repeat all discovery to understand the answer, the intended benefit has largely disappeared.

## Distinguish verification from redoing the task

A completion report helps locate evidence. It is not a substitute for that evidence.

The accepting agent should compare the original request with actual changes, test execution, remaining failures, and any necessary state updates. It should distinguish a test that was written from a test that ran, and check that the evidence refers to the target being accepted.

Independent verification does not mean implementing the whole feature again. It means returning to the original conditions and inspecting the actual result rather than only restating the worker's summary.

A second model's agreement is also not ground truth. Two agents may share the same mistaken premise. Verification should connect to code, tests, contracts, or other evidence appropriate to the task.

The presence of a subagent does not imply continuous supervision. Progress checks and completion checks must be deliberately performed; do not report them merely because delegation occurred.

## Close the loop with requirements, not agreement

For delegated implementation, define what the accepting agent must independently inspect before assigning the work. A concise handoff can connect each acceptance condition to the changed artifact, an executed check, its target revision and environment, and any unresolved limitation. This is a proposed evidence format, not a requirement for another management layer.

```text
Original request and acceptance conditions
    -> Bounded implementation
    -> Actual changes and execution evidence
    -> Independent comparison with the original conditions
    -> Scoped correction and recheck when needed
    -> Completion within the authorized boundary
```

As a fictional example, a worker may report that notification delivery passes while its evidence covers only the first successful delivery. If the original task also requires duplicate-delivery handling, the accepting agent should preserve that gap, request or perform the missing authorized check, and examine the resulting state. A second confident summary does not close the gap.

Choose the depth of checking from the consequences and uncertainty of the change. A small text edit does not justify repeating an entire integration suite; a persistence or accounting change should not be accepted solely from a screen that looks correct. Reuse evidence only while its scope and target remain applicable.

Separating execution from acceptance means assigning responsibility and checking against independent evidence. It does not require different model brands, continuous polling of workers, or reimplementing the same feature twice. It also does not introduce a mandatory editorial review process for these learning articles.

## Design tasks that can terminate

Acceptance criteria describe success. A termination contract also describes when work should stop without success, what limits apply to repeated attempts, and which unresolved facts must survive the stop.

This is a proposed extension to the existing task brief, not a requirement for another planning document. Define a finite retry budget, whether that budget counts the initial attempt, which failures are retryable, and a bound on waiting or polling where a dependency can remain unavailable. Apply the limits across delegated work rather than silently resetting them by renaming a task or starting another worker.

Repeatedly reading the same unchanged scope without a new hypothesis or additional evidence is a reason to stop that investigation. It is not a reason to abandon unrelated unfinished work. Repeating an unchanged deterministic check should likewise require an explanation of what new information it could supply. A deliberate repeatability experiment is different: its repetitions and interpretation belong to the experiment's protocol.

| Condition | Bounded response | What not to claim |
| --- | --- | --- |
| The authorized result and required checks are satisfied | Close the task and report the applicable evidence | Universal correctness outside the checked scope |
| A repeated investigation yields no new evidence | End that investigation and continue independent work | That every remaining question is resolved |
| An optional discovery worker is unavailable | Record the unavailable result and use direct evidence where sufficient | A product defect caused by the missing worker |
| A required check cannot run | Preserve the blocker and complete other authorized work | That the missing check passed |
| The retry or wait budget is exhausted | Stop the affected path and report attempts and the unresolved condition | Success merely because execution ended |

Keep optional discovery off the critical path when the accepting agent can obtain sufficient evidence directly. Do not turn an assigned helper into a new prerequisite merely because it was invoked. Conversely, calling a check optional does not remove an original requirement that depends on its evidence.

The caller or execution harness must actually enforce cancellation and budgets; a prompt that requests them is not execution evidence. Cancellation must respect the operation's semantics, especially where effects may already have occurred. A retry ceiling limits an authorized action; it does not authorize repeating a deployment, purchase, or data mutation.

Report meaningful progress as completed scope, new findings, remaining work, and blockers. Avoid inventing percentages or expanding into unrelated cleanup just to keep working. A stopped task with an explicit gap is more accurate than a completion statement that hides it.

These limits make the workflow's stopping behavior explicit. Their presence alone does not establish measured time or token savings.

## Account for the whole workflow

Lower main-agent usage alone does not establish lower total cost. Compare the complete task:

```text
Direct execution
    = discovery + implementation + verification

Delegated execution
    = task preparation + worker execution + result intake
      + implementation/integration + verification + rework
```

This is an accounting outline, not a claim that these components have already been measured. Track usage and monetary cost for each execution path where they are observable. Record unavailable data as unknown rather than treating it as zero.

Wall-clock time is another measure. Parallel work may finish sooner without using less total computation. Fewer files read or fewer characters returned should not be reported as token savings without the relevant measurement.

Possible comparison fields include total input/output usage, time to completion, repeated exploration, useful candidate findings, defects found during verification, and rework introduced by a bad handoff. Use comparable task scope and acceptance conditions.

## When delegation may help—and when it may not

Delegation is worth considering when discovery is broad, several investigations are independent, or a bounded implementation can be separated without competing writes.

Direct execution may be simpler when the relevant file is already known, the change is small, or preparing and collecting a worker's task would exceed the work itself.

Parallelism needs an integration plan when tasks touch shared files, schemas, or contracts. Assigning different agents does not remove those dependencies.

Model and reasoning settings should follow the work and available environment. A low-cost worker that misses the relevant path can make the entire workflow more expensive. Conversely, the strongest available configuration is not automatically justified for every mechanical step. Requested settings and observed settings should remain distinct.

## Budget the whole workflow, not just the next call

When AI tools have different usage limits, allocate them by task value and independence rather than giving every tool an equal share. Distinguish broad read-only discovery, bounded implementation, mechanical checks, and final acceptance. Identify which work can continue without waiting for a worker.

A task budget can set a default call limit, define what evidence justifies an extra call, and stop retries that return no usable information. This is an operational constraint, not proof that a provider or model is universally cheaper. If a worker returns nothing useful, record the result as unavailable and continue independent work rather than creating an indefinite dependency.

Compare total effort: preparing the handoff, waiting, reviewing, integrating, rerunning checks, and repairing mistakes. Fewer calls are not automatically better, and more agents do not automatically create parallel progress. Optimize for an acceptable result within an explicit resource budget.

## Delegate implementation with a bounded review loop

A coordinating agent can prepare a scoped plan, assign implementation to a worker, inspect the changes and test evidence, and request a bounded correction when needed. If repeated corrections fail, take over or stop with an explicit unresolved result rather than extending the loop indefinitely.

Keep high-risk changes under the appropriate owner's direct control or independent review. An exhausted usage budget can be a reason to pause or choose an authorized alternative, not a reason to skip acceptance criteria. Record the actual division of work separately from the intended policy. A documented delegation loop does not demonstrate lower cost without measurement.

## Separate shared operating rules from project-specific exceptions

A common delegation policy can be maintained in one shared configuration while product repositories retain their particular constraints. Before removing duplicated rules, confirm which tools actually load the shared configuration and how local overrides are resolved. A documented priority does not prove that every execution followed it. Keep the change small and verify observed behavior rather than creating another layer of orchestration solely to manage the policy.

## Avoid process inflation

An orchestration layer should help execute the permitted work, not repeatedly reopen decisions already settled for that scope. Revisit a decision when new evidence exposes a material problem, not merely because another agent joined.

Use checks proportionate to impact. A wording change and a data-integrity change should not receive identical treatment. Existing evidence can be reused only when its target and scope remain applicable and subsequent changes have not invalidated it.

**Optimize the cost of producing an acceptable result, including verification and rework—not the number of agents or the apparent cheapness of one call.**

Related: [Context Architecture](context-architecture-for-solo-agent-development.md) · [Benchmark Design](benchmarking-quality-performance-and-reliability.md)

## Plan for a temporarily unavailable reviewer

Separate broad discovery from deeper independent reasoning. If a preferred reviewer is unavailable, an alternate read-only worker can examine the same bounded question, but its result must be accepted on its evidence rather than its model name.

Record requested and observed execution settings where available, the review scope, findings, omissions, and whether execution was complete or partial. A partial execution may still contain useful findings; it is not proof that every acceptance criterion was checked. Keep the final decision with the coordinating agent and verify fixes in the actual project.

This fallback pattern provides a way to continue within a budget or availability constraint. It does not establish equivalent reviewer accuracy or lower total cost without comparison.
