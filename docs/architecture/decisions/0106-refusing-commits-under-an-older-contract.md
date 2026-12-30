# 106. Refusing commits under an older contract

Date: 2026-12-30
Applies to: platform.controlPlane, platform.database

## Status

Accepted

Amends [64. Agent protocol](0064-agent-protocol.md)
Amends [103. Changing a dataset's contract](0103-changing-a-datasets-contract.md)

## Context

[D103](0103-changing-a-datasets-contract.md) accepted a commit whose run was held to a contract other than the current version's where either contract reaches the other by in-place changes, so that runs in flight across an in-place change could still commit. Write leases are taken when a unit is admitted ([D43](0043-scheduling-and-capacity.md)), so a run that started before a change may have its publishing unit admitted, and commit, after the change's restatement has committed. Where the change made a nullable part required, the newer contract reaches the older one by a loosening: the commit was accepted and its version took the newer contract, which says the part holds no nulls, while the late partitions may hold them. Where the change removed a nullable part, the late partitions' files still hold it, and declaring it again would mix columns that only share a name ([D103](0103-changing-a-datasets-contract.md)). A part removed by a restatement and then declared again gives the late run's contract the same hash as the current version's.

Each data snapshot records the definition version that produced it ([D20](0020-backfill-commits-and-scheduling.md)), and the platform records the version of the definitions it deploys ([D45](0045-isolation-enforcement-and-role-model.md)), so the deployment that declared each contract is known.

## Decision

Which commits to a dataset are accepted once its declared contract has changed.

- **Commits under a changed contract.** A commit is accepted where the contract its run was held to is the current version's, declared by the same deployment, or where the run's contract was declared by a later deployment and the current version's contract equals it or reaches it by in-place changes ([D103](0103-changing-a-datasets-contract.md)), the run's then becoming the version's contract. A commit whose run was held to a contract declared by an earlier deployment than the current version's is refused. Otherwise only a commit that replaces every partition is accepted, its version taking the new contract, as a restatement's final commit does ([D20](0020-backfill-commits-and-scheduling.md)).
- **Which deployment declared a contract.** The deployment that declared the contract of a run, or of a version through the run that committed it, is the latest deployment, up to the one whose definitions that run used, that changed the dataset's declared contract; a deployment that changed nothing about it does not count. A contract declared again counts as declared by the deployment that declared it again, even when it equals an earlier one. Conversion rules do not count: a change to them alone leaves unchanged which deployment declared the contract.
- **A refused commit.** A retry under the same definition is refused again, so the intervals the run would have written are left to a later run.
- **Amends.** [D103](0103-changing-a-datasets-contract.md): commits under a changed contract are accepted or refused by the rule above. [D64](0064-agent-protocol.md): a commit's contract is accepted or refused against the current version's by the rule above.

## Consequences

- Every partition of a version holds data that reads under the version's contract: no commit under an older contract lands after a restatement, and a part removed and declared again never shows a late run's old values.
- A run still in flight once a change to its output dataset's contract has become current fails at commit, an added nullable column, a loosening, a reordering and a revert included. So does a commit held for a quality gate or an approval and completed after such a change, and an atomic restatement whose final commit comes after one: it is refused as a whole, and is started again.
- A run that commits before a change becomes current is unaffected, since the current version's contract is still the one it was held to; a restatement's final commit re-stages its interval ([D20](0020-backfill-commits-and-scheduling.md)).

## Rejected alternatives

- Accepting a commit where either contract reaches the other by in-place changes. Where only the newer reaches the older, as for a part removed or made required, the version's contract no longer describes the data committed under the older one.
- Accepting a commit where the earlier deployment's contract reaches the later one in place, with no other condition. A part removed by a restatement and declared again gives a late run's contract the current version's hash, so its old values would be accepted beside the restated partitions' nulls.
- Comparing every deployment, rather than those that changed the dataset's contract. A run would be refused after a change that did not touch its dataset.

## Follow-ups

- How commits that no run of a deployed definition makes, such as uploads, accepted versions and adoption baselines, are compared under the rule.
- Accepting commits under an older contract whose data reads under the version's contract: where the earlier deployment's contract reaches the later one in place and no restatement of a later deployment has committed.
