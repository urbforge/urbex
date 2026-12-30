# Roadmap

What Urbex covers (v1), what each next version brings, and later
evolutions. For what works today and its limits, see
[`status.md`](status.md) and
[`known-limitations.md`](known-limitations.md).

## v1 — scope

- Infrastructure target: **Proxmox only** (an already-running server).
- Git server managed by Urbex: **Forgejo only**.
- Container registry: **Forgejo's built-in registry**
  ([ADR-0018](decisions/0018-image-build-komodo-gitea-registry.md)).
- CI/CD (image build + deploy): **Komodo**, triggered by Forgejo webhooks
  ([ADR-0020](decisions/0020-trunk-releases-gitops-environments.md)).
- LXC operating system: **Debian 13**.
- Orchestrator: **Docker Compose** (one per LXC).
- Provisioning: **Terraform/OpenTofu + Ansible**.
- Frontend: **Cloudflare Workers** with static assets (web, the successor
  of Pages), **Firebase** (mobile).
- Services: **Java, Python, Go**, or any **Docker image** with a ready
  Dockerfile.
- Base services created on-demand: **Forgejo, Komodo, Technitium, Keycloak,
  Prometheus + Grafana + Loki**.
- Ingress: **Cloudflare Tunnel**, with **Cloudflare Access** in front of
  the admin UIs ([ADR-0022](decisions/0022-cloudflare-tunnel-access-workers.md)),
  or, without a Cloudflare account, a **Quick Tunnel** per public service
  for evaluation ([ADR-0025](decisions/0025-cloudflare-quick-tunnel.md)).
- Secrets: **SOPS + age**.
- Topology: **one LXC per service per environment** (staging/prod
  separated).
- Development and promotion: **trunk-based** project repos, every push
  to `main` built and **deployed to staging**, **tagged releases**
  (`vX.Y.Z`) promoted to production, and **one folder per environment in
  the GitOps repo** deciding what it runs
  ([ADR-0021](decisions/0021-staging-follows-main.md)).
- Per-project isolation on Proxmox: creating a new project also creates
  - a dedicated **resource pool**, holding all of the project's LXCs;
  - a **group for the project's users**, with the minimum permissions
    needed to operate it, granted on that pool only;
  - the **technical users** (with their API tokens) that Urbex needs to
    work on the project, scoped the same way.

  Not implemented yet, planned for
  [0.6](#06--security-and-email): today every LXC goes in the single
  pool set in `urbex.platform.yaml` (`proxmox.pool`), managed with the operator's
  token.
- Interface: **CLI** (`urbex`), usable by Claude Code, Codex, or a human.

## Versions

What each release brings, in order. There are no dates: a release comes
out about every 3-4 weeks, when the issues of its milestone are done.

Each version is a milestone with the same name in `urbex`, `urbex-cli`
and `redemptor`. **GitHub is the reference**: when this page and the
milestones disagree, the milestones win. The epics, issues in
`urbforge/redemptor`, are the reason behind each version.

### 0.4 · Solid on a homelab

You can leave Urbex running on a home node:

- alerts when a scheduled job doesn't run or fails, and when an
  application restarts;
- the services' own metrics in Grafana, and old logs deleted on their own;
- lighter base services, with sizes you can set, for low-power hardware -
  first the memory of Komodo's LXC, which builds the images;
- changes to a service's `env` in `urbex.yaml` reach it at the next
  `apply`;
- one time zone for the whole platform, asked at setup;
- `urbex validate` checks `urbex.yaml` in a project's CI, without
  credentials;
- a healthcheck on a TCP port, for services with no open HTTP path;
- a copy of the platform's configuration in a git repository or a cloud
  drive;
- a secret can be set before an environment's first `apply`;
- fixes, among them the first run of `urbex-op` that takes about an hour
  under rootless podman.

Why: E4 Observability, next step ([redemptor#33](https://github.com/urbforge/redemptor/issues/33)), and what is
left of E3 Backups and restore ([redemptor#31](https://github.com/urbforge/redemptor/issues/31)).

Milestone: [urbex](https://github.com/urbforge/urbex/milestone/7) · [urbex-cli](https://github.com/urbforge/urbex-cli/milestone/7) · [redemptor](https://github.com/urbforge/redemptor/milestone/7).

### 0.5 · Beyond Proxmox

Urbex runs on hosts beyond a single Proxmox node:

- which hosts, and in what order, is decided by an ADR
  ([urbex#24](https://github.com/urbforge/urbex/issues/24));
- backups of what runs on a VPS;
- Claude Code and other agents drive Urbex through `urbex mcp`;
- the ADR on GitHub as an alternative to Forgejo ([urbex#153](https://github.com/urbforge/urbex/issues/153)); the
  work that follows gets its version from it.

Why: E3-bis VPS support ([redemptor#32](https://github.com/urbforge/redemptor/issues/32)), E3 Backups and restore
([redemptor#31](https://github.com/urbforge/redemptor/issues/31)), E14 Web UI and AI assistant for `urbex mcp`
([redemptor#47](https://github.com/urbforge/redemptor/issues/47)).

Milestone: [urbex](https://github.com/urbforge/urbex/milestone/8) · [urbex-cli](https://github.com/urbforge/urbex-cli/milestone/8) · [redemptor](https://github.com/urbforge/redemptor/milestone/8).

### 0.6 · Security and email

- each project isolated from the others, with its own Proxmox pool, group
  and technical users;
- single sign-on with Keycloak on every platform tool;
- transactional email;
- NAS shares for applications that run in a VM.

Why: E5 Security and isolation ([redemptor#34](https://github.com/urbforge/redemptor/issues/34)), E6 Transactional
email ([redemptor#13](https://github.com/urbforge/redemptor/issues/13)).

Milestone: [urbex](https://github.com/urbforge/urbex/milestone/9) · [urbex-cli](https://github.com/urbforge/urbex-cli/milestone/9) · [redemptor](https://github.com/urbforge/redemptor/milestone/9).

### 1.0 · Production-ready

No new features: the ones of the 0.x releases, stable, with upgrades
tested and the docs complete for a new user.

**What 1.0 promises**: from here on, no breaking change to `urbex.yaml`
or `urbex.platform.yaml` without a migration and an "Upgrading" section
in the release notes. Until then, a minor release may change how
something works (see [Upgrading](upgrading.md)).

Milestone: [urbex](https://github.com/urbforge/urbex/milestone/10) · [urbex-cli](https://github.com/urbforge/urbex-cli/milestone/10) · [redemptor](https://github.com/urbforge/redemptor/milestone/10).

### 1.1 · Team operations

Several people on one platform, and a faster one to create:

- several operators, and a log of who did what;
- one `urbex apply` that creates whatever is missing, the platform
  included;
- faster bootstrap and first apply;
- a local wizard for the first install, a web console in the platform and
  an optional AI assistant.

Why: E7 Operators and identity ([redemptor#35](https://github.com/urbforge/redemptor/issues/35)), E8 Bootstrap
performance ([redemptor#18](https://github.com/urbforge/redemptor/issues/18)), E14 Web UI and AI assistant
([redemptor#47](https://github.com/urbforge/redemptor/issues/47), [ADR-0032](decisions/0032-web-ui-console-ai-assistant.md)).

Milestone: [urbex](https://github.com/urbforge/urbex/milestone/11) · [urbex-cli](https://github.com/urbforge/urbex-cli/milestone/11) · [redemptor](https://github.com/urbforge/redemptor/milestone/11).

### 1.2 · Richer projects

More of what an application needs:

- several frontends per project, web and mobile;
- project templates;
- OIDC clients for applications, several ports, `exposure: access`;
- newer image versions found and proposed as pull requests.

Why: E9 Frontends ([redemptor#36](https://github.com/urbforge/redemptor/issues/36)), E10 Project lifecycle
([redemptor#37](https://github.com/urbforge/redemptor/issues/37)).

Milestone: [urbex](https://github.com/urbforge/urbex/milestone/12) · [urbex-cli](https://github.com/urbforge/urbex-cli/milestone/12) · [redemptor](https://github.com/urbforge/redemptor/milestone/12).

### 1.3 · The \*arr stack

Sonarr, Radarr, Prowlarr, qBittorrent behind a VPN, Jellyfin and Seerr
from `urbex.yaml`, wired together and monitored
([urbex-cli#63](https://github.com/urbforge/urbex-cli/issues/63)).

Why: E13 First users ([redemptor#38](https://github.com/urbforge/redemptor/issues/38)): homelab owners.

Milestone: [urbex](https://github.com/urbforge/urbex/milestone/13) · [urbex-cli](https://github.com/urbforge/urbex-cli/milestone/13) · [redemptor](https://github.com/urbforge/redemptor/milestone/13).

### 2.0 · Beyond the homelab

Other people, other stacks: a modular architecture, a docs site for end
users, other clouds. The candidates are in
[v2+](#v2--future-evolutions).

Why: E11 Modular architecture ([redemptor#16](https://github.com/urbforge/redemptor/issues/16)), E12 End-user docs
site ([redemptor#15](https://github.com/urbforge/redemptor/issues/15)).

Milestone: [urbex](https://github.com/urbforge/urbex/milestone/6) · [urbex-cli](https://github.com/urbforge/urbex-cli/milestone/6) · [redemptor](https://github.com/urbforge/redemptor/milestone/6).

### Alongside the versions

**E13 First users** ([redemptor#38](https://github.com/urbforge/redemptor/issues/38)): a demo of the full flow and
the first ~20 self-hosters from homelab communities, whose feedback
reorders the versions.

### History: M1 to M5

Until 0.3 the milestones were M1 to M6, with version numbers that didn't
match the releases ("v1.0 Platform conventions", "v1.1 Data"...). M1 to M5
are closed, and what was left in them moved to the versions above; M6 is
now 2.0. What they brought shipped in 0.1 to 0.3:

- **Every service operated the same way** - E1
  ([ADR-0027](decisions/0027-service-conventions.md)).
- **PostgreSQL as an application of a stack** - E2
  ([ADR-0030](decisions/0030-postgresql-application.md)).
- **Frontends registered as Keycloak clients automatically**, with a
  realm per environment, the services' roles and staging test users
  ([ADR-0024](decisions/0024-keycloak-realm-per-environment.md)).
- **Every service's logs and every LXC's resource metrics** in Grafana
  ([ADR-0023](decisions/0023-service-logs-to-loki.md)). The services' own
  metrics and Loki's retention come in [0.4](#04--solid-on-a-homelab).
- **Internal DNS registration in Technitium**, independent of Cloudflare
  ([ADR-0026](decisions/0026-technitium-internal-dns-records.md)).
- **Backups and restore**: whole machines on Proxmox and the data off the
  node with restic, every day, their restore and the rebuild of a lost
  platform on a new node
  ([ADR-0036](decisions/0036-backups-and-restore.md)). Restoring a single
  database or file is still to come, in E3.

## v2+ — future evolutions

- **Cloud providers** beyond Proxmox: Azure, GCP, AWS (other hosts come
  first, in [0.5](#05--beyond-proxmox)).
- **Git servers** beyond Forgejo: GitLab. GitHub, as an alternative to
  Forgejo that the user chooses, is brought forward and starts with an ADR
  ([urbex#153](https://github.com/urbforge/urbex/issues/153)).
- **Container registries** beyond Forgejo: ghcr.io (whether it comes with
  GitHub is for the same ADR to say).
- **CI/CD** beyond Komodo: GitHub Actions, ArgoCD.
- **Orchestrators** beyond Docker Compose: Kubernetes.
- **Secrets**: optional HashiCorp Vault support.
- **Email providers**: additional transactional email providers beyond
  Brevo (e.g. Resend, Postmark, Amazon SES).
- **Promotion by pull request** on the GitOps repo, with protection on
  the production folder - part of E10 ([1.2](#12--richer-projects)).
- **Applications from published images, stacks, declared requirements**
  ([ADR-0028](decisions/0028-application-model.md)): `access`
  exposure, OIDC clients, and one LXC per stack (`placement: stack`)
  for more resource-constrained hardware. Images pinned by digest,
  single-environment stacks, volumes, NAS shares and linked applications
  (`uses`, `provides: postgres`) are implemented.
- Optional layers on top of the CLI: a dedicated Claude Code skill/plugin
  (done), an MCP server ([0.5](#05--beyond-proxmox)).
- **Schema sync automation**: a CI check (or codegen step) so the
  manifest schema vendored in `urbforge/urbex-cli` can't silently drift
  from `urbforge/urbex/schemas/urbex.schema.json` (see
  [ADR-0016](decisions/0016-cli-repo-split.md)).

## Design decisions status

All architectural points identified during initial planning have been
resolved as ADRs (see [`decisions/`](decisions/)):

| Area | Resolved by |
|---|---|
| Logging stack | [ADR-0004](decisions/0004-gitops-gitea-komodo.md#logging-note) |
| Terraform state location | [ADR-0013](decisions/0013-terraform-state-in-gitops-repo.md) |
| Platform config format & location | [ADR-0012](decisions/0012-platform-config-and-credentials.md) |
| Keycloak model per project | [ADR-0014](decisions/0014-keycloak-realm-per-project.md) |
| age key / credentials distribution | [ADR-0012](decisions/0012-platform-config-and-credentials.md) |
| Image build & registry | [ADR-0018](decisions/0018-image-build-komodo-gitea-registry.md) |
| Rollout & promotion flow | [ADR-0020](decisions/0020-trunk-releases-gitops-environments.md), [ADR-0021](decisions/0021-staging-follows-main.md) |
| Formal manifest schema | [`schemas/urbex.schema.json`](../schemas/urbex.schema.json) |

No open architectural questions remain before starting implementation.
New ones that surface during CLI/Terraform/Ansible implementation should
be recorded here as they come up.
