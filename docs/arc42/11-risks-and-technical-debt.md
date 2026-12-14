# 11 — Risks and technical debt

The currently identified product-level risks are owned by the ADRs that make or
propose the affected decisions. Keeping them with their decision context avoids
a second, drifting risk register:

| Risk or debt | Owning ADR | Current follow-up |
| --- | --- | --- |
| Shared synchronisation semantics | [Keep the server authoritative while clients may work offline](adr/interoperability-and-data/keep-server-authoritative-while-clients-may-work-offline.md) | Describe the existing iOS guarantees and API requirements before deciding whether shared semantics, a protocol or a library boundary is warranted. |
| Platform reuse and client technology | [Define shared boundaries before selecting client technology](adr/engineering-practices/define-shared-boundaries-before-selecting-client-technology.md) | Identify a multi-client journey that the established service boundary and client-specific implementation cannot adequately serve before proposing a framework, shared library or migration. |
| Decision discoverability | [Keep the product repository as the shared front door](adr/product-architecture/keep-product-repository-as-shared-front-door.md) | Maintain the ADR index and add product ADRs only for genuinely shared choices. |
| Cross-repository delivery | [Coordinate contract changes and product releases](adr/engineering-practices/coordinate-contract-changes-and-product-releases.md) | Make compatibility expectations explicit for every feature spanning more than one client. |

New risks or technical debt that do not arise from an existing decision should
be recorded here. Once an ADR owns them, move their consequences and follow-up
work to that ADR and retain only the link above.
