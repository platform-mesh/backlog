# Platform Mesh Backlog

Central project management hub for [Platform Mesh](https://platform-mesh.io) — grouping cross-cutting roadmap items, epics, and upstream coordination tickets into the roadmap.

## About Platform Mesh

Platform Mesh builds upon the Kubernetes API and resource model to let you discover, order, and orchestrate services across any provider through kubectl. It supports multi-tenant control planes, KRM-based declarative API management, seamless service-provider integration, and decentralised marketplace interfaces for publishing and consuming APIs.

Platform Mesh is part of [ApeiroRA](https://apeirora.eu/content/projects/) (IPCEI-CIS) and has been donated to the [NeoNephos Foundation](https://neonephos.org), a Linux Foundation initiative.

For more information, visit the [project website](https://platform-mesh.io) or browse the [GitHub organization](https://github.com/platform-mesh).

## About This Repository

This repository is the **central backlog** for Platform Mesh. It is not a code repository — it is used purely for planning, tracking, and prioritization of work that spans multiple components or relates to upstream projects.

Use this repo to:

- Track **epics** that span multiple repositories
- Coordinate **upstream** work (e.g. kcp, multicluster-runtime, kubebind, api-syncagent etc. contributions)
- Propose **cross-cutting features** that affect the platform as a whole
- Track **architecture decisions** (ADRs); the records themselves are written in [platform-mesh/architecture](https://github.com/platform-mesh/architecture)
- Define **initiatives** that group related epics

## Getting Started

### Browse Work

- **Open issues:** [platform-mesh/backlog/issues](https://github.com/platform-mesh/backlog/issues)
- **Project boards:** [platform-mesh projects](https://github.com/orgs/platform-mesh/projects) — for a visual overview of what's in progress
- **Initiatives:** see [Current Initiatives](#current-initiatives) below for the active strategic themes

### Create an Issue

1. Go to [New Issue](https://github.com/platform-mesh/backlog/issues/new/choose)
2. Pick the template that fits your work (Initiative, Epic, Task, User Story, Feature Request, or ADR)
3. Fill in the required fields — the template will guide you

### Contribute

If you'd like to contribute to Platform Mesh, start with:

- [Contributing Guide](https://github.com/platform-mesh/.github/blob/main/CONTRIBUTING.md)
- [Code of Conduct](https://github.com/platform-mesh/.github/blob/main/CODE_OF_CONDUCT.md)

For bugs in a specific component, file the issue in the repository it lives in: [platform-mesh/platform-mesh](https://github.com/platform-mesh/platform-mesh/issues) or [platform-mesh/ui](https://github.com/platform-mesh/ui/issues) for most components (see the [Repository Directory](#repository-directory)). The [archived repositories](#archived-repositories) take no new issues. For anything cross-cutting, file it here.

## Issue Types

We use GitHub issue templates to keep tickets consistent. When creating an issue, pick the type that fits:

| Type | Title Prefix | When to Use |
|------|-------------|-------------|
| **Initiative** | `[Initiative]:` | Top-level strategic themes that group related epics |
| **Epic** | `epic:` | Large features spanning multiple tasks; includes demo planning |
| **Task** | `task:` | Concrete development work items with implementation details |
| **User Story** | `story:` | A user-facing requirement from the user's perspective, with acceptance criteria |
| **Feature Request** | `feature:` | Propose new capabilities or enhancements |
| **ADR** | `[Adr]:` | Work on an Architecture Decision Record; the record itself is proposed in [platform-mesh/architecture](https://github.com/platform-mesh/architecture) |

### Labels

| Label | Purpose |
|-------|---------|
| `status/refined` | Issue is refined and ready for work |
| `status/needs-refinement` | Issue needs further detail |
| `status/to-be-refined` | Issue is queued for refinement |

## Current Initiatives

Active strategic themes driving the roadmap:

- [Platform Mesh Evolution](https://github.com/platform-mesh/backlog/issues/187)
- [Observability, Metering, Audit Logging](https://github.com/platform-mesh/backlog/issues/188)
- [Production Setup](https://github.com/platform-mesh/backlog/issues/189)
- [AI Enablement](https://github.com/platform-mesh/backlog/issues/190)
- [Collaboration](https://github.com/platform-mesh/backlog/issues/191)

## Project Boards

Track work visually using the org-level [project boards](https://github.com/orgs/platform-mesh/projects):

| Board | Description |
|-------|-------------|
| [Platform Mesh & Kube Projects - Backlog](https://github.com/orgs/platform-mesh/projects/1) | Main project board for the team |
| [OpenMesh - Backlog](https://github.com/orgs/platform-mesh/projects/5) | Platform Mesh, OpenMFP, and associated project work |
| [Platform Mesh - Bug Tracker](https://github.com/orgs/platform-mesh/projects/7) | Bug tracking across the platform |
| [PlatformMesh - RoadMap](https://github.com/orgs/platform-mesh/projects/12) | Roadmap planning |

## Repository Directory

Public repositories in the Platform Mesh organization, grouped by purpose. Most of the code lives in two monorepos; the repositories it came from are [archived](#archived-repositories).

### Monorepos

| Repository | Description |
|------------|-------------|
| [platform-mesh](https://github.com/platform-mesh/platform-mesh) | Operators, services, shared Go modules, Helm charts, OCM components, the `pm` and `pmctl` CLIs, and the Platform Mesh release. See its [components](https://github.com/platform-mesh/platform-mesh#components) |
| [ui](https://github.com/platform-mesh/ui) | The portal, its libraries (`@platform-mesh/portal-ui-lib`, `@platform-mesh/portal-server-lib`) and the micro-frontends (iam-ui, marketplace-ui, generic-resource-ui). See its [packages](https://github.com/platform-mesh/ui#readme) |

### Providers & Extensions

| Repository | Description |
|------------|-------------|
| [kbind-provider](https://github.com/platform-mesh/kbind-provider) | kube-bind provider: exposes APIs from a kcp workspace to consumer clusters through the kube-bind protocol |
| [contrib-eventing](https://github.com/platform-mesh/contrib-eventing) | Eventing: lets other systems react to what happens in Platform Mesh without polling it |
| [contrib-search](https://github.com/platform-mesh/contrib-search) | Search of Platform Mesh resources with OpenFGA permission filtering |
| [mcp-integration](https://github.com/platform-mesh/mcp-integration) | Platform Mesh integration of the kcp MCP stack |

### Infrastructure & Operations

| Repository | Description |
|------------|-------------|
| [custom-images](https://github.com/platform-mesh/custom-images) | Custom container images used in the platform-mesh setup |
| [go-vanity-urls](https://github.com/platform-mesh/go-vanity-urls) | Configuration of the `go.platform-mesh.io` vanity domain for the Go modules |

### Examples & Getting Started

| Repository | Description |
|------------|-------------|
| [provider-quickstart](https://github.com/platform-mesh/provider-quickstart) | Provider "Hello World" — how to become a provider in PM |
| [example-httpbin-operator](https://github.com/platform-mesh/example-httpbin-operator) | Example HttpBin operator that can be deployed on a managed service provider (MSP) cluster |
| [contrib-examples](https://github.com/platform-mesh/contrib-examples) | Runnable example managed service providers (MSPs) for Platform Mesh |

### Architecture & Docs

| Repository | Description |
|------------|-------------|
| [architecture](https://github.com/platform-mesh/architecture) | Architecture Decision Records (ADRs) and Requests for Comments (RFCs) |
| [community](https://github.com/platform-mesh/community) | Community, TSC discussions, meetings |
| [platform-mesh.github.io](https://github.com/platform-mesh/platform-mesh.github.io) | Website source (platform-mesh.io) |
| [.github](https://github.com/platform-mesh/.github) | Org-level community health files |

### Archived repositories

These repositories are archived and read-only. Where their code lives now:

| Archived repository | Now |
|---------------------|-----|
| [account-operator](https://github.com/platform-mesh/account-operator) | [platform-mesh/platform-mesh: `operators/account-operator`](https://github.com/platform-mesh/platform-mesh/tree/main/operators/account-operator) |
| [resource-broker](https://github.com/platform-mesh/resource-broker) | [platform-mesh/platform-mesh: `operators/resource-broker`](https://github.com/platform-mesh/platform-mesh/tree/main/operators/resource-broker) |
| [platform-mesh-operator](https://github.com/platform-mesh/platform-mesh-operator) | [platform-mesh/platform-mesh: `operators/platform-mesh-operator`](https://github.com/platform-mesh/platform-mesh/tree/main/operators/platform-mesh-operator) |
| [extension-manager-operator](https://github.com/platform-mesh/extension-manager-operator) | [platform-mesh/platform-mesh: `operators/extension-manager-operator`](https://github.com/platform-mesh/platform-mesh/tree/main/operators/extension-manager-operator) |
| [virtual-workspaces](https://github.com/platform-mesh/virtual-workspaces) | Split into [platform-mesh/platform-mesh: `operators/extension-manager-operator/virtual-workspace`](https://github.com/platform-mesh/platform-mesh/tree/main/operators/extension-manager-operator/virtual-workspace) and [platform-mesh/platform-mesh: `services/marketplace`](https://github.com/platform-mesh/platform-mesh/tree/main/services/marketplace), with the shared server code in [platform-mesh/platform-mesh: `golang-commons/virtual-workspaces`](https://github.com/platform-mesh/platform-mesh/tree/main/golang-commons/virtual-workspaces) |
| [security-operator](https://github.com/platform-mesh/security-operator) | Renamed to [platform-mesh/platform-mesh: `operators/pm-openfga-operator`](https://github.com/platform-mesh/platform-mesh/tree/main/operators/pm-openfga-operator); its Keycloak part moved to [platform-mesh/platform-mesh: `operators/pm-keycloak-operator`](https://github.com/platform-mesh/platform-mesh/tree/main/operators/pm-keycloak-operator) |
| [iam-service](https://github.com/platform-mesh/iam-service) | [platform-mesh/platform-mesh: `services/iam-service`](https://github.com/platform-mesh/platform-mesh/tree/main/services/iam-service) |
| [rebac-authz-webhook](https://github.com/platform-mesh/rebac-authz-webhook) | Renamed to [platform-mesh/platform-mesh: `services/pm-openfga-authz-webhook`](https://github.com/platform-mesh/platform-mesh/tree/main/services/pm-openfga-authz-webhook) |
| [kubernetes-graphql-gateway](https://github.com/platform-mesh/kubernetes-graphql-gateway) | [platform-mesh/platform-mesh: `services/kubernetes-graphql-gateway`](https://github.com/platform-mesh/platform-mesh/tree/main/services/kubernetes-graphql-gateway) |
| [golang-commons](https://github.com/platform-mesh/golang-commons) | [platform-mesh/platform-mesh: `golang-commons`](https://github.com/platform-mesh/platform-mesh/tree/main/golang-commons) |
| [subroutines](https://github.com/platform-mesh/subroutines) | [platform-mesh/platform-mesh: `subroutines`](https://github.com/platform-mesh/platform-mesh/tree/main/subroutines) |
| [helm-charts](https://github.com/platform-mesh/helm-charts) | [platform-mesh/platform-mesh: `charts`](https://github.com/platform-mesh/platform-mesh/tree/main/charts) |
| [ocm](https://github.com/platform-mesh/ocm) | Merged into `helm-charts` ([ADR 010](https://github.com/platform-mesh/architecture/blob/main/adr/010-consolidate-helm-charts-and-ocm.md)); the OCM components are built by the [Platform Mesh release](https://github.com/platform-mesh/platform-mesh/blob/main/docs/release/process.md) |
| [portal](https://github.com/platform-mesh/portal) | [platform-mesh/ui: `apps/portal`](https://github.com/platform-mesh/ui/tree/main/apps/portal) |
| [iam-ui](https://github.com/platform-mesh/iam-ui) | [platform-mesh/ui: `apps/iam-ui`](https://github.com/platform-mesh/ui/tree/main/apps/iam-ui) |
| [marketplace-ui](https://github.com/platform-mesh/marketplace-ui) | [platform-mesh/ui: `apps/marketplace-ui`](https://github.com/platform-mesh/ui/tree/main/apps/marketplace-ui) |
| [contrib-generic-resource-ui](https://github.com/platform-mesh/contrib-generic-resource-ui) | [platform-mesh/ui: `apps/generic-resource-ui`](https://github.com/platform-mesh/ui/tree/main/apps/generic-resource-ui) |
| [portal-ui-lib](https://github.com/platform-mesh/portal-ui-lib) | [platform-mesh/ui: `libs/portal-ui-lib`](https://github.com/platform-mesh/ui/tree/main/libs/portal-ui-lib) |
| [portal-server-lib](https://github.com/platform-mesh/portal-server-lib) | [platform-mesh/ui: `libs/portal-server-lib`](https://github.com/platform-mesh/ui/tree/main/libs/portal-server-lib) |
| [upstream-images](https://github.com/platform-mesh/upstream-images) | No successor |
| [example-mongodb-multiclusterruntime](https://github.com/platform-mesh/example-mongodb-multiclusterruntime) | No successor |

## Security / Disclosure

If you find any bug that may be a security problem, please follow our instructions at [in our security policy](https://github.com/platform-mesh/backlog/security/policy) on how to report it. Please do not create GitHub issues for security-related doubts or problems.

## Links

- **Website:** [platform-mesh.io](https://platform-mesh.io)
- **GitHub Org:** [github.com/platform-mesh](https://github.com/platform-mesh)
- **Community:** [github.com/platform-mesh/community](https://github.com/platform-mesh/community)
- **Security Policy:** [SECURITY.md](https://github.com/platform-mesh/.github/blob/main/SECURITY.md)

<p align="center"><img alt="Bundesministerium für Wirtschaft und Energie (BMWE)-EU funding logo" src="https://apeirora.eu/assets/img/BMWK-EU.png" width="400"/></p>
