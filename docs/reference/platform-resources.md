# Platform resources reference

Everything Urbex creates outside the GitOps repo - on Proxmox, in Forgejo,
in Komodo - with its name, what creates it, and what removes it. Useful
for finding your way in the UIs, and for knowing what is safe to touch.

`<org>` is `git.org` from [`urbex.platform.yaml`](platform-config.md)
(default `urbex`); `<gitea>` is Forgejo's `<ip>:3000`.

## Proxmox

| Resource | Name | Created by | Removed by |
|---|---|---|---|
| LXC template | `urbex-template`, VMID `vmIdBase+90` to `+99`: the Debian template with Docker, sops and the compose wrapper and the Periphery and Alloy images; every new LXC is a linked clone of it. Rebuilt, at another VMID, when what builds it changes; an older one is removed once no LXC is a clone of it. Until `urbex bootstrap` rebuilds it, `urbex apply` clones from the newest outdated one and says so | `urbex bootstrap` | `urbex teardown` |
| VM template | `urbex-vm-template`, VMID `vmIdBase+80` to `+89`: the Debian cloud image (`proxmox.vmImage`) with the same as the LXC template plus the QEMU guest agent; every VM is a linked clone of it. Built the first time an application has `machine: vm`, rebuilt at another VMID when what builds it changes; an older one is removed once no VM is a clone of it | `urbex apply <env>` | `urbex teardown` |
| Base-service LXCs | `urbex-gitea`, `urbex-komodo`, `urbex-technitium`, `urbex-keycloak`, `urbex-observability`, and `urbex-tunnel` with Cloudflare | `urbex bootstrap` | `urbex teardown` |
| Project LXCs | `<project>-<service>-<env>` | `urbex apply <env>` | `urbex destroy <env>` |
| Project VMs | `<project>-<service>-<env>`, for an application with `machine: vm`: 1 core, 1 GiB with ballooning down to half, an 8 GiB disk by default; cloud-init gives it its address and root's SSH key | `urbex apply <env>` | `urbex destroy <env>` |
| Named volumes | A mount point of the application's LXC (`mp<n>`, mounted at `/srv/volumes/<application>/<name>`), on `proxmox.storagePool`, with `backup=1`; in a VM, a disk (`scsi<n>`, serial `<application>-<name>`) with a systemd mount unit at the same path; in the container, a Docker volume (`driver: local`, `o: bind`) on that folder | `urbex apply <env>` | `urbex destroy <env> --delete-data`, or `urbex apply <env> --delete-data` once its application is out of `urbex.yaml` |
| Share mounts | A mount point of the application's LXC binding `storage.shares.<name>.path` at `/srv/shares/<name>`; the folder itself is never touched | the operator, with the `pct set` command `urbex apply` prints | `urbex destroy <env>`, with the LXC |

All are unprivileged Debian 13 LXCs with `nesting` (and `keyctl`, if
`proxmox.keyctl` is `true`), on `proxmox.node`, in `proxmox.pool` if set, with the VMIDs
and IPs described in [addresses](platform-config.md#addresses). Docker
runs inside each. A project VM is the same Debian 13 host with Docker,
in the same pool, with its own kernel ([ADR-0033](../decisions/0033-vm-for-keyctl-mount-fuse.md)).

## On the LXCs

| LXC | Runs |
|---|---|
| `urbex-gitea` | Forgejo 15 LTS (web, git, container registry; [ADR-0034](../decisions/0034-forgejo-lts-forge.md)) on `:3000`, SSH on `:2222`. The LXC keeps its name from when it ran Gitea. |
| `urbex-komodo` | Komodo Core on `:9120`, its database (FerretDB on PostgreSQL), and a Periphery agent that is also the **builder** (server `urbex-komodo`). The Stack `urbex-build-cache` prunes the builds' cache there every `komodo.buildCache.every` (see [the platform config](platform-config.md)). |
| `urbex-technitium` | Technitium DNS, web console on `:5380`. The only nameserver of every other LXC; its own LXC resolves through it, then the forwarders. One exception: Grafana's container falls back to the first forwarder, so that alerts reach their channels while Technitium is down ([ADR-0027](../decisions/0027-service-conventions.md#internal-dns-the-platforms-subdomain-technitium-as-resolver)). |
| `urbex-keycloak` | Keycloak on `:8080`, in production mode, from an image the Stack builds once for PostgreSQL; its PostgreSQL 17, reachable only by Keycloak (no port published), with its data on the volume `urbex_keycloak-db` ([ADR-0029](../decisions/0029-keycloak-production-postgresql.md)). |
| `urbex-observability` | Prometheus `:9090` (receiving the agents' metrics by remote write), Loki `:3100`, Grafana `:3000` (admin / `grafanaAdminPassword`), with Loki and Prometheus as data sources and the *Urbex logs* and *Urbex resources* dashboards (folder *Urbex*), the reconciler's alerts (folder `urbex`, see [its runbook](../cookbook.md#the-reconciler-holds-applications-back)), the alerts on every LXC's disk and memory (same folder, see [their runbook](../cookbook.md#a-disk-is-filling-up-or-a-machine-is-running-out-of-memory)), and the backups' alerts (same folder, see [their runbook](../cookbook.md#the-backups-alert)). A change to their files recreates Grafana and Prometheus at the next `urbex bootstrap`. |
| `urbex-tunnel` | `cloudflared`, the connector of the platform's Cloudflare Tunnel, with its token in `/opt/urbex/cloudflared.env`. |
| each project LXC or VM | Komodo Periphery; `sops` and the compose wrapper in `/opt/urbex/bin/`; the service's container. |

Every LXC - base and project - also runs the telemetry agent, Grafana
Alloy in `/opt/urbex/telemetry`: every container's logs to Loki, and the
LXC's CPU, memory, disk and network and each container's CPU and memory
(cAdvisor) to Prometheus ([ADR-0023](../decisions/0023-service-logs-to-loki.md)).
Every container carries the Docker labels `urbex.kind` - `platform` (the
base services), `app` (a project's services and its web frontend's
deploy container, which runs on the builder) or `agent` (Periphery,
Alloy, the Quick Tunnel sidecar) - and `urbex.service`, plus
`urbex.project` and `urbex.env` for a project's; logs and metrics take
their `kind`, `service`, `project` and `env` from them, and the LXC's
own metrics its main service's ([ADR-0027](../decisions/0027-service-conventions.md)).
On Komodo the same kinds are tags: base servers, the builder, urbex's
Action and Procedure `platform`; a project's servers, Stacks and Builds
`app`, with the project and environment.

The base services run as Docker Compose projects installed by Ansible;
their data is in Docker volumes on the LXC.

## Forgejo

| Resource | Name | Created by | Removed by |
|---|---|---|---|
| Admin user | `urbex-admin` | `urbex bootstrap` | `urbex teardown` |
| API token | `urbex-cli` (of `urbex-admin`) | `urbex bootstrap` | `urbex teardown` |
| Organization | `<org>` | `urbex bootstrap` | `urbex teardown` |
| GitOps repo | `<org>/gitops` | `urbex bootstrap` | `urbex teardown` |
| GitOps webhook | on `<org>/gitops`, branch `main` → the `urbex-deploy` Action | `urbex bootstrap` | `urbex teardown` |
| Project repo | `<org>/<project>` | `urbex apply` (if missing) | by hand, or with Forgejo by `urbex teardown` |
| Project webhook | on `<org>/<project>`, every push → the `urbex-release` Action | `urbex apply` | `urbex destroy` of the last environment |
| Release tags | `vX.Y.Z` on `<org>/<project>` | `urbex release`, or you | - |
| Images | packages `<project>-<service>`, tags `<short hash>` and `<X.Y.Z>`: `<gitea>/<org>/<project>-<service>:<tag>` | the `urbex-release` Action | - (by hand) |

Images are never deleted automatically: one per commit of `main`. Clean
them up in Forgejo under the organization's *Packages* when they pile up.

## Komodo

| Resource | Name | Created by | Removed by |
|---|---|---|---|
| Admin user | `urbex-admin` | `urbex bootstrap` | `urbex teardown` |
| API key | `urbex-cli` | `urbex bootstrap` | `urbex teardown` |
| Onboarding key | `urbex-projects` | `urbex bootstrap` | `urbex teardown` |
| Git account, registry account | `urbex-admin` on `<gitea>`, with the Forgejo token | `urbex bootstrap` | `urbex teardown` |
| Variables | `URBEX_GITEA_URL`, `URBEX_GITEA_USER`, `URBEX_GITEA_TOKEN` (secret), `URBEX_ORG`, `URBEX_LOKI_PUSH_URL`; with Cloudflare `URBEX_CLOUDFLARE_TOKEN` (secret), `URBEX_CLOUDFLARE_ACCOUNT_ID` | `urbex bootstrap` | `urbex teardown` |
| Variables of the linked environments | `URBEX_GRAPH_<PROJECT>_<ENV>`, the graph of `uses` of an environment, for the reconciler | `urbex apply <env>` | `urbex apply <env>` once nothing is linked, `urbex destroy <env>` |
| Variable of the reconciler | `URBEX_RECONCILE_STATE`, its state between runs | the `urbex-reconcile` Action | `urbex teardown` |
| Server (builder) | `urbex-komodo` | `urbex bootstrap` | `urbex teardown` |
| Servers of the base services | `urbex-gitea`, `urbex-technitium`, `urbex-keycloak`, `urbex-observability`, `urbex-tunnel`: Periphery in `/opt/urbex/periphery` on their LXCs, with `/opt/urbex` mounted | `urbex bootstrap` | `urbex teardown` |
| Stacks of the bootstrap services | `urbex-technitium`, `urbex-gitea`, `urbex-komodo`: files on the server (`/opt/urbex/docker-compose.yml`, compose project `urbex`), adopted from Ansible; copies in the GitOps repo's `platform/<service>/` | `urbex bootstrap` | `urbex teardown` |
| Telemetry agents' Stacks | `urbex-telemetry-<lxc>` for every LXC, the platform's and the projects': from the GitOps repo's `platform/telemetry/<lxc>/` (compose project `telemetry`), tagged `agent` (and the project and environment) | `urbex bootstrap`, `urbex apply` | `urbex teardown`, `urbex destroy` |
| Stacks of the other platform services | `urbex-keycloak`, `urbex-observability`, with Cloudflare `urbex-tunnel`: from the GitOps repo's `platform/<service>/` (compose project `urbex`, the volumes Ansible used before), secrets decrypted by Periphery with sops | `urbex bootstrap` | `urbex teardown` |
| Tags | `platform`, `app`, each project's name, `staging`, `prod` | `urbex bootstrap`, `urbex apply` | - |
| Action | `urbex-release` | `urbex bootstrap` | `urbex teardown` |
| Action | `urbex-reconcile`, every minute | `urbex bootstrap` | `urbex teardown` |
| Action | `urbex-deploy`, on every push to the GitOps repo and every 15 minutes | `urbex bootstrap` | `urbex teardown` |
| Procedure | `urbex-gitops` | `urbex bootstrap` | `urbex teardown` |
| Builds | `<project>-<service>` | `urbex apply` | `urbex destroy` of the last environment |
| Servers | `<project>-<service>-<env>` | the LXC's agent, with the onboarding key, during `urbex apply` | `urbex destroy <env>` |
| Stacks | `<project>-<service>-<env>`; a web frontend's `<project>-web-<env>` runs on the builder | `urbex apply <env>` | `urbex destroy <env>` |

### Tags

Komodo's resources are tagged like the logs and metrics in Grafana
([ADR-0023](../decisions/0023-service-logs-to-loki.md)), so Komodo's
lists filter the same way:

| Resources | Tags |
|---|---|
| The base services' Servers, the builder, `urbex-release`, `urbex-reconcile`, `urbex-deploy`, `urbex-gitops` | `platform` |
| A project's Builds | `app`, `<project>` |
| A project environment's Servers and Stacks (web frontend included) | `app`, `<project>`, `<env>` |

Urbex sets them on every `bootstrap` and `apply`, replacing the
resource's tags.

### `urbex-release` (Action)

A TypeScript script, called by every project repo's webhook. For a push
to:

- **`main`** - runs the project's Builds at the pushed commit (images
  tagged with its short hash), then sets `VERSION` to that hash in every
  `version.env` of the project with `TRACK=main`, in one commit to the
  GitOps repo, and runs `urbex-deploy`. Before each build starts it
  looks at `main` again: if `main` has moved on to another commit it
  stops there, with success and a line in its log that names the newer
  commit. So after several pushes in a row the build in progress ends,
  then only the last commit is built.
- **a `vX.Y.Z` tag** - for each service, copies the image of the tagged
  commit to the tag `X.Y.Z` in the registry; if `main` never built that
  commit, builds it first. A tag is never skipped.
- **anything else** - does nothing.

Runs can overlap - the webhook of a push and `urbex apply`, or pushes
in quick succession - so a run waits for a busy Build, never builds a
commit whose image already exists, and only moves environments to
`main`'s current head: a slow build of an older push can't undo a newer
one. A tag pushed with git resolves to the commit it points to, annotated
or not.

It reads Forgejo's address and token from the `URBEX_*` variables.
`urbex release` and `urbex apply` also run it directly. Its source is
`platform/komodo/release.ts` in `urbex-cli`, with `release_logic.ts`.

### `urbex-reconcile` (Action)

A TypeScript script, run every minute (schedule `0 * * * * *`), that
looks after the environments whose applications use each other
([ADR-0031](../decisions/0031-readiness-between-stacks.md)). It deploys
again an application that is down, unhealthy, or has a version it could
not deploy, once what it uses is healthy, after a wait that gave up, a
provider that came back late, a change pushed while a provider was down,
a reboot of the node.

- It reads the graphs from the `URBEX_GRAPH_*` variables, and the
  containers only through `ListStackServices`, which carries no
  environment and so no secret.
- It only deploys, and never stops anything. A Stack on a server Komodo
  cannot reach, one being deployed, and one an operator stopped are left
  alone.
- A provider that restarted is unstable, and what uses it is not
  deployed until it stays up for two runs. A second restart within 10
  minutes is a crash loop; the run fails and sends an alert.
- Failed deploys of a Stack back off from 1 to 15 minutes; after 5 in a
  row its circuit opens for 10 minutes, and the run fails and sends an
  alert. A run starts at most 5 deploys, and 1 per server.
- Every run sends a line to Loki (`{source="urbex-reconcile"}`), and an
  error line per alert.

Komodo runs it as its system user `Action`, an admin; see
[ADR-0031](../decisions/0031-readiness-between-stacks.md#the-permissions-of-the-action).
Its sources are `platform/komodo/reconcile.ts` and
`reconcile_logic.ts` in `urbex-cli`.

### `urbex-deploy` (Action)

A TypeScript script that runs `urbex-gitops`, one run at a time. It runs
on every push to the GitOps repo's `main` (webhook), every 15 minutes
(schedule `0 */15 * * * *`), which catches anything a webhook missed, and
when `urbex` or `urbex-release` ask for a deploy.

- A run waits until `urbex-gitops` is idle and has been for 6 seconds:
  Komodo keeps a repo it has read for a few seconds, and would miss a
  commit pushed meanwhile.
- A run that finds a later one leaves the deploy to it: that run deploys
  the repo as it is then, with every commit before it. The variable
  `URBEX_DEPLOY_LATEST` says which run is the last.
- `urbex apply` and `urbex bootstrap` turn its webhook and schedule off
  while they deploy.

Its sources are `platform/komodo/deploy.ts` and `deploy_logic.ts` in
`urbex-cli`.

### `urbex-gitops` (Procedure)

One stage: *deploy if changed* on every Stack. Only `urbex-deploy` runs
it: its own webhook and schedule are off, because Komodo fails a run of a
Procedure that is already running (*Resource is busy*).

### Builds

Builder `urbex-komodo`, repo `<org>/<project>` branch `main`, image
`<project>-<service>` in `<gitea>/<org>`, tagged with the commit hash
only (no `latest`, no auto-incremented version), build arg
`SERVICE=<service>`. For the `go`, `java` and `python` runtimes a pre-build
step writes Urbex's Dockerfile next to the sources; for `docker`, the
build uses the project's. See [runtimes](manifest.md#runtimes).

#### Builds' memory

The steps of every build (`RUN` in the Dockerfile) share one memory
limit: the memory of Komodo's LXC less 768 MiB, kept for Komodo and what
runs next to it (half of it on an LXC under 1.5 GiB). With the LXC's
default 2 GiB, the builds have **1280 MiB**, and no swap; the LXC's
memory is [`resources.komodo.memory`](platform-config.md). A build that
needs more fails, and Komodo keeps answering. If several services of a
project build at the same time and one runs out of memory,
`urbex-release` builds it once more, alone.

The limit is the `MemoryMax` of the systemd slice `urbexbuild.slice` on
`urbex-komodo`, which the service `urbex-build-limit` sets when the LXC
starts and at each `urbex bootstrap`. `urbex-release` passes the slice to
Docker (`--cgroup-parent`) for each build it starts; other extra
arguments set by hand on a Build in Komodo stay.

What to do when it isn't enough:
[a build ran out of memory](../cookbook.md#a-build-ran-out-of-memory).

### Stacks

Server `<project>-<service>-<env>`; repo `<org>/gitops` branch `main`;
run directory `environments/<env>/<project>/<service>`; `version.env` as
an env file and `config.env`, `secrets.sops.env` as config files - a
change to any of the three, or to `compose.yaml`, redeploys the Stack.
A `runtime: java` application also has `urbex.defaults.env` as a config
file. An application that provides or uses something also has `urbex.env` and
`urbex.sops.env` as config files, and one that uses others has its
service `wait` in `ignore_services`, so that the wait, which exits once
its work is done, does not make the Stack look unhealthy.
Compose runs through `/opt/urbex/bin/urbex-compose`, which decrypts the
secrets. Nothing in a Stack's definition depends on what it deploys:
after `apply`, everything is a commit.

## Technitium

Unlike Cloudflare, these exist regardless of `cloudflare.accountId`/
`zoneId` - Technitium is part of the base platform
([ADR-0007](../decisions/0007-technitium-configurable-domain.md)). See
[ADR-0026](../decisions/0026-technitium-internal-dns-records.md) and
[ADR-0027](../decisions/0027-service-conventions.md).

| Resource | Name | Created by | Removed by |
|---|---|---|---|
| Admin API token | `urbex-cli` (of Technitium's admin user) | `urbex bootstrap` | `urbex teardown` (the LXC itself) |
| Zone (Primary) | `dns.zone`, by default `<cloudflare.name>.<domain>` (a zone named after `domain`, from an older urbex, is moved and deleted) | `urbex bootstrap` | `urbex teardown` (the LXC itself) |
| Forwarders (server setting) | `dns.forwarders`, by default `proxmox.network.dnsServers` or the gateway | `urbex bootstrap` | `urbex teardown` (the LXC itself) |
| A records, platform | `git`, `komodo`, `hooks`, `auth`, `dns`, `grafana`, `prometheus`, `loki`, `tunnel` (with Cloudflare) under the zone | `urbex bootstrap` | `urbex teardown` (the LXC itself) |
| A records, projects | `<service>.<env>.<project>.<zone>`, `<service>.<project>.<zone>` in prod - every declared service, whether or not it's `public: true` | `urbex apply <env>` | `urbex destroy <env>` only - removing a service from `urbex.yaml` leaves its record behind, like its Stack (see [known limitations](../known-limitations.md#projects-and-deploys)) |

## Cloudflare

Only with Cloudflare configured ([ADR-0022](../decisions/0022-cloudflare-tunnel-access-workers.md)).
Everything is named with the platform's `cloudflare.name` (`urbex`
below); DNS records carry the comment `managed by urbex`. Nothing else
on the account is ever changed: a DNS record of the same name that urbex
didn't create makes it stop instead.

| Resource | Name | Created by | Removed by |
|---|---|---|---|
| Tunnel (remotely managed) | `urbex-platform` | `urbex bootstrap` | `urbex teardown` |
| Tunnel routes, DNS CNAMEs | `auth-`, `git-`, `komodo-`, `hooks-`, `dns-`, `grafana-`, `prometheus-`, `loki-urbex.<domain>` (Prometheus' remote write and Loki's push paths answer 404) | `urbex bootstrap` | `urbex teardown` |
| Access login method | One-time PIN (if the organization had none) | `urbex bootstrap` | - |
| Access policy | `urbex-operators`: the `cloudflare.access.emails` | `urbex bootstrap` | `urbex teardown` |
| Access applications | `urbex-git`, `urbex-komodo`, `urbex-dns`, `urbex-grafana`, `urbex-prometheus`, `urbex-loki`, `urbex-auth-admin` (`/admin` of Keycloak's hostname), `urbex-auth-master` (`/realms/master`) | `urbex bootstrap` | `urbex teardown` |
| Tunnel routes, DNS CNAMEs of public services | `<service>[-staging]-<project>-urbex.<domain>` | `urbex apply <env>` | `urbex destroy <env>`, or `apply` once not public |
| Workers, custom domains | `urbex-<project>-web-<env>` at `[staging-]<project>-urbex.<domain>` | the web Stack (`apply`, deploys) | `urbex destroy <env>` |

Access is always set up before anything is routed: if it can't be,
nothing is published.

## What is safe to change by hand

- **Yes:** anything under `environments/` in the GitOps repo; tags and
  branches on project repos; old images in Forgejo; Komodo's UI for
  looking, running the Procedure, or redeploying a Stack.
- **Overwritten by the next `bootstrap` or `apply`:** the Action, the
  Procedure, Builds, Stacks, the `URBEX_*` variables. Change them in the
  CLI instead.
- **No:** deleting the `urbex-admin` users, the `urbex-cli` token or API
  key, or the onboarding key - the CLI and Komodo depend on them, and
  bootstrap only creates them when the credentials file has none.
