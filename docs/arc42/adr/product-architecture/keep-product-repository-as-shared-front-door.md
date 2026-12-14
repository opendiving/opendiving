# Keep the product repository as the shared front door

- **Status:** established
- **Date:** 2026-11-21
- **Scope:** product

## Context and problem statement

OpenDiving is delivered by separate API, web and iOS repositories. Install
instructions, operator documentation, release coordination and architectural
discussion need one discoverable product-level home.

## Decision drivers

- The current product repository gives a self-hoster a single place to start.
- Existing cross-component material has a discoverable home without assigning
  it to an implementation component that does not own it.
- Component repositories currently retain their own implementation material.

## Decision outcome

Keep `opendiving/opendiving` as the product repository. It owns the install
bundle, operator documentation, release coordination and shared arc42/ADR
documentation. API, web and iOS retain their implementation documentation and
local decision registers.

## Consequences

### Positive

- Operators and contributors have one front door for product-level material.
- Cross-repository concerns can be reviewed without duplicating component docs.

### Negative / trade-offs

- Product documentation links to, rather than reproduces, component detail.
- Detailed component `DECISIONS.md` records can remain difficult to discover
  when a contributor starts from a product-level question.

### Follow-up

- If contributors and maintainers agree to use the proposed ADR process, add
  short product ADRs only for decisions that genuinely affect shared product
  boundaries.

## Links

- [arc42 building blocks](../../05-building-block-view.md)
- [Existing product decision](../../../../DECISIONS.md#why-a-product-repository-at-all)
