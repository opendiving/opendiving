# Keep the server authoritative while clients may work offline

- **Status:** established
- **Date:** 2026-11-21
- **Scope:** API + all clients

## Context and problem statement

Diving often happens without reliable connectivity. The iOS app already
provides offline-capable workflows, while the API owns persistence,
authorization and validation. These are complementary responsibilities, not
competing storage models.

## Decision drivers

- Existing offline-capable work does not require a permanently connected client.
- Current authorization, ownership and durable accepted state are handled by the
  service.
- Future clients can use the existing application boundary without assuming
  identical UI or local storage technology.

## Decision outcome

Clients may keep a local working copy, cache data and queue intended changes.
The API remains authoritative for validation, authorization and accepted
persisted state. Any future shared synchronisation proposal would need to state
retry, idempotency, ordering and conflict semantics before it could be adopted.

## Consequences

### Positive

- Native offline behaviour remains compatible with self-hosted server control.
- Client-specific storage is not mistaken for an authorization boundary.

### Negative / trade-offs

- A client handles rejection and reconciliation after reconnecting according to
  its own implementation.
- This ADR does not itself define a common synchronisation protocol.

### Follow-up

- Describe the existing iOS offline guarantees and the API requirements they
  rely on.
- Decide whether shared synchronisation semantics, a protocol or a reusable
  library boundary is warranted before claiming a cross-client capability.

## Links

- [arc42 runtime view](../../06-runtime-view.md)
- [arc42 cross-cutting concepts](../../08-cross-cutting-concepts.md)
- [iOS README](https://github.com/opendiving/opendiving-ios/blob/main/README.md)
