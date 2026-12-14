# 12 — Glossary

| Term | Meaning |
| --- | --- |
| API | The OpenDiving server component and its public REST contract. |
| Authentication | Establishing the principal making an API request, such as a signed-in user session or a user-owned API key. |
| Authoritative server | The API and durable stores whose validation and persisted result determine accepted application state. |
| Authorization | Determining whether an authenticated principal may perform an operation or access a resource. The API enforces ownership, permissions and privileged-operation checks. |
| Client working copy | Data and pending work stored locally by a client for responsiveness or offline use; it is not the authorization boundary. |
| Component | One independently evolved repository-sized part of the product, such as the product bundle, API or a client. |
| DiveJSON | The open structured dive-log interchange format used by OpenDiving for canonical logbook export and import. It is distinct from the complete ZIP archive used for fuller account transfer. |
| Offline-capable client | A client with local offline workflows. This capability does not establish a common client technology or product-wide synchronisation protocol. |
| MADR | Markdown Architectural Decision Record: a short, reviewable statement of context, decision and consequences. |
| Product repository | `opendiving/opendiving`, which provides the install bundle, operator documentation, release coordination and this shared architecture view. |
| Synchronisation | Reconciling a client or another instance's state with authoritative server state. Its project-wide conflict semantics are not yet defined. |
