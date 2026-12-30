# 105. One kind of development run

Date: 2026-12-30
Applies to: platform.webApp, platform.controlPlane, platform.database, platform.sessionUnit

## Status

Accepted

Amends [33. Automatic fusion](0033-automatic-fusion.md)
Amends [43. Scheduling and capacity](0043-scheduling-and-capacity.md)
Amends [45. Isolation enforcement and role model](0045-isolation-enforcement-and-role-model.md)
Amends [47. Control-plane structure](0047-control-plane-structure.md)
Amends [50. Development mode](0050-development-mode.md)
Amends [58. Behavior follows properties](0058-behavior-follows-properties.md)
Amends [73. Intermediate artifacts between units](0073-intermediate-artifacts-between-units.md)
Amends [89. Narrowed first slice](0089-narrowed-first-slice.md)

## Context

[D50](0050-development-mode.md) had two kinds of development run: a sample run, on a sample of its inputs, which writes only run-scoped artifacts, and a full-scale development run, on full inputs, which commits to a sandbox, a line of each dataset it writes. The kinds differ in the size of the data they read, in where their outputs go, and in defaults keyed by kind: fusion and intermediates, sessions, the scheduling class and the comparison with production. The defaults depend on other properties than the kind, the comparison on unsampled inputs and the class on where a run was started, and independent properties are not exclusive modes ([D36](0036-data-engineering-practice-first-reproducibility-by-choice.md)).

Sandboxes bring lines, forking and rebasing, gates and retention on sandbox lines, scopes and the comparison with production, much of which concerns how a sandbox's results reach production. [D50](0050-development-mode.md) also let production reuse the outputs of full-scale development runs, so that a change checked in a sandbox was served from it once deployed. Contracts and other governed properties are then settled on production's lines alone only where nothing a development run wrote reaches them.

## Decision

How many kinds of development run there are, what they write, how development and production reuse each other's outputs, and which scheduling class a development run takes.

- **One development run.** A development run has one kind. It runs its definition as a production run does, fusion and intermediates included, with no defaults of its own for them; inspection inside fused units, by per-node statistics, traced samples and regeneration on demand, serves every run ([CORE 6.6]({workspace}/documentation#3)). It reads what a production run of its interval would read, or a sample where its run record holds a sample specification ([D50](0050-development-mode.md)). It writes run-scoped artifacts, or, on full inputs, commits to a sandbox ([D50](0050-development-mode.md)). Started from the canvas, it runs in a session unit where the unit fits ([D50](0050-development-mode.md)). A preview is a canvas action that starts a development run of the node being edited.
- **Reuse.** Development runs reuse production's outputs, cached and published, within the project, through the eligibility filter and bounded by their principal's clearance ([D9](0009-cache-scope.md), [D50](0050-development-mode.md)). Production never reuses an output of a development run: a production cache lookup never matches one, so only artifacts written by production runs reach production's lines. A change checked in a development run is computed again after it deploys.
- **Scheduling class by origin.** A development run started from the canvas, previews included, uses the interactive class; other development runs, started by CI or the API, use the best-effort class ([D43](0043-scheduling-and-capacity.md)).
- **Contracts.** A development run reads under, and holds its outputs to, the contracts of its definition with their conversion rules, a draft's or an undeployed commit's where it changes them, as a production run does with deployed ones, and fails on a difference as a production run does ([D101](0101-declared-contracts.md), [D102](0102-stated-contracts-of-node-outputs.md)); it reports the differences from the deployed contracts and the consumers a deployment would break. None of its outputs reaches production.
- **What stays.** Development bindings and suppressed side effects, reads bounded by clearance, deployed governed fields other than contracts and their conversion rules, simulated approvals, who may start a development run, its cost and its provenance are as [D50](0050-development-mode.md) sets out.
- **Amends.** [D33](0033-automatic-fusion.md): a development run fuses and keeps intermediates as a production run does. [D43](0043-scheduling-and-capacity.md): development runs started from the canvas are interactive. [D45](0045-isolation-enforcement-and-role-model.md): development runs of drafts are of one kind. [D47](0047-control-plane-structure.md): production never reuses a development run's outputs. [D50](0050-development-mode.md): one kind of development run, with an optional sample specification, reading and holding its outputs under its definition's contracts, and production never reuses its outputs. [D58](0058-behavior-follows-properties.md): a draft's contracts and conversion rules are not governed protection that only rises. [D73](0073-intermediate-artifacts-between-units.md): an intermediate kept for inspection follows its run's retention. [D89](0089-narrowed-first-slice.md): sandboxes and the comparison with production follow the first slice.

## Consequences

- A development run differs from a production run in its definition's origin, its bindings, its sample and where its outputs go, not in how it runs.
- A restatement or backfill checked in development is computed again in production after deployment, and production reuses no gate verdict reached on a development output.
- Teams need no setting to keep production data computed on production infrastructure: it always is.
- An expensive output computed in development reaches production only by being computed there.

## Rejected alternatives

- Two kinds of development run. The defaults keyed by kind depend on other properties, and the only structural difference, where outputs go, follows from whether a run commits to a sandbox.
- Production reusing development outputs, with a Maintainer's restriction. Contracts and other properties of production's lines could not be settled in production alone, and only the cost of computing again would be saved.
- Neither reusing the other's outputs. Every development run would recompute unchanged upstream outputs production already holds, and production would gain no protection from it.

## Follow-ups

- An explicit promotion of an expensive development output into production, as an act of its own and never a cache hit.
