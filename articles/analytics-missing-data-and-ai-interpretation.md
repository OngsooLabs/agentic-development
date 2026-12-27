# Missing Analytics Data Is Not Zero

[Article index](../README.md)

When an AI assistant interprets operational metrics, the most important input may be the status of the measurement rather than the number itself.

## Keep availability separate from value

A missing report can mean a source was unsupported, credentials failed, the provider has not finished aggregating data, or the collection process did not run. None of those establishes that the measured event occurred zero times.

An illustrative metric record can include the product, platform, metric definition, observation date, value, collection status, and observation timestamp. Preserve a true observed zero only when the collection and the relevant measurement are valid. Avoid treating a product that has not launched as a product that failed to attract users.

## Make aggregation reproducible

Use code to normalize records, deduplicate retries, and calculate totals and denominators. Keep original source reports or sufficient provenance to audit transformations. Repeated collection of the same observation should update the intended record rather than create a second count. Late-arriving data may require a revision.

Do not add platform-specific active-user counts or revenue fields without checking their definitions, overlap, currency, and reporting period. A report with a partial failure can still contain useful data, but its conclusions must be scoped to the available sources.

## Check who can emit the numerator

A cooperative match can produce one start from the host and one finish from every participant. Every finish may describe a real player, yet dividing those finishes by match starts gives a misleading completion rate. Decide whether the question concerns matches or participants. For match counts, use one reporter or deduplicate by match identity. For participant counts, collect a matching start for each participant.

Also test a saved attempt that was prepared but never started. Resume it, close it, and resume again. Look for a terminal event without a start and for duplicate starts. A local flag can show that the application attempted to send an event. Confirm arrival separately in the collected data.

Mark the instrumentation change by build and isolate automated device traffic. A shift at that boundary can reflect the new counting rule even if player behavior stays the same.

## Give AI a bounded role

Provide the assistant with metric definitions, collection coverage, release metadata, and calculation outputs. Ask it to identify anomalies, formulate hypotheses, and explain what is missing. Do not ask it to invent missing rows or calculate business performance from incomplete data as if coverage were complete.

A possible architecture separates collection, canonical storage, analytical exports, and interpretation. Start with a small reproducible local workflow before adding scheduled cloud execution. This is a design option, not a claim that any particular deployment has been validated.

## Limits

Automated aggregation cannot repair missing permissions or unreliable provider data by itself. AI interpretation does not establish causation, and a small sample does not establish product viability.

Related: [What to Validate After a Game Soft Launch](soft-launch-validation.md).
