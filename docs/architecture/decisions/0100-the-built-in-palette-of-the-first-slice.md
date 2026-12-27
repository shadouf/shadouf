# 100. The built-in palette of the first slice

Date: 2026-12-27
Applies to: platform.unitRuntime

## Status

Accepted

Amends [38. Point-in-time retrieval](0038-point-in-time-retrieval.md)

## Context

[D89](0089-narrowed-first-slice.md) keeps in the first slice the built-in node types its workflows need, [D27](0027-ibis-for-relational-node-definitions.md) implements each by the first of four Ibis tiers that can express it and leaves the tiers to the palette, [D82](0082-stated-memory-classes.md) has each node type state the memory class its author tested, [D83](0083-streamed-boundaries.md) has a node whose result depends on order declare its sort key, and [D46](0046-control-flow-constructs.md) gives column parameters the format `column_selector`. The Ibis spike (#115) ran the candidate node types as Ibis 12.0.0 compiled to SQL on DuckDB 2.0.1, with Parquet files and Arrow streams as inputs, under a limit of 256 MB at 1, 2 and 4 threads, and compiled them for Postgres and Snowflake. Further checks on the same path settled the point-in-time join, the leak through knowledge time, and the behavior of the data-science node types on edge values. Parameters take one type each and cannot hold an infinity or NaN (`docs/ir/03-node-types.md`, `docs/ir/02-yaml-subset.md`), and no expression language over rows is recorded: CEL holds conditions and parameter values that the control plane evaluates ([D41](0041-ir-text-form-round-trip-and-structure.md), [D57](0057-node-type-contract.md)).

## Decision

The first slice publishes three example workflows, one per discipline, and the thirteen node types they use. Every node type is tabular and implemented in tier 1, a portable Ibis expression ([D27](0027-ibis-for-relational-node-definitions.md)). Columns are selected by name: a parameter that names one column has format `column`, one that names several has format `column_selector`, so that patterns and types can be added without changing a node type ([D46](0046-control-flow-constructs.md)). No node type in the palette has a value output, since a value output ends a DuckDB segment ([D63](0063-python-node-sdk.md)).

- **Workflows.** Data engineering: read, cast, deduplicate, filter, join, group aggregate, row checks and table checks, then publish. Data science: read, split, fixed-value fill, derived column and fixed bins, then publish. Machine learning: read events and labels, rolling features, point-in-time join, then publish.

| Node type | Workflow | Forms | Sort key | Memory class |
|---|---|---|---|---|
| cast | DE | strict: a value that cannot be cast fails the node | none | `fixed` |
| deduplicate | DE | exact rows; one row per key, first or latest by the order columns the user gives, with no default | one per key: the user's order columns | `spilling` |
| filter | DE | a column, an operator (`eq`, `ne`, `lt`, `le`, `gt`, `ge`) and a numeric threshold | none | `fixed` |
| join | DE | inner, left, semi, anti | none | `spilling` |
| group aggregate | DE | sum, count, mean, min, max | none | `spilling` |
| row checks | DE | not null, accepted values; the failing rows as output | none | `fixed` |
| table checks | DE | unique, referential; the failing rows as output | none | `spilling` |
| split | DS | a hash of a whole-number key column into a given number of groups, or a cut time | none | `fixed` |
| fixed-value fill | DS | per type, a column selector and one value | none | `fixed` |
| derived column | DS | a column added to, subtracted from, multiplied by or divided by a number or another column | none | `fixed` |
| fixed bins | DS | edges the user gives | none | `fixed` |
| rolling features | MLE | a frame of a number of rows; mean and sample standard deviation | the user's order columns | `spilling` |
| point-in-time join | MLE | the latest feature row at or before each label time | event time, then knowledge time | `spilling` |

- **Ties.** Rows equal in every column of a sort key are the user's to break: the node adds no tie-breaker and reports none, and verification finds a result that depends on them ([D83](0083-streamed-boundaries.md)).
- **Split.** The node returns its input with one more column, named by a parameter whose default is `split_group`. The hash form cleans the key into 0 to 2^31−1, as `((k mod 2^31) + 2^31) mod 2^31`, and gives the group `((cleaned × 2654435761) mod 2^32) mod n`, using only integer arithmetic, so that every engine gives every row the same group. The number of groups `n` is a required parameter. A key of another type is refused when the workflow is checked. The time form gives 1 to a row before the cut and 0 to the others. A NULL key or time gives a NULL group. Training and test rows are taken with filters.
- **Fixed-value fill.** One pair of parameters per type: `integer_columns` with `integer_value`, `number_columns` with `number_value`, `text_columns` with `text_value` and `boolean_columns` with `boolean_value`. In a floating-point column NULL and NaN are both missing; in every other column, NULL.
- **Derived column.** The parameters are the new column's name, the column, the operator and exactly one of a number or another column; both or neither is refused when the workflow is checked.
- **Fixed bins.** A bin holds its lower edge, and the last bin holds both of its edges. A value outside the edges, NaN, an infinity and NULL get a NULL bin. The bin is a number, 0 for the first.
- **Rolling features.** With a knowledge-time column, an optional parameter, each output row carries the latest knowledge time in its frame, so that the point-in-time join never takes a value computed from rows known after the label time.
- **Point-in-time join.** The node orders the feature rows of each entity by the later of their event and knowledge times, keeps on each row the best row so far by event time and then knowledge time, and joins each label as of its time to that row. The feature rows it takes have both times at or before the label time, as [D38](0038-point-in-time-retrieval.md) sets out. The join compiles to an as-of join, which the runtime's DuckDB setting keeps out of a nested loop over a stream ([D86](0086-memory-and-cpu-of-a-unit.md)).
- **Amends.** [D38](0038-point-in-time-retrieval.md): the feature rows that qualify have event and knowledge times at or before the label time.

## Consequences

- Each workflow runs end to end on built-in node types alone, and every node type runs on DuckDB and compiles for Postgres and Snowflake.
- Rows that a split gives no group fall out of both training and test without a count; a row check on the group column shows them.
- On DuckDB, the product of two large integers can wrap without an error, and a division by zero gives an infinity or NaN. Postgres and Snowflake may raise an error there instead.
- The node types that fit what they apply, such as encoding, scaling and filling with a mean, wait for a decision on how a node passes what it learned to the rows it applies to. So do the warnings of [DS 2.8]({workspace}/documentation#5) and [DS 3.1]({workspace}/documentation#5)'s note, which need split semantics (design agenda item 1).

## Rejected alternatives

- The point-in-time join as a stacked window over labels and features. It gives the same answers on the cases checked, but was not measured at scale, while the as-of form passed every check.
- Excluding the label time itself from the point-in-time join. A value known at the label time is not information from after it ([MLE 1.2]({workspace}/documentation#6)).
- An exact rolling form per label, which takes only the rows known by each label's time. It builds a row for every pair of label and feature and exceeded its spill limit of 8 GB at 30 million labels.
- Two outputs from the split, one for training and one for test. They would decide part of split semantics, and a fixed number of outputs does not hold the groups of cross-validation.
- A split by the engine's hash function. The engines compile it to different functions, so a row's group would depend on the engine.
- A count of rows without a group from the split, or of values filled from the fill. A value output ends the DuckDB segment, so the whole output would be stored to compute one number, and the values filled cannot be counted over the output.
- A mapping from column name to fill value, one per type. Its keys are not a column selector, so patterns and types could not be added later without a second way of naming columns.
- A formula written as text in the derived column and the filter. No expression language over rows is recorded; a longer formula takes a chain of nodes or a code node.
- Open outer bins in fixed bins. An edge the user gave would no longer bound its bin, and a value far out of range would look like any other in the outer bin.

## Follow-ups

- Taking back the node types left out of the slice: pivots, a cast that records the values it could not cast, full and cross joins, distinct counts, median, quantiles and mode, custom assertions, lag features and frames over a time range, the sum, minimum, maximum and count over a rolling frame, stratified splits, and text labels for bins.
- A hash of text keys that gives the same value on every engine.
- The node types that fit what they apply, with the decision on how a node passes what it learned.
