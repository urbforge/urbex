# Architecture

## Overview

```mermaid
flowchart TB
    subgraph LLM["Dev / LLM agent (Claude Code, Codex)"]
        CLI[urbex CLI]
    end

    subgraph AppRepo["App repo (on Forgejo)"]
        Manifest[urbex.yaml]
        Code[App code]
    end

    subgraph GitOpsRepo["GitOps repo (on Forgejo)"]
        TF[Terraform/OpenTofu]
        ANS[Ansible]
        ENVS[environments/: versions, config, SOPS secrets]
    end

    subgraph Proxmox["Proxmox server"]
        subgraph Base["Base services LXCs"]
            Forgejo
            Komodo
            Technitium[Technitium DNS]
            Keycloak
            Prom[Prometheus + Grafana + Loki]
        end
        subgraph Staging["Per-project LXC - staging"]
            SvcS[service container + Periphery]
        end
        subgraph Prod["Per-project LXC - production"]
            SvcP[service container + Periphery]
        end
    end

    subgraph Edge["Public ingress"]
        CF[Cloudflare Tunnel]
        QT[Quick Tunnel - no account]
    end

    subgraph Frontend["Frontend"]
        Workers[Cloudflare Workers - web]
        FB[Firebase - mobile]
    end

    CLI -->|reads/writes| Manifest
    CLI -->|bootstrap / plan / apply| TF
    CLI -->|declares builds, stacks, webhooks| Komodo
    Code -->|push to main, tag vX.Y.Z: webhook| Komodo
    Komodo -->|sets staging to each build of main| ENVS
    ENVS -->|push: webhook| Komodo
    TF -->|provisions| Base
    TF -->|provisions| Staging
    TF -->|provisions| Prod
    ANS -->|configures| Base
    ANS -->|configures| Staging
    ANS -->|configures| Prod
    Forgejo -->|GitOps repo + app repo| GitOpsRepo
    Komodo -->|deploys environments/staging| SvcS
    Komodo -->|deploys environments/prod| SvcP
    Technitium -->|resolves internal names| Base
    Technitium -->|resolves internal names| Staging
    Technitium -->|resolves internal names| Prod
    Keycloak -.->|SSO, planned| Base
    Keycloak -->|OIDC + roles| SvcS
    Keycloak -->|OIDC + roles| SvcP
    CF -->|routes without exposed ports| Staging
    CF -->|routes without exposed ports| Prod
    QT -->|a trycloudflare.com hostname per public service| Staging
    QT -->|a trycloudflare.com hostname per public service| Prod
    Code -->|build| Workers
    Code -.->|build, planned| FB
```

## Components

### urbex CLI

The project's main interface (see
[ADR-0001](decisions/0001-cli-first-interface.md)). Portable: works with
any agent that has shell access (Claude Code, Codex, or a human). Every
command and flag is in the [CLI reference](reference/cli.md).

| Command | Purpose |
|---|---|
| `urbex bootstrap` | Provisions the base services on a fresh Proxmox (Forgejo, Komodo, Technitium, Keycloak, Prometheus/Grafana/Loki) and initializes the GitOps repo. See [ADR-0006](decisions/0006-bootstrap-command.md). |
| `urbex init` | Generates/validates `urbex.yaml` in the app repo, typically run by the LLM after analyzing the project code. |
| `urbex plan <env>` | Computes the infrastructure changes needed (Terraform diff + Ansible config) for an environment, without applying them. |
| `urbex apply <env>` | Applies the planned changes: creates/updates LXCs, connects them to Komodo, declares the project's builds and the environment's folder and stacks, registers each service's internal DNS name in Technitium and, with Cloudflare, its public route; a new staging starts following `main`. |
| `urbex release` | Tags the next release on the commit staging runs; Komodo gives that commit's images the version. |
| `urbex deploy <env>` | Sets what an environment runs (a release, a commit, or "follow `main`"), in the GitOps repo; Komodo deploys it. |
| `urbex promote` | Sets production to the release staging runs. |
| `urbex secret` | Manages an environment's SOPS-encrypted secrets in the GitOps repo. |
| `urbex status` | Current status of a project/environment (LXCs, wanted and running versions; later certificates). |
| `urbex destroy <env>` | Removes an environment's infrastructure. |
| `urbex restore` | Restores a machine, the platform's data or an environment's data from the backups. |
| `urbex teardown` | Removes the platform. |
| `urbex discover`, `urbex doctor` | Propose the platform config; check the workspace, Proxmox, DNS, Cloudflare and the backups. |
| `urbex updates`, `urbex users` | List newer images for applications from published images; show an environment's realm and staging test users. |

### App manifest (`urbex.yaml`)

Lives in the app repo, not in the GitOps repo: it declares what the app
needs, maintained by the same LLM that writes the app's code. See
[ADR-0002](decisions/0002-app-manifest-in-app-repo.md) and the full schema
in the [manifest reference](reference/manifest.md).

### Provisioning: Terraform/OpenTofu + Ansible

Terraform/OpenTofu creates/destroys LXCs on Proxmox (resources, network,
storage) with tracked state; Ansible configures the inside of the LXCs
(Docker, the Komodo Periphery agent, later hardening and joining
Technitium/Keycloak). LXCs run Debian 13. See
[ADR-0003](decisions/0003-terraform-ansible-provisioning.md).

### GitOps: repo on Forgejo + Komodo

Everything that defines the platform and what runs on it is versioned
in a GitOps repo hosted on a self-hosted Forgejo instance on the same
Proxmox: the infrastructure (Terraform definitions and state, Ansible
playbooks) and, under `environments/`, one folder per environment with
each service's compose file, configuration, encrypted secrets, and the
version to deploy. App repos live on the same Forgejo.

Komodo is the build and rollout engine. It builds each service's image
from the app repo on every push to `main`, pushes it to Forgejo's
container registry, and deploys each environment folder of the GitOps
repo on the service's LXC, through the Periphery agent installed there,
whenever the folder changes. An application that uses others waits, in
its own Stack, until what it uses is healthy, and a Komodo Action, the
reconciler, deploys it again when it could not start
([ADR-0031](decisions/0031-readiness-between-stacks.md)). What Urbex creates in Forgejo and Komodo is
listed in [platform resources](reference/platform-resources.md); the
repo's layout and files in the [GitOps repo reference](reference/gitops-repo.md). See
[ADR-0004](decisions/0004-gitops-gitea-komodo.md),
[ADR-0018](decisions/0018-image-build-komodo-gitea-registry.md),
[ADR-0020](decisions/0020-trunk-releases-gitops-environments.md), and
[ADR-0021](decisions/0021-staging-follows-main.md).

### Ingress: Cloudflare Tunnel

No ports are publicly exposed on the Proxmox server: traffic to
staging/prod goes through a Cloudflare tunnel to the internal LXCs, with
Cloudflare Access in front of the admin UIs. Web frontends are deployed
to Cloudflare Workers with static assets, the successor of Pages. See
[ADR-0005](decisions/0005-cloudflare-tunnel-ingress.md) and
[ADR-0022](decisions/0022-cloudflare-tunnel-access-workers.md).

Without a Cloudflare account, `cloudflare.quickTunnel: true` puts a
`cloudflared` sidecar on the LXC of each `public: true` service, which
gets its own `https://*.trycloudflare.com` hostname, read back by
`urbex apply` and `urbex status`. It has no authentication and its
hostname changes if the sidecar is recreated: for trying Urbex, not for
production, and not for web frontends. See
[ADR-0025](decisions/0025-cloudflare-quick-tunnel.md).

### Applications, volumes and linked applications

A service is built from the project's repo (`runtime`) or is an
application from a published image (`image` and `version`): the image is
pulled, and each environment runs the digest its tag was resolved to,
recorded in `version.env`, until `urbex deploy` updates it.

An application's named volumes are mount points of its LXC on the
platform's storage, in Proxmox's backups, and Docker named volumes in its
container; shares of the Proxmox node, declared in `storage.shares`, are
bound by the operator. `urbex apply` refuses a change that would replace
or delete an LXC with volumes, and `--delete-data` is the only way to
delete one.

`provides: postgres` and `uses` link applications: a provider gets a
generated user, password and database, and an application that uses it
gets its connection in generated files whose passwords are encrypted. Its
Stack starts once what it uses answers its probe, and after a reboot of
the node Proxmox starts the LXCs in the order of `uses`. See
[ADR-0028](decisions/0028-application-model.md),
[ADR-0030](decisions/0030-postgresql-application.md) and
[ADR-0031](decisions/0031-readiness-between-stacks.md).

### Internal DNS: Technitium

A dedicated LXC running Technitium DNS resolves names between services on
the Proxmox network. The public domain used for exposed endpoints is
**configurable per deployment**, not hardcoded in the Urbex project. See
[ADR-0007](decisions/0007-technitium-configurable-domain.md).

`urbex bootstrap` creates one zone in Technitium, the platform's own
subdomain (`urbex.<domain>` by default), with a name per platform
service (`git`, `komodo`, `auth`, `dns`, `grafana`, ...); `urbex apply
<env>` adds one per declared service, at its LAN IP:
`api.staging.acme-app.urbex.<domain>`, the nested form of its public
hostname - with `nested` public hostnames, the same name inside and out.
Technitium forwards every other name to the LAN's resolvers, and every
LXC resolves through it, so services can reach each other by name.
Registration doesn't depend on Cloudflare being configured. See
[ADR-0027](decisions/0027-service-conventions.md).

### Identity: Keycloak

A single Keycloak serves the projects:

1. It is the OIDC provider for their frontends, each with its own client.
2. Service APIs are protected by roles defined in Keycloak.

Each project environment gets its own realm (`<project>-<env>`), so
staging and production don't share users. SSO for the admin UIs (Komodo,
Grafana, Forgejo, Technitium), in a separate `platform` realm, is planned
for [0.6](roadmap.md#06--security-and-email). See
[ADR-0008](decisions/0008-keycloak-scope.md) and
[ADR-0024](decisions/0024-keycloak-realm-per-environment.md).

### Observability: Prometheus + Grafana + Loki

Prometheus stores metrics, Loki stores logs and Grafana shows both. They
run together on one base-service LXC. A Grafana Alloy agent on every LXC, the base
services' and the projects', sends each container's logs to Loki and the
LXC's and containers' resources to Prometheus, labelled by `kind`,
`service`, `host` and, for applications, `project` and `env`. See
[ADR-0023](decisions/0023-service-logs-to-loki.md) and
[ADR-0004](decisions/0004-gitops-gitea-komodo.md#logging-note).

### Environment topology

One LXC per service per environment by default; staging and production
are always on separate machines. Applications of a stack can share an LXC
(`lxc: <group>`), and one that needs `keyctl`, `mount` or `fuse` can run
in a VM (`machine: vm`). See
[ADR-0009](decisions/0009-one-lxc-per-service-per-env.md),
[ADR-0033](decisions/0033-vm-for-keyctl-mount-fuse.md) and
[ADR-0037](decisions/0037-groups-and-presets.md).

### Staging → production promotion

Project repos are developed trunk-based. Every push to `main` is built
once, into images tagged with the commit (after several pushes in a row,
only the last one), and staging follows `main`: it
is set to each new build. A release is a tag (`vX.Y.Z`) on the commit
staging runs, which gives that commit's images the version - nothing is
rebuilt. Production runs releases. An environment runs the version
written in its folder of the GitOps repo, so following `main`,
promoting, and rolling back are all commits there - production gets the
very image staging ran.

```mermaid
sequenceDiagram
    participant Dev as Dev / agent
    participant Repo as acme-app (Forgejo)
    participant K as Komodo
    participant Reg as Registry (Forgejo)
    participant G as gitops (Forgejo)
    participant S as staging LXC
    participant P as prod LXC
    Dev->>Repo: git push main
    Repo->>K: webhook: urbex-release
    K->>Reg: build acme-app-api:8d41b07
    K->>G: staging version.env: VERSION=8d41b07
    G->>K: webhook: urbex-deploy
    K->>S: deploy 8d41b07
    Dev->>Repo: urbex release (tag v1.4.0 on 8d41b07)
    Repo->>K: webhook: urbex-release
    K->>Reg: tag 8d41b07 as 1.4.0 (no build)
    Dev->>G: urbex promote (prod version.env: VERSION=1.4.0)
    G->>K: webhook: urbex-deploy
    K->>P: deploy 1.4.0
```

See [ADR-0020](decisions/0020-trunk-releases-gitops-environments.md) and
[ADR-0021](decisions/0021-staging-follows-main.md).

### Secrets

SOPS + age to encrypt secrets committed to the GitOps repo in v1; optional
HashiCorp Vault support planned for v2+. Each service's secrets live next
to its configuration, in its environment folder, and are decrypted only
on its LXC at deploy time. See
[ADR-0011](decisions/0011-secrets-sops-age.md).

### Platform configuration and credentials

Non-sensitive platform settings (base domain, Cloudflare zone, Proxmox
connection details, DNS/Keycloak endpoints) live in a versioned
`urbex.platform.yaml` at the root of the GitOps repo. Credentials (API
tokens, the age private key) never enter Git — they live in a local
`~/.urbex/credentials.yaml` (or environment variables) on whichever
machine runs the CLI. See
[ADR-0012](decisions/0012-platform-config-and-credentials.md).

### Transactional email

**Not implemented yet**: the manifest field is validated, and nothing
uses it. By design, apps declare transactional email needs (signup confirmation, password
reset, notifications) via a managed provider — **Brevo** in v1, with the
manifest designed to add more providers later without a breaking change.
The provider API key is handled as a secret (SOPS+age), never written in
the manifest. See
[ADR-0015](decisions/0015-transactional-email-brevo.md).

### Terraform state

State is kept as a local file committed to the GitOps repo, next to the
Terraform files it belongs to (`terraform/base/`,
`terraform/projects/<project>/<env>/`). Encrypting it with SOPS+age is
designed but not implemented yet: today it is plain JSON, holding no
secrets. See
[ADR-0013](decisions/0013-terraform-state-in-gitops-repo.md).

## Bootstrap vs steady-state

Urbex operates in two distinct modes, to solve the chicken-and-egg problem
(the GitOps repo that is supposed to manage Forgejo cannot exist before
Forgejo exists):

1. **Bootstrap** (`urbex bootstrap`): runs Terraform+Ansible directly
   against the Proxmox API to create the base services and the first
   Forgejo repo, then pushes the initial state to it as the GitOps repo.
2. **Steady-state**: from that point on, every change (new project, new
   environment, base service update) goes through a commit to the GitOps
   repo + reconciliation via Komodo/CLI.

See [ADR-0006](decisions/0006-bootstrap-command.md).

The Terraform modules and Ansible playbooks for the base services are
embedded in the `urbex` CLI binary and materialized into the GitOps repo
the first time `urbex bootstrap` runs; a Proxmox pre-flight check aborts
bootstrap if a base-service hostname already exists outside of Terraform's
knowledge, instead of silently adopting or duplicating it. See
[ADR-0017](decisions/0017-embedded-base-infra-assets.md).
