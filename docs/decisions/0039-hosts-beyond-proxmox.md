# ADR-0039: Hosts beyond Proxmox - your own server, Hetzner Cloud, DigitalOcean

## Status

Proposed, for epic E3-bis
([urbforge/redemptor#32](https://github.com/urbforge/redemptor/issues/32),
[urbforge/urbex#24](https://github.com/urbforge/urbex/issues/24)).
Builds on [ADR-0033](0033-vm-for-keyctl-mount-fuse.md) (a VM as a host)
and [ADR-0037](0037-groups-and-presets.md) (several applications on one
machine).

## Context

Urbex runs only on a Proxmox node. People without one can't use it,
including those who would rent a VPS or already have a server: the
audience that wants "deploy" without running a home lab (the launch
feedback of 2026-10-11, and the Openship comparison of
[urbforge/redemptor#29](https://github.com/urbforge/redemptor/issues/29)).

Most of Urbex doesn't depend on Proxmox. Its unit is already "a Debian
13 machine with Docker and Komodo Periphery": an LXC today, a VM since
ADR-0033. What runs on it - Komodo and Compose, GitOps on Forgejo, SOPS,
Ansible's roles, Keycloak, Grafana, Technitium, the Cloudflare tunnel -
doesn't know what created the machine.

What depends on Proxmox:

- **Creating machines**: Terraform's Proxmox provider, the VMID and
  address ledger, urbex's LXC template (`urbex-template`, Docker, sops
  and the agents' images already in it), resource pools.
- **Placement**: one machine per platform service, and per application
  per environment ([ADR-0009](0009-one-lxc-per-service-per-env.md)),
  each with its own LAN address. On Proxmox a machine costs little; on a
  cloud provider each one is billed.
- **The LAN**: the CLI reaches the platform's APIs (the forge, Komodo,
  Technitium) and every machine's SSH on LAN addresses.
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

### 1. Hosts: what creates the machine is a provider

A machine stays a Debian 13 machine with Docker and Periphery. The
**provider** creates it, or is given it:

| Provider | A machine is | Created by | Then |
|---|---|---|---|
| `proxmox` (today, the default) | an LXC, or a VM with `machine: vm` | Terraform, Proxmox provider | Ansible |
| `servers` | a server you already have, reached over SSH | nobody: you list them | Ansible only |
| `hetzner`, then `digitalocean` | a cloud VM | Terraform, the provider's own (`hcloud`, `digitalocean`) | Ansible |

`urbex.platform.yaml` names one provider for the whole platform.
A missing `provider` means `proxmox`, so today's files stay valid:

```yaml
provider: hetzner          # proxmox (default) | servers | hetzner | digitalocean
placement:
  profile: minimal         # minimal | split | per-service (point 2)
hetzner:
  location: fsn1
  serverType: cx33         # 4 vCPU, 8 GB
  # network: 10.20.0.0/16  # the private network Urbex creates
```

```yaml
provider: servers
placement:
  profile: split
servers:
  - name: platform
    address: 203.0.113.10      # how the CLI reaches it over SSH
    privateAddress: 10.0.0.2   # how the machines reach each other
    roles: [platform]
  - name: staging
    address: 203.0.113.11
    privateAddress: 10.0.0.3
    roles: [staging]
  - name: prod
    address: 203.0.113.12
    privateAddress: 10.0.0.4
    roles: [prod]
```

- **Credentials** stay out of the file, as
  [ADR-0012](0012-platform-config-and-credentials.md) has it: the
  `hetznerToken`, the `digitaloceanToken`, and the SSH key the workspace
  already has. A server's SSH user is `root`, or a user with
  passwordless `sudo`.
- **In the CLI**, a provider is an interface: create, resize and delete
  a machine, give it an address and a volume, list what exists. Proxmox
  is its first implementation. Komodo, the GitOps repo, Ansible's roles
  and the services' APIs don't change.
- **One provider per platform.** A platform on Proxmox with production
  on Hetzner comes later, if asked: two networks to join, and two sets of
  credentials in every command.
- **What stays Proxmox-only**: `machine: lxc|vm` (every machine is a VM
  or a server elsewhere, as ADR-0033 said), resource pools, the node's
  shares as bind mounts, and the Proxmox backup layer.

### 2. Placement profiles

Where the platform and the environments run is a **profile**, in
`placement.profile`. A profile expands into the hosts and what each one
carries, as ADR-0037's presets expand into applications:

| Profile | Hosts | Cost (Hetzner, 2026-10) | Default for |
|---|---|---|---|
| `minimal` | one host: the platform, staging and prod | ~EUR 7/month (one 8 GB VM) | `servers`, `hetzner`, `digitalocean` |
| `split` | three hosts: the platform, staging, prod | ~EUR 15-20/month | - |
| `per-service` | one machine per platform service, and per application per environment (ADR-0009) | one VM each: ~10 VMs for the platform and a small project | `proxmox` |

- With `servers`, each server's `roles` say what it carries, and the
  profile only checks that every role has a host: `minimal` is one
  server with `roles: [platform, staging, prod]`.
- On a host that carries several things, each platform service and each
  application keeps its own Komodo Stack, folder in the GitOps repo,
  internal name and healthcheck. That is what an ADR-0037 group already
  is: **a host is a group** that spans projects and environments.
- **Ports.** Staging and prod of the same application on one host publish
  the same port, and so do Forgejo and Grafana (3000). On a shared host
  nothing publishes a host port except a **reverse proxy per host,
  Caddy**. `apply` configures it from the internal names
  (`api.staging.acme.urbex.example.com` -> the right container). The
  tunnel and the internal DNS point to it.
- **Sizing**: a host's resources are the provider's VM type, not the sum
  of its applications'. Applications' `resources` become Docker limits
  on the host, and `apply` refuses a placement whose sum exceeds the
  host's memory, naming a bigger type. `minimal` asks for 8 GB at least.
- Applications' `lxc:` groups (ADR-0037) are a Proxmox placement. On a
  shared host they are accepted and change nothing: every application
  of the environment is already on the same host.

Alternatives:

- **Refuse port collisions** instead of a proxy, as ADR-0037 does inside
  a group: no new service, but staging and prod of any web application
  never fit on one host, which is the whole point of `minimal`.
- **Traefik with Docker labels** instead of Caddy: it finds containers
  on its own, but its configuration lives in every Compose file. Caddy's
  is one file `apply` writes and Komodo deploys, like every other
  configuration in the GitOps repo.
- **Only explicit hosts**, without profiles: what `servers` does. For
  cloud providers a profile saves listing hosts that Urbex creates
  anyway.

### 3. The network and the operator's access

There is no LAN on a VPS.

- **Between machines**: on `hetzner` and `digitalocean`, Terraform
  creates a private network (a Hetzner Network, a DigitalOcean VPC), and
  `network.cidr` is that network. With `servers`, `privateAddress` is
  how they reach each other: a LAN, a provider's private network, or a
  VPN you run. Servers that reach each other only over the internet are
  not supported, except as one host (`minimal`). Technitium keeps the
  internal names, on the private addresses.
- **From outside**: no public port but SSH. Users reach public services
  through the Cloudflare tunnel ([ADR-0022](0022-cloudflare-tunnel-access-workers.md)),
  or through one of [ADR-0035](0035-access-without-cloudflare.md)'s
  modes without Cloudflare. A cloud host gets the provider's firewall
  with only port 22 open, key-only, from the addresses in
  `access.sshFrom` (default anywhere, with a warning from `urbex doctor`).
- **The CLI reaches the platform's APIs through SSH**: the forge,
  Komodo and Technitium answer on the private network, and the CLI opens
  an SSH tunnel through the platform's host, which it reaches anyway for
  Ansible. Nothing of the platform is public, and nothing new is needed
  on the operator's machine.

Alternatives for the CLI's access: Cloudflare Access with a service
token (needs Cloudflare, which is optional), or a VPN to the private
network (one more thing to install before the first `apply`).

### 4. Provider order

1. **`servers`** first: every provider, bare metal and mini PCs at once,
   with no Terraform. It also proves the shared host, the proxy and the
   SSH access that the cloud providers need.
2. **Hetzner Cloud**: the cheapest, popular with self-hosters, a mature
   Terraform provider (`hcloud`), private networks and volumes.
3. **DigitalOcean**: the same shape (droplets, VPC, volumes, snapshots).
4. AWS, GCP and Azure later. They replace the roadmap's v2+ line "Cloud
   providers beyond Proxmox: Azure, GCP, AWS".

Proxmox stays a first-class provider: nothing changes for it.

### 5. The template on a VPS

`urbex-template` saves the same installs on every LXC: Docker, sops,
the agents' images. On a cloud provider:

- **A provider snapshot, built by the same Ansible roles**: `apply`
  creates a VM from the provider's Debian 13 image, runs the template's
  roles, snapshots it as `urbex-template-<cli version>`, and deletes
  the VM. New hosts start from the snapshot. As with the LXC template,
  a missing or outdated snapshot is rebuilt, and meanwhile hosts start
  from Debian with a warning.
- **On `servers`**, there is no template: the template's roles run on
  each server, once.
- Alternative: **cloud-init only**, the provider's Debian image and the
  roles on first boot. It works on every provider and costs no snapshot
  storage, but every new host waits for Docker and the images. With
  `minimal` that is one host, so it matters less; with `split` and
  `per-service` it is every host.

### 6. Storage and backups

- **Named volumes**: a provider's block volume (a Hetzner Volume, a
  DigitalOcean Volume) attached to the host, found by its serial and
  mounted as ADR-0033's VM disks are. On `servers`, a folder of the host
  (`/var/lib/urbex/volumes/<...>`).
- **Shares**: folders of the host on `servers`; on cloud providers, not
  in the first version.
- **Backups**: the file layer of ADR-0036, to an S3 bucket, is the only
  layer: there is no vzdump. The provider's own backups or snapshots of
  a VM are left to the operator, and `urbex doctor` says so.

### 7. Out of scope: Kubernetes

Managed Kubernetes is not a provider, now or in this epic:

- Komodo doesn't target Kubernetes. It would need Helm with Argo CD or
  Flux, an ingress and cert-manager: a second deploy model, which breaks
  "the same model in every environment".
- A managed control plane costs before any node: EKS's is ~USD 73/month,
  ten times the `minimal` profile.
- It could come later as a module for organizations with a cluster
  already ([urbforge/redemptor#16](https://github.com/urbforge/redemptor/issues/16)).
  k3s, for multi-node high availability, later too.

## Rationale

- Urbex's unit is already a Debian machine with Docker and Periphery.
  Making the provider replaceable below it reuses everything above it:
  the GitOps repo, Komodo, the roles, the services.
- `servers` first reaches the largest audience for the least code, and
  builds what the cloud providers need: a shared host, its proxy,
  access over SSH.
- A profile keeps the first setup to one word, and expands into hosts
  as presets expand into applications, so `plan` can show what it means.
- One reverse proxy per shared host is the smallest change that lets
  staging, prod and the platform share one VM. Caddy's configuration in
  the GitOps repo follows the rule that the repo says what runs.
- SSH as the only way in keeps the platform private without Cloudflare
  or a VPN, and the CLI already needs it.

## Consequences

- `urbex.platform.yaml` gains `provider`, `placement.profile`, and one
  block per provider (`servers`, `hetzner`, `digitalocean`); without
  them it means Proxmox and `per-service`, as today. The platform-config
  reference, `urbex discover` and the `urbex init --platform` proposed
  in [urbforge/urbex#143](https://github.com/urbforge/urbex/pull/143)
  (ADR-0038) follow.
- New credentials `hetznerToken` and `digitaloceanToken`, documented in
  the credentials reference.
- On a shared host, a new platform service per host, Caddy, following
  [ADR-0027](0027-service-conventions.md): kind `platform`, deployed by
  Komodo, in Grafana.
- `docs/roadmap.md` gets the provider order (this PR).
- Once this ADR is accepted, the epic's issues are proposed under E3-bis
  (urbforge/redemptor#32):
  1. bring-your-own server (`servers`, the shared host, Caddy, SSH
     access);
  2. Hetzner Cloud (`hcloud`, private network, volumes, snapshot);
  3. DigitalOcean.
- `docs/known-limitations.md` and `docs/status.md` change when the first
  provider lands, not now.
