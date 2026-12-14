# Authorize operations and resource access at the service boundary

- **Status:** established
- **Date:** 2026-11-21
- **Scope:** API + clients and tools

## Context and problem statement

Authenticating a caller does not establish that it may read, modify, delete, or
administer a particular resource. The current service protects each independently
operated instance's records and access rules even when a client is modified,
misconfigured, offline, or acting on behalf of a user through an API key.

The API currently enforces resource ownership, operation permissions for scoped
API keys, and privileged-operation checks. Client visibility and consent
controls improve the experience, but they cannot be the enforcement point.

## Decision drivers

- Current instance-controlled protection covers divers' and operators' data.
- Client-side checks are bypassable and do not protect direct API access.
- Current user-owned tools have bounded access rather than automatically
  receiving an account's privileged capabilities.

## Decision outcome

After authenticating a principal, the OpenDiving service authorizes the
requested operation and resource access before reading protected data or making
a durable change. The service enforces ownership, applicable permissions and
privileged-operation rules. Clients may guide users and hide unavailable actions,
but those user-interface choices do not grant access or replace service-side
checks.

## Consequences

### Positive

- The API protects data consistently for browser, native, future and tool
  clients.
- Offline clients reconcile against a single authority when reconnecting.
- Scoped tools can be constrained to explicit operations without becoming
  equivalent to an interactive operator session.

### Negative / trade-offs

- The API applies authorization before cached or durable resource access and
  keeps rules aligned with the public contract.
- Clients handle refused operations and may refresh their local view after
  authorization or ownership changes.

## Links

- [arc42 runtime view](../../06-runtime-view.md)
- [arc42 cross-cutting concepts](../../08-cross-cutting-concepts.md)
- [Keep the server authoritative while clients may work offline](../interoperability-and-data/keep-server-authoritative-while-clients-may-work-offline.md)
- [API authentication and API-key documentation](https://github.com/opendiving/opendiving-api/blob/main/docs/authentication.md)
- [API decision register](https://github.com/opendiving/opendiving-api/blob/main/DECISIONS.md)