# OpenDiving architecture and collaboration

This directory is the shared architectural view of OpenDiving. It uses the
[arc42](https://arc42.org/) structure so that a contributor can find the
project-wide concerns before deciding which component to change.

It is a collaboration aid, not a replacement for the documentation that
already serves a more specific audience:

- The root [README](../../README.md) is the product and self-hosting entry
  point.
- The existing operator guides in [`docs/`](../) remain the source for
  installation, configuration, backup, upgrades and API access.
- Each component currently keeps implementation-specific reasoning in its own
  decision register: [API decisions](https://github.com/opendiving/opendiving-api/blob/main/DECISIONS.md),
  [web decisions](https://github.com/opendiving/opendiving-web/blob/main/DECISIONS.md),
  and [iOS decisions](https://github.com/opendiving/opendiving-ios/blob/main/DECISIONS.md).
   An owning repository may separately propose and agree to adopt a local ADR
   collection and a migration strategy for those existing records.

## How to use this documentation

1. Start with the scope and quality goals in
   [01 — Introduction and goals](01-introduction-and-goals.md).
2. Use [03 — Context and scope](03-context-and-scope.md) and
   [05 — Building-block view](05-building-block-view.md) to identify the
   component or boundary involved.
3. Read [09 — Architecture decisions](09-architecture-decisions.md) and the
   [ADR index](adr/README.md) before proposing a cross-component change.
4. Review the proposed [ADR workflow](adr/README.md#proposed-adr-workflow)
   when discussing a cross-cutting question. It is a collaboration proposal,
   not an adopted governance rule: contributors and maintainers must agree on
   its use and on any decision it records. A component-local decision remains in
   its owning repository's current decision-record guidance unless that
   repository separately adopts a local ADR collection.

## Status vocabulary

- **Established** describes behaviour or a decision already implemented and
  documented in the current repositories.
- **Proposed** is deliberately open for discussion and has no implementation
  commitment.
- **Accepted** is the agreed direction for new work.
- **Superseded** points to the later decision that replaces it.
- **Question** needs agreement before a change relying on it should proceed.

The structure is intentionally small at first. A document should add a useful
shared decision, constraint, or cross-component interface; it should link to
detail rather than restate it.

## Contents

1. [Introduction and goals](01-introduction-and-goals.md)
2. [Architecture constraints](02-architecture-constraints.md)
3. [Context and scope](03-context-and-scope.md)
4. [Solution strategy](04-solution-strategy.md)
5. [Building-block view](05-building-block-view.md)
6. [Runtime view](06-runtime-view.md)
7. [Deployment view](07-deployment-view.md)
8. [Cross-cutting concepts](08-cross-cutting-concepts.md)
9. [Architecture decisions](09-architecture-decisions.md)
10. [Quality requirements](10-quality-requirements.md)
11. [Risks and technical debt](11-risks-and-technical-debt.md)
12. [Glossary](12-glossary.md)
