# 104. Partition paths and field IDs

Date: 2026-12-30
Applies to: platform.controlPlane, platform.database, platform.unitRuntime, platform.maintenanceUnit.projection

## Status

Accepted

Amends [44. Minimum technology stack](0044-minimum-technology-stack.md)
Amends [51. Adoption of existing data](0051-adoption-of-existing-data.md)
Amends [65. Unit specification and agent–unit contract](0065-unit-specification-and-agent-unit-contract.md)
Amends [71. Storage layout and file checksums](0071-storage-layout-and-file-checksums.md)
Amends [74. Reading and writing tabular data](0074-reading-and-writing-tabular-data.md)
Amends [89. Narrowed first slice](0089-narrowed-first-slice.md)
Amends [95. Storage access of implementations](0095-storage-access-of-implementations.md)

## Context

[D51](0051-adoption-of-existing-data.md) and [D71](0071-storage-layout-and-file-checksums.md) laid out a dataset's partition segment as one `key=value` level per partition key, so that a key's name was written into every path under it. [D74](0074-reading-and-writing-tabular-data.md) had each dataset assign a field ID to every column and nested field, kept by the catalog and written into every Parquet file, so that the Iceberg projection can evolve a table in place where Iceberg refuses a change. The projection follows the first slice ([D89](0089-narrowed-first-slice.md)), and a file whose IDs cover only some of its fields is read by those IDs, its other fields reading as null, in Iceberg's Java reader.

The platform never reads partition values from the paths it forms: values come from the catalog, partition key columns are in the files ([D44](0044-minimum-technology-stack.md)), and partitions are read through manifests, since staged and superseded files lie under the same prefixes ([D42](0042-catalog-persistence.md), [D51](0051-adoption-of-existing-data.md)). A column is identified by its name, and renaming one is a restatement ([D103](0103-changing-a-datasets-contract.md)).

## Decision

How a dataset's partition segment is formed, and whether datasets assign field IDs.

- **Partition paths hold values only.** The partition segment of a dataset's artifact path holds one level per partition key, holding the key's value, in declared order, such as `<artifact-id>/2026-12-01/eu/`, and is omitted for an unpartitioned dataset. No key's name appears in a path, so renaming a key changes no path. The runtime forms paths ([D95](0095-storage-access-of-implementations.md)), manifests record them, and nothing parses them for values. A layout with `key=value` levels may be added later per dataset, for its new artifacts only, without rewriting older ones, since each artifact has its own prefix.
- **No field IDs.** Datasets assign no field IDs: the catalog keeps none, no file the platform writes carries any, and no commit checks them. The projection reads files that carry no field IDs through a name mapping, as it reads adopted files ([D74](0074-reading-and-writing-tabular-data.md)), and a change Iceberg refuses evolves a projected table only once the files written before it are rewritten. Field IDs, where an encoding can store them, are designed with the projection.
- **Amends.** [D44](0044-minimum-technology-stack.md): managed tabular datasets are stored without field IDs. [D51](0051-adoption-of-existing-data.md) and [D71](0071-storage-layout-and-file-checksums.md): the partition segment holds one value per key. [D95](0095-storage-access-of-implementations.md): the runtime forms a write's path with one value per key. [D65](0065-unit-specification-and-agent-unit-contract.md) and [D74](0074-reading-and-writing-tabular-data.md): outputs carry no field IDs, and files written before a change Iceberg refuses are rewritten before a projected table evolves. [D89](0089-narrowed-first-slice.md): field IDs are not a seam of the first slice.

## Consequences

- A partition key's rename, a migration, rewrites no path by itself, and storage stays browsable by dataset, artifact and partition value.
- Engines that read `key=value` directories cannot take a key's name or value from the platform's paths; they read the platform's data through the platform, or through the Iceberg projection ([D44](0044-minimum-technology-stack.md)).
- A projected table refuses a change of type until the dataset's files are rewritten, which a restatement does ([D103](0103-changing-a-datasets-contract.md)).

## Rejected alternatives

- Hive-style `key=value` levels. A key's rename would leave its old name in every path written before it, and directory scans are not a correct read of a dataset under any layout.
- Random prefixes in place of partition levels. Nothing in the platform's storage needs them, and storage would no longer be browsable by partition.
- Field IDs on some fields only. A reader that finds IDs on some fields reads the others as null.

## Follow-ups

- How null and empty values are rendered in a partition level, and how values are escaped, with the dataset declarations (design agenda).
- Field IDs, where an encoding can store them, with the projection's design.
