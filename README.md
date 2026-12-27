# Agentic Development

Practical learning notes on **context design, agent orchestration, permission boundaries, execution observability, quality evaluation, and benchmarking** in AI-assisted software development.

The central question is not simply which model to use. It is how to help an agent find the right context, work within a clear scope, and connect its conclusions to evidence.

These articles turn development observations and design discussions into general patterns. They are not a framework, a formal maturity model, or documentation of any product's current implementation.

## Articles

| Question | Article |
| --- | --- |
| How can a battle be reproduced across devices and checked by a service? | [How to Test a Battle Replay Across Devices](articles/testing-battle-replays.md) |
| How can one studio site support games with distinct identities? | [One Studio Website for Games That Look Nothing Alike](articles/studio-and-game-identity.md) |
| How can a game economy be simulated before real monetization? | [Simulating Game Progression Before Monetizing It](articles/simulating-game-progression-economies.md) |
| How should account deletion be authorized, executed, and verified? | [Account Deletion Is a Staged Operation, Not a Single API Call](articles/account-deletion-as-a-staged-operation.md) |
| How can combat effects communicate mechanics clearly? | [Combat Effects Are a Visual Language, Not Just Decoration](articles/combat-effects-as-visual-language.md) |
| How can localization preserve gameplay behavior? | [Localization as a Behavior-Preserving Refactoring](articles/localization-as-behavior-preserving-refactoring.md) |
| Why should missing operational metrics never be treated as zero? | [Missing Analytics Data Is Not Zero](articles/analytics-missing-data-and-ai-interpretation.md) |
| What should be measured after a game soft launch? | [What to Validate After a Game Soft Launch](articles/soft-launch-validation.md) |
| How can survey incentives avoid influencing store reviews? | [Keep Rewarded In-App Surveys Separate from Store Reviews](articles/rewarded-surveys-and-store-reviews.md) |
| Why should auto-battle strategy and combat spectacle be evaluated separately? | [Strategy Can Be Fun While Auto-Battle Is Boring](articles/strategy-and-spectator-fun.md) |
| How can generated 2D character poses stay consistent in a game? | [Consistent AI-Generated 2D Characters Need an Art Contract](articles/consistent-ai-generated-2d-character-art.md) |
| How can a feature-complete game still fail its gameplay test? | [When a Feature-Complete Game Still Isn't Fun](articles/feature-complete-but-not-fun.md) |
| Why is audio-file analysis not enough to choose game sounds? | [Why Sound Selection Needs Listening, Not Just File Analysis](articles/sound-selection-requires-listening.md) |
| How should mobile driving controls, camera response, and telemetry be validated together? | [Designing Mobile Driving Controls as a Feedback System](articles/mobile-driving-controls-and-feedback.md) |
| What must be checked when AI-generated UI artwork becomes a Unity interface? | [From AI-Generated UI Assets to Usable Unity Screens](articles/ai-generated-ui-assets-in-unity.md) |
| How can core game abilities be unlocked without random rewards? | [Designing Game Progression Without Random Unlocks](articles/progression-without-random-unlocks.md) |
| How can one developer preserve decisions across sessions and agents? | [Context Architecture for Solo Agent-Driven Development](articles/context-architecture-for-solo-agent-development.md) |
| When is delegation worth its coordination and verification cost? | [Cost-Aware Agent Orchestration](articles/cost-aware-agent-orchestration.md) |
| How can an AI-assisted experiment reach a defensible stop decision? | [When an Experiment Fails](articles/when-an-experiment-fails.md) |
| Why do release builds need independent acceptance tests? | [Release Builds and Acceptance Tests](articles/release-build-acceptance-tests.md) |
| How can scheduled content remain consistent across configuration changes? | [Version-Pinned Scheduled Content Generation](articles/version-pinned-scheduled-content-generation.md) |
| How should multiplayer motion stutter be measured? | [Measuring Multiplayer Motion Stutter](articles/measuring-multiplayer-motion-stutter.md) |
| How can match rewards be settled exactly once? | [Idempotent Match Settlement](articles/idempotent-match-settlement.md) |
| How can game modes avoid polluting persistent settings? | [Game Mode State Ownership](articles/game-mode-state-ownership.md) |
| How can a SaaS team reduce operating cost while testing real customer demand? | [Low-Cost Operations and Demand Validation](articles/low-cost-operations-and-demand-validation.md) |
| What is an agent allowed to do, beyond what its tools can do? | [Capability Is Not Authority: Defining Permission Boundaries for Coding Agents](articles/agent-authority-boundaries.md) |
| How do requested settings differ from observed model execution? | [Model Routing Is Not Model Observability](articles/model-routing-and-observability.md) |
| How should quality, latency, and failed requests be measured separately? | [Benchmarking Quality, Performance, and Reliability](articles/benchmarking-quality-performance-and-reliability.md) |
| How should findings become bounded changes and evidence-bounded product claims? | [From Benchmark Findings to Bounded Product Changes](articles/from-benchmark-findings-to-product-changes.md) |
| What should generated content and automated playtests actually prove? | [Evidence-Carrying Content and the Limits of Automated Playtesting](articles/evidence-carrying-content-and-playtesting.md) |
| How can local fakes preserve service, ownership, and publication semantics? | [From Local Fakes to Production: Service Boundaries and Data Ownership](articles/local-to-production-service-boundaries.md) |
| How can semantic evaluation complement rules without becoming unquestioned truth? | [Designing AI Judges for Quality Validation](articles/designing-ai-judges-for-quality-validation.md) |
| How can security validation stay bounded while checking responses and side effects? | [Risk-Based Security Validation Without Building an Attack Platform](articles/risk-based-security-validation.md) |

Start with context architecture for project continuity, orchestration for task execution, permission boundaries for authorized scope, model observability for execution evidence, the evaluation articles for measurement design, or bounded product changes for the decisions that follow measurement. There is no required reading sequence.

## How to read these notes

The patterns are starting points for reasoning about trade-offs, not universal prescriptions. Solo and team workflows can combine domain-based documentation with time-based task continuity. Delegating more tasks does not by itself establish lower cost or better results. A successful API response does not by itself establish useful output.

Examples are illustrative unless explicitly described otherwise. These articles do not publish experimental scores, cost savings, model rankings, or claims of production readiness. Suggestions for measurements are not completed measurements.

The articles are generalized rewrites, not complete experimental reports or copies of operational documents. Internal identifiers, raw records, deployment details, and product-specific routing policies are outside their scope.

## Keeping the collection useful

Use this README as the single article index. Improve an existing article when a new observation fits its question; add an article only for a genuinely different question. Keep facts, interpretations, and untested ideas distinguishable, and preserve meaningful changes through Git history.

There is no required document review, approval state, or publication ladder. Editing guidance for agents is in [AGENTS.md](AGENTS.md).

The aim is to share what is worth studying, trying, and questioning—not to turn every development task into a larger process.
