# 06 — Runtime view

This view describes runtime responsibilities at the application boundary. An
**OpenDiving client** is deliberately technology-neutral: it may be a current
or future client implementation, a tool, or an integration using the documented
application contract. The boundary baseline for web/PWA, Android and iOS is
accepted in
[Define shared boundaries before selecting client technology](adr/engineering-practices/define-shared-boundaries-before-selecting-client-technology.md);
a future framework, migration, or common offline model remains a separate
decision.

## Authenticated online change

1. An OpenDiving client obtains authentication credentials through a supported
   sign-in or tool-authentication flow, then sends an authenticated request to
   the API.
2. The API authenticates the credential to a principal, authorizes the requested
   operation and resource access, validates the request, and writes accepted
   state to the authoritative store.
3. The API returns the accepted resource or an appropriate failure. The client
   updates or refreshes its local presentation from that result.

```mermaid
sequenceDiagram
    participant C as OpenDiving client
    participant A as OpenDiving service
    participant D as Durable instance data

    C->>A: Authenticated change request
    A->>A: Authenticate principal
    A->>A: Authorize operation and resource access
    A->>A: Validate requested change
    A->>D: Persist accepted state
    D-->>A: Stored result
    A-->>C: Resource or failure
    C->>C: Update presentation
```

Authentication establishes who or what is calling the API; authorization
determines what that authenticated principal may do. Both decisions are made at
the service boundary, rather than being delegated to a client user interface.
Their product-level responsibilities are recorded in
[Authenticate API principals at the service boundary](adr/product-architecture/authenticate-api-principals-at-service-boundary.md)
and
[Authorize operations and resource access at the service boundary](adr/product-architecture/authorize-operations-and-resource-access-at-service-boundary.md).

## Existing implementation — offline-capable iOS client

The existing iOS client has offline-capable workflows. This is an implemented
client capability, not yet a commitment that every OpenDiving client uses the
same local storage, queue, retry, or synchronisation design.

1. The offline-capable iOS client reads its locally available working copy and
   records an intended change while connectivity is unavailable.
2. When connectivity is available, it submits that change through the same
   authenticated application contract.
3. The API remains authoritative: it authenticates and authorizes the request,
   then accepts, rejects, or returns state that requires the client to reconcile
   its local view.

```mermaid
sequenceDiagram
    participant I as Offline-capable iOS client
    participant A as OpenDiving service

    Note over I: Connectivity unavailable
    I->>I: Read local working copy\nand record intended change
    Note over I,A: Connectivity restored
    I->>A: Authenticated intended change
    A->>A: Authenticate, authorize and validate
    A-->>I: Accepted state or failure
    I->>I: Reconcile local working copy
```

[Keep the server authoritative while clients may work offline](adr/interoperability-and-data/keep-server-authoritative-while-clients-may-work-offline.md)
keeps the API authoritative while allowing clients to work offline. The exact
queueing, retry, idempotency, ordering, and conflict behaviour is currently an
iOS implementation concern. Whether OpenDiving should define shared semantics,
a shared client capability, or a different client implementation remains a
separate decision; it is not a product-wide offline guarantee today.
