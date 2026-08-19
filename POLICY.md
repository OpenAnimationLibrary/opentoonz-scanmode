# Scanmode Policy

## Purpose

OpenToonz - Scanmode is an instrumented research and documentation environment for OpenToonz.

Scanmode exists to observe and measure OpenToonz behavior; trace behavior to source; document what is known and unknown; examine OpenToonz history; support systematic source review; identify correctness, integrity, performance, interoperability, roundtripping, usability, portability, simplification, and other opportunities; and automate evidence collection, comparison, validation, and bookkeeping where practical.

Scanmode is not intended for standard production release. Production use is not prohibited.

## Upstream

`opentoonz/opentoonz` is authoritative upstream. `[S000001]`

`master` is the pristine upstream control branch.

`scanmode` is the Scanmode branch and repository default.

Scanmode should remain closely synchronized with upstream `master`.

Scanmode shall not push branches, commits, or pull requests directly to `opentoonz/opentoonz`.

Upstream-worthy changes shall be reproduced cleanly outside Scanmode before upstream submission.

## Provenance

Every Scanmode build, scan, audit, and report should identify the relevant upstream commit and Scanmode commit.

Source claims should identify source path and symbol or range when practical.

Historical provenance is preserved. Earlier records are not rewritten merely because upstream changes.

## Evidence

Use these classifications:

- `S` — sourced
- `O` — observed
- `I` — inferred
- `P` — proposed
- `U` — unverified or insufficiently sourced
- `R` — report or collected finding

A factual assertion requires a source. When adequate sourcing is absent, record the absence and the need for investigation.

Unknown is an acceptable result.

Observation does not establish intent. Correlation does not establish causation. Inference does not become fact through repetition.

## Documentation

Documentation may be extensive. Individual records should remain brief, precise, and unambiguous.

The terse audit answers: what, where, status, evidence, linkage.

Long-form reasoning belongs in supporting documentation or Discussions.

Defined terms should be used consistently.

## Review

The long-term goal is systematic examination of OpenToonz source.

Review seeks correctness, integrity, optimization, simplification, maintainability, interoperability, roundtrip behavior, workflow opportunity, portability, obsolete assumptions, duplication, instrumentation opportunity, and extension opportunity.

Age, churn, runtime frequency, and repetition are signals for investigation, not conclusions.

## Automation

Automate mechanical work whenever practical: upstream comparison, source-change detection, audit coverage, stale-review detection, provenance validation, source-reference validation, runtime counts and timing, historical measurement, and association of observations with source.

Automation may collect and verify evidence. Automation shall not silently promote evidence into conclusions.

## Roundtripping and Boundaries

OpenToonz should normally be able to consume what it produces.

Input support may legitimately exceed output support.

External variation may be accepted and normalized to a canonical internal representation.

Be permissive at intelligible boundaries. Be strict about internal integrity and relationships.

Do not convert normal usage assumptions into validity restrictions without a correctness requirement.

Unusual but valid usage may justify assistance or warning; it does not automatically justify prohibition.

## Diagnostics and Privacy

Scanmode recording is diagnostic instrumentation, not permission for telemetry.

Recorded data is not transmitted merely because it exists.

Diagnostic collection should be explicit and reviewable. Sensitive information should be minimized or redacted where practical.

Integrity protections shall not be silently weakened by learned user behavior.

## Records and Numbering

GitHub Issue, Pull Request, and Discussion numbers are locations, not canonical Scanmode identifiers.

Canonical Scanmode identifiers are maintained independently and shall not be casually reused or renumbered.

## Calibration

Before acting in Scanmode, ask:

1. Does this preserve upstream as the control specimen?
2. Is the claim sourced, observed, inferred, proposed, or explicitly unknown?
3. Does the action improve observation, documentation, investigation, or measurement?
4. Can the mechanical portion be automated without automating the conclusion?
5. Does this preserve provenance?
6. Does this avoid unnecessary exposure of user data?
7. If this belongs upstream, is it being reproduced cleanly outside Scanmode?
8. Does this create knowledge or merely create noise?

When uncertain, preserve evidence and state the uncertainty.
