# ADR-0039: Hosts beyond Proxmox - nodes, an edge VPS, your own server, Hetzner Cloud, DigitalOcean

## Status

Proposed, for epic E3-bis
([urbforge/redemptor#32](https://github.com/urbforge/redemptor/issues/32),
[urbforge/urbex#24](https://github.com/urbforge/urbex/issues/24)).
Teg's direction (2026-12-15): the simplest solution now, in a
configuration schema that can grow later. Builds on
[ADR-0033](0033-vm-for-keyctl-mount-fuse.md) (a VM as a host) and
[ADR-0037](0037-groups-and-presets.md) (several applications on one
machine). Carries out [ADR-0035](0035-access-without-cloudflare.md)'s
"installing it from urbex comes later, with E3-bis": the public access
layer on a VPS that urbex manages.

## Context

Urbex runs only on a Proxmox node. That leaves out two groups:

- people without a Proxmox node: those who would rent a VPS or already
  have a server, and want "deploy" without running a home lab (the
  launch feedback of 2026-10-11; the Openship comparison of
  [urbforge/redemptor#29](https://github.com/urbforge/redemptor/issues/29));
- home labs that need a public edge other than Cloudflare's tunnel:
  behind CGNAT, with no public IP to forward ports to, or publishing
  what Cloudflare's terms restrict. Jellyfin and the *arr stack
  ([urbforge/urbex-cli#63](https://github.com/urbforge/urbex-cli/issues/63))
  stream video, which ADR-0037 keeps off the tunnel and on the LAN only.

Most of Urbex doesn't depend on Proxmox. Its unit is already "a Debian
13 machine with Docker and Komodo Periphery": an LXC, or a VM since
ADR-0033. What runs on it - Komodo and Compose, GitOps on Forgejo, SOPS,
Ansible's roles, Keycloak, Grafana, Technitium, the tunnel - doesn't know
what created the machine.

What depends on Proxmox:

- **Creating machines**: Terraform's Proxmox provider, the VMID and
  address ledger, urbex's LXC template (`urbex-template`), the pool.
- **Placement**: one machine per platform service, and per application
  per environment ([ADR-0009](0009-one-lxc-per-service-per-env.md)),
  each with its own LAN address. On Proxmox a machine costs little; on a
  cloud provider each one is billed.
- **The LAN**: the CLI reaches the platform's APIs and every machine's
  SSH on LAN addresses.
- **Storage**: named volumes as mount points or disks, the node's
  shares, vzdump to a PBS ([ADR-0036](0036-backups-and-restore.md)).

What the platform needs, measured on the test node:

| Part | Memory |
|---|---|
| Keycloak | ~800 MB |
| Observability (Prometheus, Grafana, Loki) | ~576 MB |
| Komodo | ~486 MB |
| Forgejo | ~310 MB |
| Technitium | ~273 MB |
| The tunnel | ~209 MB |
| **The whole platform** | **~2.7 GB** |
| Each application environment | ~200 MB, plus the application |

One 8 GB VPS fits the platform and several applications. Image builds
([ADR-0018](0018-image-build-komodo-gitea-registry.md)) run on the
platform too, and need headroom on the same host.

## Decision

### 1. Nodes: where machines are created

A **node** is where urbex creates machines, or the machine it is given.
Each node has a **provider** and **roles**:

| Provider | A node is | Its services run | Created by |
|---|---|---|---|
| `proxmox` | a hypervisor | one LXC or VM per service, as ADR-0009 says | Terraform, Proxmox provider |
| `servers` | one host you already have, over SSH | several services on the host: Docker limits, Caddy (point 3) | nobody: you list it |
| `hetzner`, `digitalocean` | one cloud VM | several services on the host, as `servers` | Terraform, the provider's own (`hcloud`, `digitalocean`) |

Roles: `platform` (the platform's services), `staging`, `prod` (the
projects' environments), `edge` (point 4). Whatever the provider, a
machine is a Debian 13 machine with Docker and Periphery, and Ansible
configures it.

```yaml
nodes:
  - name: home
    provider: proxmox
    roles: [platform, staging, prod]
    proxmox:                     # today's proxmox block, unchanged
      apiUrl: https://pve.example.com:8006/api2/json
      node: pve
      # ...
  - name: edge
    provider: hetzner            # or servers, with address
    roles: [edge]
    hetzner:
      location: fsn1
      serverType: cx23           # 2 vCPU, 4 GB
placement:
  services:                      # a platform service on another node than its role's
    keycloak: edge
  environments:                  # default: the node with the environment's role
    prod: home
```

- **Credentials** stay out of the file
  ([ADR-0012](0012-platform-config-and-credentials.md)):
  `hetznerToken`, `digitaloceanToken`, and the workspace's SSH key. A
  server's SSH user is `root`, or a user with passwordless `sudo`.
- **Today's files stay valid.** A file without `nodes` is one node,
  `proxmox`, with every role, from its top-level `proxmox` block, and
  per-service placement: what runs today.
- **In the CLI** a provider is an interface: create, resize and delete
  a machine, give it an address and a volume, list what exists. Proxmox
  is its first implementation. Komodo, the GitOps repo, Ansible's roles
  and the services' APIs don't change.
- **Proxmox-only**: `machine: lxc|vm` (other nodes are one host, so
  `machine` is refused there, as ADR-0033 said), pools, the node's
  shares as bind mounts, and the Proxmox backup layer.

### 2. Profiles: shorthand for one provider

For a platform on one provider, a **profile** generates `nodes` and
`placement`, as ADR-0037's presets expand into applications. `urbex
plan` prints what it generated:

```yaml
provider: hetzner
profile: minimal
hetzner: { location: fsn1, serverType: cx33 }   # 4 vCPU, 8 GB
```

| Profile | Generates | Cost (Hetzner, 2026-10) | Default for |
|---|---|---|---|
| `minimal` | one node with every role: the platform, staging and prod | ~EUR 7/month (one 8 GB VM) | `servers`, `hetzner`, `digitalocean` |
| `split` | three nodes: the platform, staging, prod | ~EUR 15-20/month | - |
| `per-service` | on Proxmox, one node with every role, a machine per service; elsewhere, a node per service | on a cloud, one VM each: ~10 for the platform and a small project | `proxmox` |

With `servers`, profiles don't apply: you list the servers as `nodes`,
with their `address` and roles.

### 3. A node that is one host

On a `servers`, `hetzner` or `digitalocean` node, several services
share one host:

- Each platform service and each application keeps its own Komodo
  Stack, folder in the GitOps repo, internal name and healthcheck. A
  host is an ADR-0037 group that spans projects and environments.
- **Ports.** Staging and prod of one application publish the same port,
  and so do Forgejo and Grafana (3000). Nothing publishes a host port
  except **one reverse proxy per host, Caddy**. `apply` configures it
  from the internal names (`api.staging.acme.urbex.example.com` -> the
  right container); the tunnel and the internal DNS point to it.
- **Sizing**: the host is the VM type. Applications' `resources` become
  Docker limits, and `apply` refuses a placement whose sum exceeds the
  host's memory, naming a bigger type. A node with the `platform` role
  needs 8 GB at least.
- **The network between hosts** of one provider: on `hetzner` and
  `digitalocean`, a private network Terraform creates (a Hetzner
  Network, a DigitalOcean VPC); on `servers`, `privateAddress`: a LAN, a
  provider's private network, or a VPN you run (your own Tailscale).
  Technitium keeps the internal names, on the private addresses.
- **From outside**: no public port but SSH (and the edge's 80 and 443,
  point 4). The provider's firewall opens 22, key-only, to the addresses
  in `access.sshFrom` (default anywhere, with a warning from `urbex
  doctor`). **The CLI reaches the platform's APIs through an SSH
  tunnel** to the platform's host, which it reaches anyway for Ansible.
- **The template**: a provider snapshot built by `urbex-template`'s
  Ansible roles (Docker, sops, the agents' images), rebuilt when missing
  or outdated, with hosts starting from the provider's Debian image and a
  warning meanwhile. On `servers`, the same roles run once on each host.
- **Storage**: named volumes on a provider's block volume (a Hetzner
  Volume), found by its serial as ADR-0033's VM disks are; on
  `servers`, a folder of the host. Shares only on `servers` (a folder of
  the host). Backups: ADR-0036's file layer to an S3 bucket only; there
  is no vzdump.

### 4. The first multi-provider case: a Proxmox node and one edge VPS

The one multi-provider shape v1 supports: a `proxmox` node at home with
the platform and the environments, and **one always-on `edge` node**, a
`hetzner` VM or a VPS of yours as `servers`.

**A hub-and-spoke tunnel, opened from home.** The home node dials the
edge: a WireGuard link that urbex manages, from the home node's tunnel
machine (`urbex-tunnel`, the one that runs `cloudflared` today) to the
edge's UDP port. CGNAT is fine; no port opens at home. Through it:

- **the published services**: the edge forwards each public hostname to
  its service at home. The edge reaches only those targets, never the
  rest of the home LAN: the home end of the tunnel allows the edge's
  address to the published targets and to the observability ingest, and
  nothing else;
- **the control plane**: Komodo at home reaches the edge's Periphery,
  Prometheus and Loki receive the edge's metrics and logs, and the CLI
  reaches the edge over SSH as it does any node.

**The public access layer on the edge**, ADR-0035's, now managed by
urbex instead of installed by hand. Recommended: **Caddy with
oauth2-proxy and CrowdSec**, ADR-0035's `proxy` mode moved to the edge:

- Caddy publishes the hostnames, with certificates from Let's Encrypt;
- oauth2-proxy with Keycloak sits in front of the consoles and of
  `access: platform` services;
- CrowdSec reads Caddy's logs and blocks abusers at the edge.

Alternative: ADR-0035's **Pangolin** server on the edge, with Newt at
home. It brings its own login screen, resources and tunnel, but it is a
second control plane with an API described only by its OpenAPI
document. Its tunnel carries the published services, not the control
plane, so Komodo and Prometheus would need a second tunnel.

**Always-on services, by placement** (optional, `placement.services`):

- **Keycloak**, with its database and its restic backups on the edge:
  logins work while home is down;
- a **status page or maintenance page** answering for home's services
  when home doesn't;
- **Healthchecks**
  ([urbforge/urbex-cli#151](https://github.com/urbforge/urbex-cli/issues/151)),
  watching home from outside.

The edge's size: the access layer fits a 2 GB VPS; with Keycloak and its
database, 4 GB (about EUR 4-7/month).

**Streaming.** An edge of your own is how Jellyfin, or another media
server, is reached from outside without Cloudflare: its video goes
through your VPS, under your provider's terms. ADR-0037's warning stays
for the `cloudflare` mode.

### 5. Rules for every placement

- **An application and its data stay on the same node.** A volume is
  never reached over the tunnel or the network between nodes.
- **Moving a service between nodes is an explicit command**: backup,
  restore on the new node, DNS, with the downtime shown by `plan`. It is
  never a side effect of `apply`: `apply` refuses a placement change for
  a service with data, and names the command.
- **Runtime-critical services are local to each node**: the DNS
  resolver (a Technitium on each node, the edge's a secondary of home's
  zone), the tunnel connector, and the images a node runs, kept on it
  (a restart never needs another node).
- **`urbex doctor` warns when prod depends at runtime on a less
  available node**: Keycloak on the edge means no logins while the VPS
  is down; prod at home means no service while home is down, behind an
  edge that stays up.
- **The client's real IP is forwarded**: `X-Forwarded-For` for HTTP,
  the PROXY protocol for TCP. Applications trust it only from the edge's
  tunnel address.
- **Wildcard certificates on the edge need DNS-01**: a token of the
  domain's DNS provider in `credentials.yaml`. Without one, each hostname
  gets its own certificate through HTTP-01.

### 6. Later: general multi-provider, written so the schema allows it

Several nodes on several providers - two Proxmox nodes, home and a
cloud provider both running environments, several edges - need a mesh
between them that urbex manages (WireGuard, or an overlay). That is a
later phase. `nodes`, `roles` and `placement` already describe it, so
the schema doesn't change when it comes.

v1 accepts:

- one `proxmox` node (today), with an optional `edge`;
- one provider among `servers`, `hetzner` and `digitalocean`, its nodes
  on one private network.

Anything else is refused by validation with a clear message, naming
the shapes v1 supports. Users who bring their own shared network (a
LAN, their own Tailscale) use `servers` with `privateAddress`.

### 7. Provider order

1. **`servers` and the edge** first: the edge for home labs (a VPS of
   yours), and your own servers for those without Proxmox. It builds
   the one-host node, Caddy, SSH access and the tunnel, which the cloud
   providers reuse.
2. **Hetzner Cloud**, as a provider and as an edge: the cheapest,
   popular with self-hosters, a mature Terraform provider (`hcloud`).
3. **DigitalOcean**: the same shape.
4. AWS, GCP and Azure later. They replace the roadmap's v2+ line "Cloud
   providers beyond Proxmox: Azure, GCP, AWS".

Proxmox stays a first-class provider: nothing changes for it.

### 8. Out of scope: Kubernetes

Managed Kubernetes is not a provider, now or in this epic:

- Komodo doesn't target Kubernetes. It would need Helm with Argo CD or
  Flux, an ingress and cert-manager: a second deploy model, which breaks
  "the same model in every environment".
- A managed control plane costs before any node: EKS's is ~USD 73/month,
  ten times the `minimal` profile.
- It could come later as a module for organizations with a cluster
  already ([urbforge/redemptor#16](https://github.com/urbforge/redemptor/issues/16));
  k3s, for multi-node high availability, later too.

## Alternatives

- **One provider per platform, no nodes** (this ADR's first draft):
  simpler today, but the edge VPS, and any later mix, would need a new
  schema.
- **Profiles only, no explicit nodes**: shorter files, but no way to
  place Keycloak on the edge or to describe your own servers.
- **Refuse port collisions on a shared host** instead of Caddy: no new
  service, but staging and prod of a web application never fit on one
  host, the point of `minimal`.
- **Traefik with Docker labels** instead of Caddy: it finds containers
  on its own, but its configuration lives in every Compose file; Caddy's
  is one file in the GitOps repo.
- **The CLI through Cloudflare Access or a VPN** instead of SSH:
  Cloudflare is optional, and a VPN is one more thing to install before
  the first `apply`.
- **cloud-init only** instead of a snapshot: no snapshot to store, but
  every new host waits for Docker and the images.

## Rationale

- Urbex's unit is already a Debian machine with Docker and Periphery.
  A provider below it reuses everything above it: the GitOps repo,
  Komodo, the roles, the services.
- `nodes` with roles is the smallest schema that holds today's node,
  the edge, single-provider profiles and a later mesh. Profiles keep the
  common case to two lines, and `plan` shows what they mean.
- The edge answers the home lab's real gaps - CGNAT, no Cloudflare,
  video - with a few euros a month, and keeps the platform at home. One
  tunnel opened from home, carrying only the published services and the
  control plane, keeps the LAN closed.
- Caddy, oauth2-proxy and CrowdSec are configuration urbex writes to the
  GitOps repo, like everything else; Caddy is the same proxy as on a
  shared host.
- Refusing other multi-provider shapes now, with a clear message, keeps
  v1 small without closing the door.

## Consequences

- `urbex.platform.yaml` gains `nodes` (each with `provider`, `roles` and
  the provider's block), `placement` (`services`, `environments`), and
  the shorthand `provider` + `profile`; without them it means one
  Proxmox node, per-service, as today. The platform-config reference,
  `urbex discover` and the `urbex init --platform` proposed in
  [urbforge/urbex#143](https://github.com/urbforge/urbex/pull/143)
  (ADR-0038) follow.
- New credentials: `hetznerToken`, `digitaloceanToken`, a DNS token for
  DNS-01 on the edge.
- New platform services, following
  [ADR-0027](0027-service-conventions.md): Caddy on each one-host node;
  on the edge Caddy, oauth2-proxy, CrowdSec and the tunnel's end.
  ADR-0035's `proxy` mode gets the edge as its place; its `pangolin`
  mode stays the hand-installed option.
- `docs/roadmap.md` gets the provider order (this PR).
- Once this ADR is accepted, the epic's issues are proposed under E3-bis
  (urbforge/redemptor#32):
  1. `nodes` and `placement` in the config, today's file as one node;
  2. the edge: the tunnel from home, Caddy, oauth2-proxy and CrowdSec,
     always-on services by placement;
  3. `servers` as a platform: one-host nodes, Caddy, SSH access;
  4. Hetzner Cloud, as an edge and a provider;
  5. DigitalOcean;
  6. moving a service between nodes.
- `docs/known-limitations.md` and `docs/status.md` change when the first
  piece lands, not now.
