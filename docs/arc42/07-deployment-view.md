# 07 — Deployment view

## Current technology stack

This section records the current realization, not a technology selection for
every future client. OpenDiving's intended client set remains web/PWA, Android
and iOS; Android has no current client implementation in the OpenDiving
repositories. The accepted client-boundary baseline and the conditions for a
future shared-framework decision are recorded in
[Define shared boundaries before selecting client technology](adr/engineering-practices/define-shared-boundaries-before-selecting-client-technology.md).

| Area | Current technology | Responsibility and status |
| --- | --- | --- |
| Product/install bundle | Docker Compose and Caddy | The product repository publishes the self-hosted installation bundle. Caddy is the default TLS-terminating reverse proxy. |
| Web client | TypeScript, React and Next.js; Tailwind CSS; MapLibre | The current web application is packaged as a standalone Node.js container. It supplies a web manifest and can be installed from supporting browsers, but it currently has no service worker or IndexedDB-based offline store. |
| iOS client | SwiftUI; Swift package `OpenDivingKit`; libdc-swift/libdivecomputer; libdivejson; MapLibre Native | The current native client targets iOS 18 and later. It supports offline-capable logbook work and direct Bluetooth acquisition for its supported devices. |
| Application service | Python, FastAPI, Pydantic, SQLAlchemy/Alembic and asyncpg | The API owns authentication, authorization, validation, import/export, durable logbook behavior and original-file retention. |
| Background work | Python worker using ARQ and Redis | A separately deployed worker performs scheduled and asynchronous service work. |
| Durable data | PostgreSQL plus uploaded-files volume or S3-compatible object storage | PostgreSQL holds application data; retained originals and other uploaded files are stored separately. Both belong in a complete backup. |
| Supporting services | Redis; optional Node.js map renderer | Redis provides cache and queue functions. The optional map renderer is a second process from the web image. |

```mermaid
flowchart TB
    subgraph Clients[Current client implementations]
        Web[Web client\nTypeScript · React · Next.js]
        IOS[iOS client\nSwiftUI · OpenDivingKit]
        Android["(Android/Desktop) client\nnot implemented"]
    end

    subgraph Install[Self-hosted installation bundle]
        Proxy[Caddy\nTLS reverse proxy]
        WebContainer[Web container\nNode.js]
        API[API container\nPython · FastAPI]
        Worker[Worker container\nPython · ARQ]
        DB[(PostgreSQL)]
        Redis[(Redis)]
        Files[(Files volume\nor object storage)]
        Maps[Optional map renderer\nNode.js]
    end

    Web --> Proxy
    IOS --> Proxy
    Proxy --> WebContainer
    Proxy --> API
    WebContainer --> API
    API --> DB
    API --> Redis
    API --> Files
    Worker --> DB
    Worker --> Redis
    Worker --> Files
    API -.-> Maps

    classDef current fill:#e8f1fb,stroke:#2563a8,stroke-width:2px,color:#102a43
    classDef planned fill:#fff8e1,stroke:#a66d00,stroke-dasharray: 5 5,color:#5f4000
    class Web,IOS,Proxy,WebContainer,API,Worker,DB,Redis,Files,Maps current
    class Android planned
```

The authoritative deployment details stay in the operator documentation:
[install](../install.md), [configuration](../configuration.md),
[backup and restore](../backup-restore.md), [upgrade](../upgrade.md), and
[reverse proxy](../reverse-proxy.md).

## Deployment quality implications

- A complete backup contains both the database and uploaded files.
- A supported product release coordinates compatible API and web images.
- Architecturally significant deployment changes need consideration at the
  product level because they affect self-hosters and potentially every client.
