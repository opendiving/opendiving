# 08 — Cross-cutting concepts

## Authority, authentication and authorization

The API is the authority for persisted state, authentication, validation and
authorization. Authentication establishes the user, session, tool, or other
principal making a request. Authorization then decides whether that principal
may perform the requested operation or access the addressed resource. Clients
may cache, queue and present state, but user-interface restrictions do not
replace server-side ownership, permission or privileged-operation checks.

[Authenticate API principals at the service boundary](adr/product-architecture/authenticate-api-principals-at-service-boundary.md)
and
[Authorize operations and resource access at the service boundary](adr/product-architecture/authorize-operations-and-resource-access-at-service-boundary.md)
record those product-level responsibilities. The detailed current authentication
and API-key behavior remains in the API's
[authentication documentation](https://github.com/opendiving/opendiving-api/blob/main/docs/authentication.md).

## Data portability and recovery

OpenDiving exports logbook data in open formats: [DiveJSON](https://divejson.org)
for structured dive-log interchange, UDDF for compatible dive-log software, and
CSV for tabular use. DiveJSON is the canonical structured OpenDiving logbook
document; [Use DiveJSON for structured logbook portability](adr/interoperability-and-data/use-divejson-for-structured-logbook-portability.md)
defines its portability role.

A complete archive packages those open-format exports with unfinished drafts,
retained original dive-computer files, certification images and account images.
It is the appropriate account-level export/import path, but it does not replace
an operator backup. Backup and restore remains a paired database-and-files
operation, documented in [Backup and restore](../backup-restore.md), not
repeated here.

## Contract evolution

The API is consumed by web and other clients. A breaking wire change
must be visible in review and coordinated with affected clients. The API
repository's contract check and contribution guide are the detailed procedure;
the product architecture decision records the cross-project rule.

## Offline and synchronisation semantics

The existing iOS client supports offline work. The project-wide invariant is
small but important: a local working copy is useful for availability, while the
server remains authoritative. Shared conflict, retry, idempotency and change
ordering semantics need an explicit ADR before they are claimed as a common
cross-client capability. The accepted client-boundary baseline is recorded in
[Define shared boundaries before selecting client technology](adr/engineering-practices/define-shared-boundaries-before-selecting-client-technology.md);
any common offline model or client implementation remains a separate decision.

## Decision records

Use a short MADR when the reason cannot safely live in code and the decision
affects product boundaries, multiple repositories, operators, or compatibility.
Use an owning component's `DECISIONS.md` for local implementation reasoning.
The [ADR index](adr/README.md) explains placement and classification.
