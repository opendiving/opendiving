# 02 — Architecture constraints

Architecture constraints are boundaries that proposals must respect. They do
not choose a client technology or prescribe how every quality goal is achieved.

## Technological constraints

| Constraint | What it means for OpenDiving |
| --- | --- |
| **Independent operation** | An OpenDiving instance can be installed, configured, upgraded, backed up and restored by its operator. A project-operated service may exist, but is not required for another instance to work. |
| **Data control** | Divers and instance operators retain control over their data. Original dive-computer files, application data and exports must not be trapped behind a proprietary service or undocumented process. |
| **Instance autonomy** | Each instance controls its own users, access rules, configuration and data. |
| **Explicit boundaries** | Clients and integrations use documented interfaces rather than private access to application storage. The API, file formats and operator configuration are compatibility boundaries. |
| **Durable evolution** | Persisted data, uploaded files and operator configuration can outlive a release. Changes to them require migration, compatibility or recovery consideration; silent loss is unacceptable. |
| **Operable releases** | A released installation is a compatible set of artifacts and documented upgrade steps, not merely a successful build of one repository. |

## Organizational constraints

| Constraint | What it means for OpenDiving |
| --- | --- |
| **Composable product** | The product combines separately evolved components: the install bundle, API, web client and other clients. A proposal may change one component, but must identify effects on the boundaries it shares with the others. |
| **Traceable decisions** | Cross-cutting choices must state their context and trade-offs in shared architecture documentation. Component-local reasoning remains with the component that owns the code. |
| **Coordinated change** | A change to a shared contract, operator workflow or compatibility promise identifies affected components and is delivered in an order that keeps supported installations usable. |
| **Reviewable evolution** | Architecture proposals describe the quality goals, constraints and trade-offs they affect before committing the project to a technology or migration. |

These constraints define the minimum frame for pursuing the quality goals in
[01 — Introduction and goals](01-introduction-and-goals.md). For current
implementation and operational detail, see the product
[decision register](../../DECISIONS.md), the operator guides in
[`docs/`](../), and the component contribution guides.
