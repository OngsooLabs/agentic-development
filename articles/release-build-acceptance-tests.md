# Why Release Builds Need Their Own Acceptance Tests

[Article index](../README.md)

**A successful development build is evidence about that build, not every artifact produced by the project.**

Conditional compilation, build-specific asset inclusion, stripping, configuration differences, and platform-specific packaging can change what ships. A feature that works in an editor or development build may be absent or behave differently in a release build.

## Test the artifact users will receive

A useful release check starts with the actual release configuration and artifact, not only the editor scene or development executable. Select a small set of critical journeys and verify that the required code, assets, and configuration are present:

- Open representative screens and inspect content that depends on build symbols.
- Exercise a core user journey on the release-configured build.
- Check persistence and restoration after the app is restarted.
- Where commerce is involved, verify the visible result against the authoritative server state.
- Keep platform-specific results separate; a successful test on one platform is not evidence for another.

Conditional compilation deserves special attention. A symbol such as a development-build flag may unintentionally guard production functionality along with diagnostics or test helpers. Review the full scope of the conditional block rather than checking only whether compilation succeeds.

## Separate commerce outcomes

A purchase flow has multiple independent outcomes: store approval, server-side entitlement grant, account ownership, duplicate handling, and recovery after an uncertain response. Refund processing and missed-notification reconciliation are separate paths again.

A client success message does not prove that the authoritative entitlement was granted once to the correct account. A missing response is not necessarily a rejection, so recovery should reconcile the original operation rather than invent a new one.

## Separate engine export from platform release

An engine-generated native project or archive is an input to a platform build, not the finished release artifact. Record its source revision, configuration, and hash. Then resolve native dependencies, compile and archive, sign, export, inspect, and preserve the resulting artifact and symbols before any store upload.

When evaluating another CI provider, identify which steps it can replace and which inputs still have to be produced elsewhere. Compare dependency availability, signing, secret handling, reproducibility, retry behavior, and artifact retention before migrating. A plausible workflow design is not evidence that the replacement pipeline works.

## Compatibility includes gameplay semantics

A multiplayer message format can remain byte-for-byte compatible while its interpretation changes. For example, if an old client considers a level part of progression but a new client considers it practice-only, matching the two may produce incompatible eligibility or start conditions.

Version the relevant gameplay contract as well as the wire layout. Validate matchmaking, invitations, session entry, catalog and progression rules, and the update prompt. Test supported older clients explicitly; don't infer their compatibility from a successful build of the new client.

## External readiness is not an application test

A store submission, a request for review information, a public advertising declaration file, a provider's crawler verification, actual ad availability, a completed viewing event, and authoritative reward settlement are distinct states. An HTTP success response from a website or a provider's test callback does not prove that a user can watch an ad and receive a reward.

When a reviewer asks for information, distinguish missing documentation or test access from an actual product defect. Supply the evidence that answers the request; rebuild only when a change to the artifact is needed. Track provider and store acceptance separately from technical verification.

## Diagnose identity-provider failures across boundaries

An account-deletion flow may require recent authentication, provider token revocation, server acceptance, and eventual deletion. Treat each as an observable step. A successful initial request does not prove that the provider accepted the credential or that the server completed deletion.

If a platform-specific SDK path fails, narrow the failing step using minimally scoped diagnostic events rather than repeatedly changing unrelated settings. Redact sensitive fields and avoid recording credentials or raw tokens. A platform-native alternative may be appropriate when supported by the provider, but verify its actual behavior and preserve the security requirements of the original operation.

Check the native build, real-device provider interaction, server request status, and final authorized deletion separately. A single successful account does not establish correctness for every provider, purchase history, or device.

## Verify toolchain upgrades before publishing

A native dependency installation can succeed while the subsequent archive fails because generated dependency targets use an obsolete platform minimum. Inspect the actual generated project and apply necessary compatible changes after dependency generation. Do not infer compatibility from a package installation or a static configuration check.

Run a non-uploading build first, then verify native compilation, archive, signing, artifact inspection, store processing, and device behavior separately. A fix committed after a failed build is not a successful build. A debug-signed mobile test package is not a store release candidate.

## Test repeated declarations for contradictions

A release page can contain the expected version in the body and an old one in the header. A search for the expected string passes in both the broken and corrected versions.

Identify which fields declare the current version for that page. Require the fields to exist, collect their values, and compare each with the value for that specific route and language. Exclude dates in historical examples. Keep a fixture with one current declaration and one stale declaration to show that the check catches the original failure. After deployment, compare the served page with the build output as a separate check.

## Report evidence by environment

| Evidence | Supports | Does not establish |
| --- | --- | --- |
| Compilation and static checks | The checked source and configuration passed those checks | Device behavior |
| Release artifact inspection | Required code and assets are included in that artifact | Store transaction correctness |
| Device or sandbox journey | The tested platform and environment behaved as observed | Production refunds and all failure cases |
| Server-ledger comparison | The tested grant and ownership matched authoritative state | Every platform or interruption scenario |

Report what was actually tested, the build and environment, and the known gaps. If a platform's live or sandbox transaction was not exercised, mark it as unverified rather than inferring success from shared code.

This is a practical acceptance-testing pattern, not a claim that any particular application is production-ready.

**The release artifact, platform transaction, and server record are separate sources of evidence. Validate each boundary that matters to the user.**
