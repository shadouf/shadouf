# 72. Contracts, probes and drift

Date: 2026-11-28
Applies to: platform.webApp, platform.controlPlane, platform.database, platform.unitRuntime, platform.maintenanceUnit.probe

## Status

Accepted

Amends [4. Datasets as first-class objects](0004-datasets-as-first-class-objects.md)
Amends [11. Execution modes](0011-execution-modes.md)
Amends [41. IR text form, round-trip and structure](0041-ir-text-form-round-trip-and-structure.md)
Amends [42. Catalog persistence](0042-catalog-persistence.md)
Amends [49. Source probes](0049-source-probes.md)
Amends [62. Source reads and publication](0062-source-reads-and-publication.md)
Amends [64. Agent protocol](0064-agent-protocol.md)
Amends [65. Unit specification and agent–unit contract](0065-unit-specification-and-agent-unit-contract.md)
Amended by [78. Contract origin of node outputs](0078-contract-origin-of-node-outputs.md)
Amended by [96. Describing data and observing contracts](0096-describing-data-and-observing-contracts.md)
Amended by [97. Reading through open](0097-reading-through-open.md)
Amended by [101. Declared contracts](0101-declared-contracts.md)
Amended by [102. Stated contracts of node outputs](0102-stated-contracts-of-node-outputs.md)
Amended by [103. Changing a dataset's contract](0103-changing-a-datasets-contract.md)

## Context

[D42](0042-catalog-persistence.md), [D49](0049-source-probes.md), [D62](0062-source-reads-and-publication.md), [D64](0064-agent-protocol.md) and [D65](0065-unit-specification-and-agent-unit-contract.md) speak of schemas, which describe tables; a dataset of another format type is described by what its type's contract schema allows ([D69](0069-format-types-and-their-implementations.md)), such as the reference genome and sort order of alignments. [D62](0062-source-reads-and-publication.md) records observed schemas, lets a declaration state one, and stops a run whose declared schema differs. Some formats describe themselves, while others, such as CSV or JSON documents, yield only a contract inferred from samples. [D42](0042-catalog-persistence.md) checks contract evolution at publication, yet a change that only affects an owner's own workflows breaks nothing of the platform's. A contract observed without anyone looking at it can mislead every plan built on it. An eager node's output is known only once it runs, so downstream plans cannot be derived before ([D41](0041-ir-text-form-round-trip-and-structure.md)).

## Decision

What describes a dataset in general, how contracts are identified, compared, proposed and reviewed, and what happens when the data and a contract part.

- **Contracts.** A dataset is described by its contract, stated under its format type's contract schema; for tabular data, the contract is its schema. Wherever [D42](0042-catalog-persistence.md), [D49](0049-source-probes.md), [D62](0062-source-reads-and-publication.md), [D64](0064-agent-protocol.md) and [D65](0065-unit-specification-and-agent-unit-contract.md) speak of a dataset's schema, the contract is meant.
- **Canonical form and identity.** Each format type declares the canonical form of its contracts: what belongs to the contract and what is dropped before hashing, such as encodings of no meaning and writers' metadata. A contract is stored once and identified by the hash of its canonical form ([D42](0042-catalog-persistence.md)).
- **Change classification without enforcement.** A format type classifies changes to its contracts declaratively, by kind: additions, widenings, loosenings and reorderings, and removals, narrowings, tightenings and changes to fields that must not change. An addition is bridged by reading older data under the newer contract where the format type's contract schema says so, as for a nullable column of a table ([D103](0103-changing-a-datasets-contract.md)). The classification serves mechanics only: deciding whether a change is made in place or by a restatement ([D103](0103-changing-a-datasets-contract.md)), reading together partitions written under different contracts, storage targets and the projection whose own rules refuse some changes ([D44](0044-minimum-technology-stack.md), [D55](0055-commits-to-table-format-storage-targets.md)), and showing a change's effect on downstream nodes and consumers before deploying. The platform enforces no compatibility rule and no policy of its own, and refuses no change of contract; every dataset's declared contract is enforced on every batch read or written, and by full looks on files no implementation wrote ([D69](0069-format-types-and-their-implementations.md), [D96](0096-describing-data-and-observing-contracts.md), [D101](0101-declared-contracts.md)).
- **Probes.** A probe receives the connector, the bound location and connection, the path template and ignore list, the implementation with its settings and role overrides, the type's contract schema, and the declared contract, in its unit's execution part ([D65](0065-unit-specification-and-agent-unit-contract.md)). It returns the position with how firmly it pins, the observed contract and the report of discovery ([D70](0070-connectors-and-storage-kinds.md)), with bytes from the listing and the format type's other size measures where a quick look obtains them without reading data ([D96](0096-describing-data-and-observing-contracts.md)); otherwise they are unknown ([D34](0034-capacity-and-size.md)).
- **Self-described and inferred.** An observed contract is marked as described by the data itself, such as a file's footer, a header or a database's catalog, or as inferred from samples, with what was sampled.
- **Declared contracts.** Every dataset declares its contract ([D101](0101-declared-contracts.md)). A declared contract that the data no longer matches at run start ([D101](0101-declared-contracts.md)) is caught before anything is read, and the declaration chooses the reaction: holding the runs that read it, the default, until its owner reviews the change, accepting it through a change to the declaration that takes effect once deployed ([D41](0041-ir-text-form-round-trip-and-structure.md), [D45](0045-isolation-enforcement-and-role-model.md)), whereupon the held runs resume; or failing them at once, stating the difference. A value that cannot be converted is found when it is read: the attempt ends, and the reaction decides what follows ([D97](0097-reading-through-open.md)).
- **Review at registration.** The contract a source's first probe observes is proposed to the person registering it, with the report of discovery and a preview: they declare it, adjust it and declare it, or reject it and correct the declaration. Registrations made by programs declare a contract explicitly. A later environment's first probe is compared with the declared contract, and its differences are shown ([D101](0101-declared-contracts.md)).
- **Publishing a new dataset.** Binding a node's output to a new dataset moves the contract the output states into the dataset's declaration, or, for a plan node, writes its derived contract there at the author's act ([D101](0101-declared-contracts.md)).
- **Contracts of eager outputs.** An eager output states its contract, and what its code returns is held to it ([D102](0102-stated-contracts-of-node-outputs.md)).
- **The check when opening.** When the runtime reads a delivered input, it checks each batch against the contract it expected after converting it ([D97](0097-reading-through-open.md)); for data an engine reads in place, it compares the schema the engine resolves with that contract ([D74](0074-reading-and-writing-tabular-data.md)). A difference is handled as the declaration's reaction states. The types it finds come from the contract the platform's files carry and from the stored types through the implementation's storage mapping ([D96](0096-describing-data-and-observing-contracts.md)) and, for data an engine reads itself, through that engine's known reading of those types, so that data the platform wrote never differs from its own contract ([D69](0069-format-types-and-their-implementations.md)).
- **Amends.** [D4](0004-datasets-as-first-class-objects.md): an uploaded dataset has a contract, which its uploader declares ([D101](0101-declared-contracts.md)). [D11](0011-execution-modes.md): which datasets a local backend's runs may publish to depends on their contracts, and is settled when such a backend is taken up ([D101](0101-declared-contracts.md)). [D41](0041-ir-text-form-round-trip-and-structure.md): datasets' declarations state contracts under their format types' contract schemas, checked as the declarations state ([D101](0101-declared-contracts.md)). [D42](0042-catalog-persistence.md): contracts are stored once by the hash of their canonical form, and contract evolution is classified and recorded at publication. [D49](0049-source-probes.md): probes return observed contracts and reports of discovery. [D62](0062-source-reads-and-publication.md): a probe's observed contract is proposed at registration, and a declared contract holds or stops the runs that read data no longer matching it, as its declaration states. [D64](0064-agent-protocol.md): commit requests carry each output's contract. [D65](0065-unit-specification-and-agent-unit-contract.md): each input carries its contract's hash.

## Consequences

- An owner changes a dataset's contract through its declaration as their workflows require; the platform reports the effects and carries out what its own mechanics need ([D103](0103-changing-a-datasets-contract.md)).
- A contract that plans are built on is declared, stated or derived, never taken from data no one reviewed ([D101](0101-declared-contracts.md), [D102](0102-stated-contracts-of-node-outputs.md)).
- Authors see contracts downstream of eager nodes before any run ([D102](0102-stated-contracts-of-node-outputs.md)).
- Contracts of every format type are compared, stored and checked alike.

## Rejected alternatives

- Compatibility rules enforced by the platform at publication. Whether a change is acceptable is a judgment about the owner's own data, which the platform cannot make.
- Policies of compatibility that owners set and the platform enforces. Every dataset's declared contract already protects its consumers, without a second mechanism.
- A reviewed mode beside the declared one. It would differ from a declared contract only in where the confirmed contract is kept, and a confirmed contract belongs in the declaration.

## Follow-ups

- The encoding of canonical contracts and the hash that identifies them, with the format of derivation results, which shares them.
- The syntax of declared contracts and their reactions, with the dataset declarations (design agenda).
