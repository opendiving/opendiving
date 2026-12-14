# Authenticate API principals at the service boundary

- **Status:** established
- **Date:** 2026-11-21
- **Scope:** API + clients and tools

## Context and problem statement

OpenDiving serves browser clients, the existing client, future clients and
user-owned tools through one API. A client can help a person complete a sign-in
flow and retain credentials appropriately for its platform, but it cannot be
the authority for the identity presented to an independently operated instance.

The API already provides passwordless sign-in through verified email, optional
Google sign-in and passkeys; it also issues sessions and supports user-owned API
keys for tools. The detailed flows and security properties are maintained in the
API repository's authentication documentation.

## Decision drivers

- Current access decisions use a trustworthy, instance-controlled principal.
- Multiple clients and tools use one documented application boundary.
- Current credential mechanisms can evolve without making a particular client
  runtime or identity provider a product architecture requirement.
- Self-hosted instances retain control over configuration and optional identity
  capabilities.

## Decision outcome

The OpenDiving service authenticates every protected API request at the service
boundary before the request reaches protected application behavior. Clients and
tools obtain and present credentials through supported API flows; they do not
assert identity to each other or replace service-side verification.

This decision assigns responsibility, not a permanent credential catalogue.
The API's current passwordless providers, session mechanics, token lifetimes,
and API-key details remain implementation and operational concerns owned by
`opendiving-api`.

## Consequences

### Positive

- Clients can vary by platform while relying on the same authenticated API
  boundary.
- An instance verifies the principal for requests affecting its own data.
- Credential mechanisms can be changed or extended behind a documented service
  contract.

### Negative / trade-offs

- Each current client or tool implements an appropriate supported sign-in or key
  flow and handles credential expiry or revocation.
- Authentication availability depends on the configured instance capabilities,
  such as mail delivery or an optional identity provider.

## Links

- [arc42 runtime view](../../06-runtime-view.md)
- [arc42 cross-cutting concepts](../../08-cross-cutting-concepts.md)
- [API authentication documentation](https://github.com/opendiving/opendiving-api/blob/main/docs/authentication.md)
- [API decision register](https://github.com/opendiving/opendiving-api/blob/main/DECISIONS.md)
