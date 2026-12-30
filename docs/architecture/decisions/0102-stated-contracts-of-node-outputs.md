# 102. Stated contracts of node outputs

Date: 2026-12-30
Applies to: platform.webApp, platform.controlPlane, platform.unitRuntime, platform.derivationUnit

## Status

Accepted

Amends [41. IR text form, round-trip and structure](0041-ir-text-form-round-trip-and-structure.md)
Amends [47. Control-plane structure](0047-control-plane-structure.md)
Amends [50. Development mode](0050-development-mode.md)
Amends [57. Node-type contract](0057-node-type-contract.md)
Amends [59. Column lineage](0059-column-lineage.md)
Amends [64. Agent protocol](0064-agent-protocol.md)
Amends [65. Unit specification and agent–unit contract](0065-unit-specification-and-agent-unit-contract.md)
Amends [66. Python node interface](0066-python-node-interface.md)
Amends [69. Format types and their implementations](0069-format-types-and-their-implementations.md)
Amends [72. Contracts, probes and drift](0072-contracts-probes-and-drift.md)
Amends [74. Reading and writing tabular data](0074-reading-and-writing-tabular-data.md)
Amends [78. Contract origin of node outputs](0078-contract-origin-of-node-outputs.md)
Amends [88. Testing node types](0088-testing-node-types.md)
Amends [96. Describing data and observing contracts](0096-describing-data-and-observing-contracts.md)

## Context

[D78](0078-contract-origin-of-node-outputs.md) gave each output's contract an origin: derived for plan nodes, stated where a contract is stated before the run, and observed otherwise, known once the node runs. An eager node's output was therefore planned with the contract a previous run had observed, expected until the node ran again, and downstream plans were derived again where it differed ([D72](0072-contracts-probes-and-drift.md)); its contract could also be declared by a port type of its node type ([D41](0041-ir-text-form-round-trip-and-structure.md)). Its follow-ups left open where and how an output's contract is stated, by its node type, its code or a declaration ([D57](0057-node-type-contract.md), [D66](0066-python-node-interface.md), [D78](0078-contract-origin-of-node-outputs.md)).

What an eager node returns depends on its code, which is opaque, and on the data it is given in the workflow it is used in; the same node type returns other columns in another workflow. A contract inferred from a sample would rest plans on what one sample happened to hold. With every dataset declared ([D101](0101-declared-contracts.md)), an eager output bound to a dataset already has its contract in the dataset's declaration.

## Decision

Where the contract of a node's output comes from, what node types declare, how an eager output states its contract and is held to it, and what happens to a definition whose contracts are missing.

- **Origins.** The contract of each data output is **derived**, for a plan node, from its plan, or **stated**, for every other node ([D78](0078-contract-origin-of-node-outputs.md)). No output's contract is observed from its data. Value outputs are unaffected ([D57](0057-node-type-contract.md)).
- **Node types declare types, never contracts.** A node type, or a code node's file, declares the format type of each data output and the type of each value output. A port type carries no contract; what a node needs from an input is expressed by parameters of the formats `column` and `column_selector`, checked against the input's contract ([D57](0057-node-type-contract.md)). Inputs are never declared: each edge carries its upstream's declared, derived or stated contract.
- **Contracts per use.** An eager data output states its full contract per use: on the workflow's node where the output is bound to no dataset, and in the dataset's declaration where it is bound to one, its only copy ([D101](0101-declared-contracts.md)). An output that passes an input's contract on unchanged states that contract; an output that states nothing has no contract, since no contract is assumed. A statement may carry conversion rules beside its columns, as a declaration does ([D101](0101-declared-contracts.md)). The workflow holds the node's wiring, its parameter values and the contracts its eager outputs bound to no dataset state.
- **Binding and unbinding.** Binding an output to a dataset moves its statement into the dataset's declaration, or, for a dataset already declared, removes it ([D101](0101-declared-contracts.md)). Unbinding an output leaves the dataset's declaration in place and starts the output's statement from a copy of its contract, without the properties its contract schema marks `canonical: false`, such as descriptions, and without the partition key columns the writers added when it was bound; the two are two things described, not two copies of one.
- **Unique keys.** Every contract the compiler reads, declared or stated, has unique keys in each array its contract schema keys, which the compiler checks, since a JSON Schema validator ignores the annotation ([D72](0072-contracts-probes-and-drift.md)).
- **Holding what eager code returns.** The unit specification carries each output's contract by hash, the stated one or the dataset's declared one, with the conversion rules of either ([D65](0065-unit-specification-and-agent-unit-contract.md)). Every batch eager code returns is held to that contract by the rule for writes ([D101](0101-declared-contracts.md)): once its physical variants are cast to the types the format type lists ([D74](0074-reading-and-writing-tabular-data.md)), the type's code, which the runtime calls on each batch, converts and checks it: types are strict, without widening, unless a conversion rule converts them, and a pandas index other than a range arrives as a column ([D80](0080-forms-of-node-code.md)), which is a difference unless the contract has it. Files node code returns in an item form are looked at in full by their implementation ([D96](0096-describing-data-and-observing-contracts.md)), and the type's code judges the contract observed against the stated one. A difference ends the attempt with an error naming the part.
- **Outputs that depend on data.** An eager step whose output columns depend on the data it reads, such as the columns a selection keeps, and so cannot be stated before the run, is written as a value output feeding an output-shaping parameter of a plan node, which any parameter's expression may reference ([D41](0041-ir-text-form-round-trip-and-structure.md), [D57](0057-node-type-contract.md)).
- **Unplannable definitions.** A node cannot be planned when a contract it needs is missing or invalid: an eager data output bound to no dataset that states no valid contract, an eager output bound to a dataset that declares none, a plan output bound to a dataset that declares none, whether compiling or only a run can derive its contract ([D101](0101-declared-contracts.md)), and every plan node downstream of one. Each is an error of the definition, reported by the compiler when the node is edited ([D57](0057-node-type-contract.md)); a draft is saved with it, and a commit holding it deploys as any commit does ([D45](0045-isolation-enforcement-and-role-model.md)). Every run of a definition holding such an error, production and development alike, fails at planning, listing the errors, and runs nothing: no task runs are created.
- **Amends.** [D41](0041-ir-text-form-round-trip-and-structure.md): an output's contract is derived or stated, a port type carries no contract, and nothing is pending. [D47](0047-control-plane-structure.md): the compiler checks the contracts it reads and reports the nodes that cannot be planned. [D50](0050-development-mode.md): a development run of a definition that cannot be planned fails at planning. [D57](0057-node-type-contract.md): a code node's file declares the types of its outputs, and the workflow holds the contracts of eager outputs bound to no dataset. [D59](0059-column-lineage.md): lineage declarations are checked in the run only for outputs whose contracts are derived in the run. [D64](0064-agent-protocol.md): a commit's contract is checked against the contract the unit specification carries for the output. [D65](0065-unit-specification-and-agent-unit-contract.md): each output carries its contract by hash and its conversion rules. [D66](0066-python-node-interface.md) and [D78](0078-contract-origin-of-node-outputs.md): eager outputs state their contracts per use. [D69](0069-format-types-and-their-implementations.md): an item form that node code returns is read under its output's contract. [D72](0072-contracts-probes-and-drift.md): eager outputs are held to their stated contracts, never planned with an observed one. [D74](0074-reading-and-writing-tabular-data.md): a stated contract may say that a column holds no nulls. [D88](0088-testing-node-types.md): test datasets are generated from the input contracts each test case states. [D96](0096-describing-data-and-observing-contracts.md): files node code returns are judged against their output's contract.

## Consequences

- Downstream plans are derived before any run, from contracts that every edge carries, except below a plan whose output is shaped by run-time values; the canvas shows exact contracts downstream of eager nodes.
- Changing what an eager node bound to a dataset writes needs `dataset.manage` and a deployment ([D45](0045-isolation-enforcement-and-role-model.md)); an unbound output's statement is its workflow's author's.
- Eager code whose output columns depend on its data is rewritten as a value output feeding a plan.
- A node over another format type whose contract depends on data or on run-time values has no path until plans over other types or a more dynamic way of publishing are designed ([D78](0078-contract-origin-of-node-outputs.md)).

## Rejected alternatives

- Contracts declared by node types or code. A contract depends on the data in the workflow a node is used in, not on the node.
- An output that states nothing passing its input's contract on by default. What such an output means would depend on another property.
- Planning eager outputs with the contract a previous run observed. Plans would rest on data no one reviewed, and change when it did.

## Follow-ups

- The syntax of statements on the workflow's node, with the workflow documents (design agenda).
- A way of writing a statement as changes to an input's contract, resolved by the writers into the full contract stored.
- Runs that mark unplannable nodes failed without running them, skip their downstream and run the rest, which needs failed task runs without attempts.
