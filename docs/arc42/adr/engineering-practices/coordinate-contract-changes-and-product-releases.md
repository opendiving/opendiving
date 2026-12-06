# Coordinate contract changes and product releases across components

- **Status:** established
- **Date:** 2026-11-21
- **Scope:** product + API + clients

## Context and problem statement

The API is consumed by the web app, iOS app and external tools. API, web and
product releases are already coordinated. A change can be locally correct but
still break a client, installer or operator workflow if its cross-component
impact is invisible.

## Decision drivers

- Contributors currently use repository discussion and review to coordinate a
  shared change.
- Existing API review considers compatibility before client work is merged.
- Current product releases represent compatible deployable components.

## Decision outcome

Current practice starts API contract changes in the API repository and links
affected client work. Public contract, configuration and operator-facing changes
are currently reviewed as cross-component concerns. Existing product-level
release coordination publishes a matched API and web product release. Any new
shared compatibility rule would need separate proposal and agreement.

## Consequences

### Positive

- PR review has a clear place to identify affected clients and operators.
- Existing component checks and release machinery remain the detailed source of
  truth.

### Negative / trade-offs

- Cross-repository work may require linked PRs or staged delivery rather than a
  single isolated merge.
- The iOS client can evolve and release independently of the coordinated API,
  web and product release cadence.

### Follow-up

- Consider whether a separately proposed compatibility expectation is needed
  for a feature that spans more than one client, including iOS rollout and
  release timing where relevant.

## Links

- [arc42 architecture decisions](../../09-architecture-decisions.md)
- [Product contributing guide](../../../../CONTRIBUTING.md)
- [API contributing guide](https://github.com/opendiving/opendiving-api/blob/main/CONTRIBUTING.md)
