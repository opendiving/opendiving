# 01 — Introduction and goals

## Purpose and scope

OpenDiving is a self-hostable dive log whose central promise is that a diver's
history remains portable: original dive-computer files are retained, data can
be exported in open formats, and the whole stack can be operated independently.
The product repository is the project front door, install bundle, operator
documentation and release coordinator. The API, web application and iOS app
are separate components of that product.

This document defines the shared architectural discussion space. It does not
select a replacement client framework or supersede the existing SwiftUI,
Next.js, or FastAPI implementations.

## Stakeholders

| Stakeholder | Interest |
| --- | --- |
| Divers | Trustworthy logbook access, useful clients, offline resilience and portable data. |
| Self-hosters | A comprehensible, secure, recoverable deployment with predictable upgrades. |
| Maintainers and contributors | Clear boundaries, reviewable decisions and changes that do not silently break another client. |
| Client implementers | A stable, documented server contract and reusable domain/synchronisation concepts where appropriate. |
| Instance operators | Control over their instance, its users, data, configuration and backups. |

## Proposed quality goals

These are proposed product qualities for collaborative discussion and
prioritization. They are targets for future decisions, not a claim that every
current client or feature already fulfils them. Their ordering is a starting
point for discussion, not a claim that trade-offs never occur.

1. **Usability** — everyday diving workflows are understandable, accessible
   and efficient on the device a person chooses to use.
2. **Ownership** — divers and operators retain control over their data,
   original files, backups and the instance they run.
3. **Reliability** — logbook data and changes remain correct, recoverable and
   safely handled when connectivity, devices or services fail.
4. **Interoperability** — clients, dive computers and file formats can exchange
   useful data through explicit, compatible boundaries.
5. **Platform portability** — people can access the logbook through appropriate
   supported client platforms without platform choice trapping their data or
   prescribing one cross-platform technology. This is distinct from data
   portability, which concerns export, import, retained original files and
   independently operated instances.
6. **Maintainability** — contributors can understand boundaries, evaluate
   trade-offs and evolve the product without avoidable duplication or surprise
   breakage.

The quality goals are the criteria for architecture and technology decisions.
Technologies should be assessed by how well they advance these goals
and by the trade-offs they introduce; none is a goal or product decision by
itself.

## Key functional expectations

- Record, import, inspect and export dives and associated files.
- Operate one self-hosted instance without depending on a project-operated
  cloud.
- Serve multiple clients through the API, including external clients.
- Support sharing and collaboration without requiring every person to use the
  same instance.
