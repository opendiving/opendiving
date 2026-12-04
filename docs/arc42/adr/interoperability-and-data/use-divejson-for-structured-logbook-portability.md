# Use DiveJSON for structured logbook portability

- **Status:** established
- **Date:** 2026-11-21
- **Scope:** product + API + clients and tools

## Context and problem statement

OpenDiving promises that a diver can take their logbook data out in open
formats and bring it back or move it to compatible software. A structured
format is needed to represent a complete dive logbook more faithfully than a
spreadsheet export, while avoiding an OpenDiving-only JSON schema as the
portability boundary.

The API currently exports and imports [DiveJSON](https://divejson.org), an open
dive-log interchange format. It also offers UDDF and CSV exports for their
respective interoperability and tabular-use cases. A complete ZIP archive adds
those exports to OpenDiving-specific recovery material such as drafts, retained
original dive-computer files and stored images.

## Decision drivers

- The existing export supports a structured, documented and non-proprietary
  logbook format.
- Clients and tools currently have one primary structured interchange format.
- Existing archive export retains original dive-computer files where applicable.
- Current documentation distinguishes account transfer from an operator backup
  of the instance database and file store.

## Decision outcome

The API currently uses DiveJSON as OpenDiving's primary structured format for
logbook export and import. It produces a standalone `.divejson` document and
includes the same document as `logbook.divejson` in its complete ZIP archive.

UDDF and CSV remain supported complementary exports; neither is replaced by
this decision. The complete archive is an account-level portability and
recovery artifact, not the DiveJSON format itself and not a substitute for the
documented database-and-files operator backup procedure.

## Consequences

### Positive

- Divers and compatible tools have a documented structured interchange format.
- The primary logbook document can be transferred independently of the
  OpenDiving user interface or deployment.
- The complete archive can retain original files and other account material
  without turning those binary assets into undocumented JSON fields.

### Negative / trade-offs

- Features with no DiveJSON representation, such as unfinished drafts or
  account images, require the complete archive when they must travel.
- Export compatibility changes are tied to the DiveJSON version supported by
  the API.
- Database-and-files backups remain the documented route for complete instance
  recovery.

## Links

- [DiveJSON](https://divejson.org)
- [arc42 cross-cutting concepts](../../08-cross-cutting-concepts.md)
- [Preserve portability and independent instances](preserve-portability-and-independent-instances.md)
- [Product export and import overview](../../../../README.md#full-export)
- [Backup and restore](../../../backup-restore.md)