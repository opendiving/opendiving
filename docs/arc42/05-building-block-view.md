# 05 — Building-block view

## Blackbox — OpenDiving in its environment

The system boundary is the OpenDiving application. Its service and durable data
form an independently operated instance; its clients are application parts that
people control on the platforms where they run. This context map is organized
around the quality goals: people can use and share a logbook, operators retain
control, original dive data remains portable, and new device or instance
integrations have explicit boundaries.

```mermaid
flowchart TB
    subgraph People[People]
        Diver[Diver]
        Operator[Instance operator]
    end

    subgraph Intake[Dive-data sources]
        Device[Dive computer]
        File[Original dive-computer file]
        Device -->|exports| File
    end

    subgraph Application[OpenDiving application]
        Client[OpenDiving client]
        subgraph Instance[Independently operated OpenDiving instance]
            OD[OpenDiving service]
        end
        Client <-->|application contract| OD
    end

    Diver -->|controls| Client
    Operator -->|operates, backs up and restores| OD
    File -->|imports original bytes| Client
    Client -->|retains recording and original bytes| OD

    classDef boundary fill:#e8f1fb,stroke:#2563a8,stroke-width:2px,color:#102a43
    classDef proposed fill:#fff8e1,stroke:#a66d00,stroke-dasharray: 5 5,color:#5f4000
    class Client,OD boundary
```

### Blackbox interfaces

| Interface | Quality goals served | What OpenDiving provides or accepts |
| --- | --- | --- |
| **Logbook and sharing** | Usability, Sharability | A diver can record, inspect, export and selectively share logbook information. |
| **Operation and recovery** | Ownership, Reliability | An operator can install, configure, upgrade, back up and restore an independent instance. |
| **Application access** | Usability, Interoperability | Clients and integrations use a documented, authenticated application interface. |
| **Original-file intake** | Ownership, Interoperability, Reliability | Supported dive-computer files can be imported; where a file represents a recording, its original bytes are retained with that recording and included in an archive export. |
| **Optional capabilities** | Usability, Maintainability | An operator can select narrowly scoped map, mail or identity capabilities. |

## Level 1 — current repository mapping

This Level 1 view refines the blackbox: people control an OpenDiving client,
which uses the OpenDiving service. The target client implementation approach is
intentionally unselected and is constrained by
[Define shared boundaries before selecting client technology](adr/engineering-practices/define-shared-boundaries-before-selecting-client-technology.md).
The current repository mapping, including the existing web and iOS clients, is
recorded in [07 — Deployment view](07-deployment-view.md).
Deployment concerns are described in [07 — Deployment view](07-deployment-view.md).

```mermaid
flowchart TB
    subgraph People[People]
        Diver[Diver]
    end

    subgraph Sources[Dive-data sources]
        Device[Dive computer]
        File[Original dive-computer file]
        Device -->|exports| File
    end

    subgraph Application[OpenDiving application]
        Client[OpenDiving client<br/>current web and iOS implementations;<br/>target approach unselected]

        subgraph Instance[Independently operated OpenDiving instance]
            Service[OpenDiving service<br/>opendiving-api]
            Data[(Durable instance data<br/>PostgreSQL and uploaded files)]
            Service -->|manages| Data
        end

        Client <-->|REST application contract| Service
    end

    Diver -->|controls| Client
    File -->|imports original bytes| Client

    classDef boundary fill:#e8f1fb,stroke:#2563a8,stroke-width:2px,color:#102a43
    class Client,Service,Data boundary
```

| Building block | Current repository | Responsibility | Interfaces it owns |
| --- | --- | --- |
| **OpenDiving clients** | [`opendiving-web`](https://github.com/opendiving/opendiving-web), [`opendiving-ios`](https://github.com/opendiving/opendiving-ios); Android not yet implemented | Provide the diver's platform-appropriate experience. The target implementation approach remains unselected under [Define shared boundaries before selecting client technology](adr/engineering-practices/define-shared-boundaries-before-selecting-client-technology.md). | User interaction; REST application contract; original-file intake; shared acquisition contract with platform-specific adapters. |
| **OpenDiving service** | [`opendiving-api`](https://github.com/opendiving/opendiving-api) | Enforces logbook behavior independent of a particular client and protects portability, authentication, authorization and compatibility. | REST application contract; authentication; authorization; file import/export; validation. |
| **Durable instance data** | Operated with `opendiving-api` | Retains durable logbook records and original uploaded files. | API-managed data storage. |

### Level 1 interfaces

| Interface | Parties | Contract |
| --- | --- | --- |
| **Application contract** | OpenDiving client ↔ OpenDiving service | Documented REST/OpenAPI, authentication, authorization and compatibility rules. The service authenticates callers and authorizes operations and resource access; a client UI is not the access-control boundary. |
| **Original-file lifecycle** | File source ↔ OpenDiving client ↔ OpenDiving service ↔ instance data | Import accepts supported formats; original bytes are retained where applicable and travel in archive export/restore. |
| **Portability** | Application service ↔ diver/tool/instance | Import and export formats support recovery and movement of logbook data. |

## Current realization and open differences

The original-file lifecycle and REST application contract are established. The
implementation approach for the OpenDiving client is intentionally undecided
and must be evaluated against
the quality goals under
[Define shared boundaries before selecting client technology](adr/engineering-practices/define-shared-boundaries-before-selecting-client-technology.md).
Direct device communication remains client- or tool-specific under
[Keep direct device integration client-specific](adr/product-architecture/keep-direct-device-integration-client-specific.md).

Internal whitebox views and implementation decisions remain in the owning
repositories. The deployment realization is described in
[07 — Deployment view](07-deployment-view.md).
