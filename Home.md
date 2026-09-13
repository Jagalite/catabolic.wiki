# Catabolic documentation

<!--
SPDX-FileCopyrightText: 2026 The Catabolic Contributors
SPDX-License-Identifier: MIT
-->


Catabolic gives people and agents a durable media catalog. Queries select state, rules perform explicit processing, and projections publish maintained outputs. Consumer bindings connect those outputs to Plex or Jellyfin; optional Apprise notifications report what happened.

Start with [Installation](Installation), then [Getting Started](Getting-Started). The walkthrough uses a disposable document, so no existing media library is needed.

These pages track the repository's main branch. For the version you installed, run `catabolic docs` or read a topic with `catabolic docs TOPIC`.

```text
Bind sources → scan → identify and tag → select and name
             → preview → apply mappings → sync → verify → export
```

## Start here

| Guide | Contents |
| --- | --- |
| [Programmable Catalog](Programmable-Catalog) | Queries, rules and projections over one durable catalog |
| [Overview](Overview) | What Catabolic does and how to try it |
| [Installation](Installation) | pip, pipx, optional tools and upgrades |
| [Getting Started](Getting-Started) | A runnable disposable first catalog |
| [Recommended Workflow](Recommended-Workflow) | The everyday cataloging and maintenance cycle |
| [FAQ](FAQ) | Common questions and scope |

## Catalog and curate

| Guide | Contents |
| --- | --- |
| [Work Inbox](Work-Inbox) | Outstanding work, evidence and existing owner operations |
| [Media Components](Media-Components) | Embedded and external tracks, compatibility and packaging |
| [Entry Worklog](Entry-Worklog) | Entry status, completion checks and append-only worklogs |
| [Operations](Operations) | Sources, profiles, scans, sync and recovery |
| [Media Model](Media-Model) | Items, identities, file roles and relationships |
| [Tagging](Tagging) | Vocabulary, aliases, hierarchy and provenance |
| [Enrichment](Enrichment) | Probes, hashes, jobs, proposals and refresh |

## Query and automate

| Guide | Contents |
| --- | --- |
| [Source Observations](Source-Observations) | Guarded scanning, exclusions, batches and continuation |
| [Watchers](Watchers) | Observation and query schedules with explicit reactions |
| [Fallback](Fallback) | Ordered queries, compatible packages and failback |
| [HTTP](HTTP) | Authorized catalog queries and content delivery |
| [SQL Queries](SQL-Queries) | Views, joins, grouping, parameters and limits |
| [GraphQL](GraphQL) | Nested queries, variables and pagination |
| [Query Folders](Query-Folders) | Saved selections as generated folders |
| [Automation](Automation) | Agent workflows, JSON, exit codes and retries |
| [Schema Discovery](Schema-Discovery) | Discover installed contracts and offline docs |

## Generate and share

| Guide | Contents |
| --- | --- |
| [Output Consumers](Output-Consumers) | Plex and Jellyfin bindings, durable scans and optional Apprise notifications |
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
| [Trust Policies](Trust-Policies) | Source identity, evidence and owner configuration |
| [Consumer Architecture](Consumer-Architecture) | Publication ownership, adapter decisions and schema 17 migration |
| [Consumer Validation](Consumer-Validation) | Protocol, recovery and installed-package evidence; live-server limits |
| [Programmable Catalog Validation](Programmable-Catalog-Validation) | Executed regression, consumer and scale evidence |
| [Programmable Catalog Review](Programmable-Catalog-Review) | Repository findings and incremental schema 15-16 implementation |
| [Experience Acceptance](Experience-Acceptance) | Next phase: complete workflow and agent acceptance benchmark |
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
- Naming support, scan acceptance and verified indexing are separate evidence.
- Automatic delivery needs an enabled binding; delayed retries need a scheduled or supervised worker.
- Notifications have independent delivery state and do not control media servers.

[Source and issues](https://github.com/Jagalite/catabolic) · [Current CI](https://github.com/Jagalite/catabolic/actions) · [MIT license](https://github.com/Jagalite/catabolic/blob/main/LICENSE)
