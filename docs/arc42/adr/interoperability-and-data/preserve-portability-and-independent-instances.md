# Preserve portability and independent instances as product goals

- **Status:** established
- **Date:** 2026-11-21
- **Scope:** product + API + clients

## Context and problem statement

OpenDiving's value proposition is that a dive history outlives a vendor or
service. Users need to retain original files, export their logbook and operate
an instance they control.

## Decision drivers

- Existing product documentation presents a practical exit path and recoverable
  data as product value.
- Existing self-hosted instances operate without a central project service.

## Decision outcome

Current product behavior retains original files where applicable, documents
backup/restore, provides open-format export and supports independently operable
instances. The proposed quality-goal priorities in the arc42 baseline remain
subject to collaborative agreement.

The structured logbook format used for portability is decided separately in
[Use DiveJSON for structured logbook portability](use-divejson-for-structured-logbook-portability.md).

## Consequences

### Positive

- These existing portability mechanisms provide evidence for discussing
  data-ownership goals.

### Negative / trade-offs

- Supporting an additional portability format requires ongoing compatibility and
  maintenance work.

## Links

- [arc42 quality requirements](../../10-quality-requirements.md)
- [Use DiveJSON for structured logbook portability](use-divejson-for-structured-logbook-portability.md)
- [Backup and restore](../../../backup-restore.md)
- [Product README](../../../../README.md)
