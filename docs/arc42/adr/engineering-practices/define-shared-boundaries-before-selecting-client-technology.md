# Define shared boundaries before selecting client technology

- **Status:** proposed
- **Date:** 2026-11-21
- **Scope:** product + all clients

## Context and problem statement

OpenDiving's intended client set is web/PWA, Android and iOS. They have
different platform strengths. The shared service contract and original-file
lifecycle are already established, but it is not yet clear whether a common
client technology would improve any named user journey.

Choosing a framework or shared runtime first risks replacing working behavior
or sharing code for a problem that does not need a common solution.

## Decision drivers

- Usability, ownership, reliability, interoperability and maintainability are
  quality goals.
- Existing clients and their users must not be replaced or constrained without
  a clear product benefit.
- Shared behavior may not imply a shared user interface, storage engine or
  deployment model.
- A technology choice needs a clear migration and support story.

## Considered options

1. Choose a cross-platform framework first, then adapt the product to its
   boundaries.
2. Define the behavior that should be shared, then evaluate technologies and
   migration paths against those boundaries.
3. Continue client-specific evolution without identifying common boundaries.

## Proposed direction

Keep the established boundaries below and do not select a common client
technology, shared runtime or migration direction until it solves a named
multi-client problem better than client-specific evolution.

The decision must evaluate web/PWA, Android and iOS. Naming these target
clients does not select an implementation, require feature parity in
every release, or require a shared framework.

### Established boundary baseline

- **Shared:** clients use the documented application contract; the service owns
  authentication, authorization, validation, durable state, import/export and
  original-file retention.
- **Offline:** clients may keep local working copies, but the service remains
  authoritative. There is no common synchronisation protocol yet.
- **Device access:** dive-computer acquisition should be a shared capability
  across web/PWA, Android and iOS. The acquisition contract should be shared,
  while Bluetooth, USB, permissions and device-library adapters may remain
  platform-specific.

Before making that technology decision, the proposal must:

1. name the web/PWA, Android and iOS journeys it improves;
2. show what cannot be delivered through the established application contract
   and client-specific implementation;
3. state any additional shared boundary it needs; and
4. compare options for feature parity, migration, rollout and maintenance.

The benefit is that OpenDiving can reuse genuinely common behavior while
keeping useful platform-specific capabilities.

This ADR does not select a framework, Android implementation, shared codebase,
or migration plan. It also does not define a synchronisation or device-access
protocol. Those are separate decisions.

## Consequences

### Positive

- Technology choices start from product needs rather than a preferred framework.
- Reuse is possible without forcing identical clients.
- Migration and feature-loss risks are visible before commitment.

### Negative / trade-offs

- A future technology proposal still needs discovery work before implementation.
- Some duplication may remain appropriate where platforms have different needs.
- Premature framework selection could replace working native or web behavior
  without reducing total maintenance.

### Follow-up

- Document the multi-client journeys that are not adequately served today.
- For each journey, decide whether it needs only client work, a shared library,
  or a new service contract.
- If a common offline/synchronisation contract is needed, make that decision
  under [Keep the server authoritative while clients may work offline](../interoperability-and-data/keep-server-authoritative-while-clients-may-work-offline.md).

## Links

- [arc42 solution strategy](../../04-solution-strategy.md)
- [arc42 quality requirements](../../10-quality-requirements.md)
- [arc42 architecture constraints](../../02-architecture-constraints.md)
- [Keep the server authoritative while clients may work offline](../interoperability-and-data/keep-server-authoritative-while-clients-may-work-offline.md)
- [Keep direct device integration client-specific](../product-architecture/keep-direct-device-integration-client-specific.md)
