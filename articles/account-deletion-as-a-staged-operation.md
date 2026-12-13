# Account Deletion Is a Staged Operation, Not a Single API Call

[Article index](../README.md)

A successful request to delete an account does not establish that every required deletion and follow-up action has completed. Destructive operations benefit from explicit state and narrow authorization.

## Bind review to execution

An operator can inspect a proposed deletion scope, review relevant ownership and outstanding operations, and authorize a specific plan. Before execution, compare the current scope and relevant state with what was reviewed. If they differ in a material way, require a fresh decision rather than silently extending the old authorization.

Use a durable record of progress so an interrupted operation can be inspected and resumed safely. Record the minimum evidence required for verification without copying credentials or unnecessary personal data into logs.

## Distinguish removal from closure

Identity removal, application-data removal, retention exceptions, backup expiration, restoration controls, external-provider obligations, and user notification may have different completion states. The applicable requirements depend on the service and law. Do not describe an account as fully erased solely because its login identity has disappeared.

## Test the next application start

An installed client can retain a session or cached state after server-side deletion. Test how it behaves when it receives an authoritative deleted-account result, when a request fails temporarily, and when a player explicitly chooses to start a new account.

Do not treat every authentication or network failure as proof of deletion. Keep old-account data isolated from the new identity and make the transition understandable. Verify actual restart and interruption paths in addition to the successful server operation.

## Limits

This is a general engineering pattern, not a determination of legal compliance or a claim that all data can be removed immediately. Specific obligations and retention rules need separate review.

Related: [From Local Fakes to Production: Service Boundaries and Data Ownership](local-to-production-service-boundaries.md).
