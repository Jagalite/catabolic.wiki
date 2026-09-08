# Catabolic documentation

<!--
SPDX-FileCopyrightText: 2026 The Catabolic Contributors
SPDX-License-Identifier: MIT
-->


Catabolic catalogs media across source locations in SQLite and builds organized symlink or hardlink folders. People and agents supply identities and curation; the CLI supplies inventory, queries, naming and recoverable operations.

Start with [Installation](Installation), then [Getting Started](Getting-Started). The walkthrough uses a disposable document, so no existing media library is needed.

These pages track the repository's main branch. For the version you installed, run `catabolic docs` or read a topic with `catabolic docs TOPIC`.

```text
Bind sources → scan → identify and tag → select and name
             → preview → apply mappings → sync → verify → export
```

## Start here

| Guide | Contents |
| --- | --- |
| [Overview](Overview) | What Catabolic does and how to try it |
| [Installation](Installation) | pip, pipx, optional tools and upgrades |
| [Getting Started](Getting-Started) | A runnable disposable first catalog |
| [Recommended Workflow](Recommended-Workflow) | The everyday cataloging and maintenance cycle |
| [FAQ](FAQ) | Common questions and scope |

## Catalog and curate

| Guide | Contents |
| --- | --- |
| [Entry Worklog](Entry-Worklog) | Entry status, completion checks and append-only worklogs |
| [Operations](Operations) | Sources, profiles, scans, sync and recovery |
| [Media Model](Media-Model) | Items, identities, file roles and relationships |
| [Tagging](Tagging) | Vocabulary, aliases, hierarchy and provenance |
| [Enrichment](Enrichment) | Probes, hashes, jobs, proposals and refresh |

## Query and automate

| Guide | Contents |
| --- | --- |
| [SQL Queries](SQL-Queries) | Views, joins, grouping, parameters and limits |
| [GraphQL](GraphQL) | Nested queries, variables and pagination |
| [Query Folders](Query-Folders) | Saved selections as generated folders |
| [Automation](Automation) | Agent workflows, JSON, exit codes and retries |
| [Schema Discovery](Schema-Discovery) | Discover installed contracts and offline docs |

## Generate and share

| Guide | Contents |
| --- | --- |
| [Automatic Catalog Updates](Automatic-Catalog-Updates) | Durable completion-triggered catalog link updates |
| [Network Processors](Network-Processors) | HTTP adapters, worker leases and measured estimates |
| [Rendition Workflows](Rendition-Workflows) | Publish rendition libraries and import external results |
| [Processing Rules](Processing-Rules) | Retroactive rendering rules and storage estimates |
| [Generated Media](Generated-Media) | Recipes, saved outputs and recovery |
| [Output Layouts](Output-Layouts) | Custom templates and naming rules |
| [Native Layout](Native-Layout) | Catabolic's versioned all-media naming |
| [Application Compatibility](Application-Compatibility) | 20 targets, exports and imports |
| [Hardlinks](Hardlinks) | Filesystem limits and retained data |
| [Manifests](Manifests) | JSON metadata snapshots and safe publication |
| [Open Catalog](Open-Catalog) | Typed interchange and version compatibility |

## Operate and contribute

| Guide | Contents |
| --- | --- |
| [Maintenance](Maintenance) | On-demand upkeep and backlog statistics |
| [Database Migrations](Database-Migrations) | Backups, rehearsal and schema upgrades |
| [Troubleshooting](Troubleshooting) | Diagnose blockers and consumer paths |
| [Performance](Performance) | Measured workloads and scaling boundaries |
| [Architecture](Architecture) | Application and database ownership boundaries |
| [Processing Architecture Review](Processing-Architecture-Review) | Source comparisons and proposed processing integrations |
| [Development](Development) | Setup, tests and documentation publishing |
| [Release Testing](Release-Testing) | Package, storage and consumer acceptance |
| [Roadmap](Roadmap) | Recorded plans and implementation milestones |

## Important distinctions

- Inventory is recorded evidence; queries do not inspect drives.
- Identification is independent of output placement.
- Layout application changes desired mappings; sync changes links.
- A manifest is a catalog snapshot, not a full database backup.
- Naming support and successful application scans are separate evidence.

[Source and issues](https://github.com/Jagalite/catabolic) · [Current CI](https://github.com/Jagalite/catabolic/actions) · [MIT license](https://github.com/Jagalite/catabolic/blob/main/LICENSE)
