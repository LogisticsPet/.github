# LogisticsPet 🚚

A pet project: a multi-platform Kubernetes setup managed with GitOps, built as the infrastructure for logistics
applications.

A **platform** is a cluster. CloudFormation seeds the first one, `core`, and Flux and Crossplane do the rest.
`core` is the control plane: a child platform is one `Platform` resource in Git.

```mermaid
flowchart TD
  CFN["cloud-bootstrap<br/>CloudFormation and GitHub Actions"] -->|"creates and seeds"| CORE["core platform on AWS EKS<br/>Flux, Crossplane, External Secrets"]
  GITOPS["platform-gitops<br/>platform tools and fleet"] -->|"reconciled by Flux"| CORE
  APIS["platform-apis<br/>Platform API"] -->|"reconciled by Flux"| CORE
  CORE -->|"one Platform resource"| CHILD["child platform<br/>own cluster, network, DNS and Flux"]
```

## Status

`core` has been created and destroyed unattended on AWS, once each, and is only running when needed.
The `Platform` API is tested offline; **no child platform has run yet**. Backstage is not deployed yet.

## Repositories

| Repository | Holds |
|---|---|
| [cloud-bootstrap](https://github.com/LogisticsPet/cloud-bootstrap) | OIDC and secrets stacks, the `core` seed, create and destroy workflows |
| platform-gitops (private) | What Flux reconciles: platform tools, their IAM, DNS, the fleet |
| platform-apis (private) | Crossplane definitions and compositions for `Platform`, AWS only |
| [documentation](https://github.com/LogisticsPet/documentation) | Documentation site and architecture decision records |

The earlier Terraform and CDKTF repositories are archived.

## Decisions

- Crossplane replaces Terraform; CloudFormation only for what Crossplane cannot create
- AWS Secrets Manager is the only secret source, read through External Secrets Operator
- Flux authenticates to Git with a GitHub App, no SSH keys
- The GitHub organisation is to be managed from Git

## Roadmap

**Platform and organisation**

- [x] Prove `core`: one create and one destroy, both unattended
- [ ] Harden workflows and publish `platform-gitops` and `platform-apis`
- [ ] Narrow Crossplane's cloud permissions
- [ ] Manage the GitHub organisation from Git

**Backstage developer portal, hosted outside `core`**

- [ ] Repository, central container registry and GitHub App
- [ ] Deploy and accept the portal
- [ ] Permissions, templates and a live view

**After the portal**

- [ ] First child platform

**When convenient**

- [ ] Dependency updates with Renovate
- [ ] Log collection and persistent metrics storage
- [ ] Publish `platform-apis` as an OCI artifact

## Documentation

[docs.logisticsonline.nl](https://docs.logisticsonline.nl/)
