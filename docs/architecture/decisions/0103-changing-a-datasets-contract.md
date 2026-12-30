# 103. Changing a dataset's contract

Date: 2026-12-30
Applies to: platform.controlPlane, platform.database

## Status

Accepted

Amends [8. Cache keying](0008-cache-keying.md)
Amends [20. Backfill commits and scheduling](0020-backfill-commits-and-scheduling.md)
Amends [42. Catalog persistence](0042-catalog-persistence.md)
Amends [47. Control-plane structure](0047-control-plane-structure.md)
Amends [64. Agent protocol](0064-agent-protocol.md)
Amends [72. Contracts, probes and drift](0072-contracts-probes-and-drift.md)
Amends [74. Reading and writing tabular data](0074-reading-and-writing-tabular-data.md)
Amended by [106. Refusing commits under an older contract](0106-refusing-commits-under-an-older-contract.md)

## Context

A dataset's partitions may have been written under different contracts, which reads bridge: added nullable columns are filled with nulls, widened types cast up, removed columns dropped ([D74](0074-reading-and-writing-tabular-data.md), [D97](0097-reading-through-open.md)). Each version references one contract ([D42](0042-catalog-persistence.md)). With every contract declared and every change to it deployed ([D101](0101-declared-contracts.md)), the record did not say which changes take effect over the partitions already written and which need them written again, when a changed declaration becomes a version's contract, nor what the producer and its readers do in between.

Where a removed name could be declared again over files that still hold it, or a type change leave older files of another type under the same name, one version would mix columns that only share a name. An atomic restatement already recomputes every partition and commits them as one snapshot ([D20](0020-backfill-commits-and-scheduling.md)). Code that depends on the set or the order of a dataset's columns, such as a count of columns, a check that a column exists or a hash of whole rows, gives other outputs from the same rows once a column is added or moved.

## Decision

Which changes to a dataset's contract take effect in place and which need a restatement, when a change becomes current, what runs are accepted while a restatement is pending, and what a change does to staleness and cache keys.

- **Parts by name.** A part of a contract, such as a column, is identified by its name, which is the name its files hold; datasets assign no field IDs ([D104](0104-partition-paths-and-field-ids.md)). Renaming a part removes it and adds another.
- **In place or restatement.** A change from one declared contract to the next is classified from the format type's contract schema alone ([D72](0072-contracts-probes-and-drift.md)), by the rule `docs/ir/04` states. In place are an addition whose added item has at least one property a loosening may change and holds, in each, the value it loosens to, such as a nullable column or struct field of a table at any depth; a reordering of an array whose order is for display; and a loosening, such as a column, struct field, list element or map value of a table becoming nullable. Every other change needs a restatement: a removal, a rename, a widening or any other change of type, a tightening, an addition that is required and a change to a field that must not change. A restatement is the producer's atomic backfill over every partition ([D20](0020-backfill-commits-and-scheduling.md)), which recomputes them under the new contract. No change of contract is refused; the classification decides only which act makes it.
- **When a change becomes current.** Deploying a changed declaration commits nothing to the catalog. A change becomes current with the dataset's next commit of a run held to it, whose version references the new contract ([D42](0042-catalog-persistence.md)); an in-place change has no version of its own, since the act that makes it, deploying a declaration, reaches every production run at once ([D45](0045-isolation-enforcement-and-role-model.md)). Runs read the current version under their definition's declaration, the deployed one for a production run, bridging older partitions as reads do ([D74](0074-reading-and-writing-tabular-data.md), [D97](0097-reading-through-open.md)).
- **A pending restatement.** After a change that needs a restatement deploys, the dataset's owner starts the producer's restatement as any backfill ([D20](0020-backfill-commits-and-scheduling.md), [D24](0024-dataset-materialization-requests.md)); for an upload-fed dataset, the next upload that replaces every partition plays the restatement's part ([D4](0004-datasets-as-first-class-objects.md)). Until it commits, every production run of the producer, the restatement aside, fails at run start, naming the pending restatement, while development runs, which commit nothing to its production line ([D105](0105-one-kind-of-development-run.md)), go ahead; a run reading the dataset fails at run start only where its definition's declaration of the dataset, the deployed one for a production run, has a part the current version's contract lacks, such as a renamed column's new name or an added required column, and otherwise reads the current version under the ordinary read rules.
- **Commits.** A commit under a changed contract is accepted or refused as [D106](0106-refusing-commits-under-an-older-contract.md) states, a commit whose run was held to a contract declared by an earlier deployment than the current version's being refused. A restatement's final commit re-stages the intervals committed after they were staged ([D20](0020-backfill-commits-and-scheduling.md)).
- **Order in the canonical form.** The canonical form of a contract keeps the declared order of the items of its arrays, so a reordering makes another contract: it is classified as a reordering, misses in cache keys and marks downstream partitions stale as below. Whether a reordering is made in place or is a change to a field that must not change is the contract schema's `order` annotation (`docs/ir/04`).
- **Partition keys.** A partition key is identified by its declared name; any change to a dataset's partition keys, renaming, reordering, adding or removing one, changes its partitioning scheme and is a migration ([D13](0013-partitioning-intervals-and-dataset-ownership.md)).
- **Sources.** External sources have no versions: a change to a source's declaration applies to its next read ([D101](0101-declared-contracts.md)).
- **Staleness.** When a commit's version references a contract other than the previous version's, its outbox marks every partition of every downstream dataset stale ([D42](0042-catalog-persistence.md)). These are marks only: refreshing them is the owner's act ([D24](0024-dataset-materialization-requests.md)).
- **Contracts in cache keys.** The contract hash of each input and each data output of a node, with each output's conversion rules ([D101](0101-declared-contracts.md)), joins both of the node's cache keys, input-addressed and content-addressed ([D8](0008-cache-keying.md)). Contracts stated on the workflow's node are among its semantic fields; those its inputs and bound outputs take from datasets' declarations are added when the run driver completes the keys, outside the compiler's semantic fingerprint ([D47](0047-control-plane-structure.md)).
- **Amends.** [D8](0008-cache-keying.md) and [D47](0047-control-plane-structure.md): cache keys include the contracts of a node's inputs and outputs. [D20](0020-backfill-commits-and-scheduling.md): a change outside the in-place set is made by an atomic restatement, which the producer's other production runs wait for by failing at run start. [D42](0042-catalog-persistence.md): a changed contract becomes a version's contract with the dataset's next commit of a run held to it, which marks downstream partitions stale. [D64](0064-agent-protocol.md): a commit's contract is accepted against its current version's ([D106](0106-refusing-commits-under-an-older-contract.md)). [D74](0074-reading-and-writing-tabular-data.md): column order is part of a tabular contract's identity. [D72](0072-contracts-probes-and-drift.md): additions are bridged as the contract schema's loosenable properties say, and the classification decides which changes are made in place.

## Consequences

- Renaming or dropping a column, or changing its type, recomputes the whole dataset and needs the inputs of every partition. A column is dropped softly by loosening it and no longer producing it, and renamed softly by adding a new nullable column, moving readers to it and dropping the old one softly; history that cannot be recomputed is copied into a new dataset by a workflow of its own, then the producer moves to it.
- Until a restatement commits, the producer's whole workflow fails at run start in production, its other outputs included, and intervals due meanwhile are caught up afterwards; reverting the change before then needs no restatement.
- Undoing an added column or a loosening once committed is itself a change outside the in-place set.
- The catalog's current contract lags the deployed declaration until the producer commits, and never catches up for a producer that does not run again.
- An in-place change makes the producer and every node reading the changed dataset miss for every partition, nodes that never read the changed part included.
- A future format type whose only loosenable property has nothing to do with absence would have its additions classified as in place; type authors design their contract schemas for the rule.

## Rejected alternatives

- Refusing changes outside the in-place set. What an owner's data becomes is the owner's decision.
- A version without data committed when a declaration deploys. Deployment would write to the catalog, while the deployed declaration already reaches every production run.
- Deployment requesting the restatement itself, through the reconciler. It needs a path from deployment to the reconciler and a choice of intervals, and still leaves the producer failing until the restatement completes.
- Leaving downstream partitions current after a change. Code that depends on the set or order of columns would keep outputs that a rerun would change.
- A canonical form that sorts the items of arrays whose order is for display. A reordering would leave the same contract, so it would mark nothing stale, and cache keys would need a second hash to tell it apart.

## Follow-ups

- Which contract a sandbox line's commits take under a draft's contract that no deployment declared, with sandboxes.
- Cache keys that hash only the parts of a contract a node reads.
- An annotation marking which additions a contract schema bridges, for a type whose loosenable properties do not express absence.
