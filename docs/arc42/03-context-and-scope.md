# 03 — Business context

This view describes the people and systems OpenDiving interacts with. It does
not prescribe a particular client, hosting model, or sharing protocol.

```mermaid
flowchart LR
    subgraph People[People]
        Diver[Diver]
        Buddy[Buddy or other diver]
        Operator[Instance operator]
    end

    subgraph Boundary[One independently operated OpenDiving instance]
        OpenDiving[OpenDiving]
    end

    subgraph Sources[Data sources and consumers]
        Device[Dive computer]
        File[Export file]
        Client[Client or integration]
    end

    Commons[OpenDiving Commons]
    External[Optional service provider]

    Diver -->|records, imports, views and exports| OpenDiving
    Buddy <-->|consented shared information| OpenDiving
    Operator -->|operates, configures, backs up| OpenDiving
    Device -->|dive data| OpenDiving
    File -->|import data| OpenDiving
    Client <-->|documented interfaces| OpenDiving
    OpenDiving <-->|published dive-site data| Commons
    OpenDiving <-->|maps, mail or identity capability| External
```

## Business partners and information exchange

| Partner | Receives from OpenDiving | Provides to OpenDiving |
| --- | --- | --- |
| Diver | Their logbook, dive details, exports and sharing controls. | Dive details, media, notes and imported dive-computer data. |
| Buddy or other diver | Information that a diver deliberately shares. | Shared information, subject to consent and the owning instance's rules. |
| Instance operator | Deployment, configuration, upgrade and recovery guidance. | Operation of the instance, its access rules and its storage choices. |
| Dive computer or file source | — | Dive records and original export files for import. |
| Client or integration | Documented application interfaces and export formats. | Authenticated requests and, where supported, data for import or update. |
| [OpenDiving Commons](https://github.com/opendiving/opendiving-commons) | Published open dive-site data. | Published reference data used by the current application. |
| Optional service provider | Narrow, documented requests for a capability such as map tiles, mail delivery or identity. | A capability selected and configured by the instance operator. |

## System boundary

An OpenDiving instance is responsible for the data, access rules and behavior
it accepts for its users. It can operate independently of the project-operated
instance and other OpenDiving instances.

OpenDiving Commons is a project-maintained shared data source, not an
operator-required service or a replacement for an instance's own data. Optional
services and client platforms may improve a workflow, but they must not make a
diver's own data inaccessible or prevent an operator from exporting, backing up,
restoring or moving their instance.

## Deployment context

The runtime and deployment topology belongs in
[07 — Deployment view](07-deployment-view.md). The operator-facing deployment,
configuration, backup and upgrade procedures remain in the existing
[`docs/`](../) guides.
