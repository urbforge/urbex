# Manifest reference (`urbex.yaml`)

`urbex.yaml` lives at the root of a project's repo and describes the
project: its services, how they are built, the port and healthcheck of
each. It is validated by `urbex validate`, also
[in CI](../cookbook.md#check-urbexyaml-in-ci), against
[`schemas/urbex.schema.json`](../../schemas/urbex.schema.json) and read by
`plan`, `apply`, `deploy`, `release`, `promote`, `secret`, and `status`
from the working copy they run in.

What differs **per environment** - which version runs, configuration,
secrets - is not here but in the [GitOps repo](gitops-repo.md).

- [Full example](#full-example)
- [Top level](#top-level)
- [`services[]`](#services)
- [Runtimes](#runtimes)
- [Applications from published images](#applications-from-published-images)
- [Volumes](#volumes)
- [Linked applications](#linked-applications)
- [`frontend`](#frontend)
- [`domain`, `observability.metrics`, `email`](#declared-not-yet-acted-on)
- [What changes take effect how](#what-changes-take-effect-how)

## Full example

```yaml
apiVersion: urbex/v1
project: acme-app

services:
  - name: api
    runtime: go
    port: 8080
    healthcheck: /healthz
    resources:
      cpu: 2
      memory: 2Gi
      disk: 10Gi
    env:
      staging:
        LOG_LEVEL: debug
      prod:
        LOG_LEVEL: info

  - name: web
    runtime: docker
    dockerfile: ./web/Dockerfile
    port: 3000
    healthcheck: /health

frontend:
  type: web
  provider: cloudflare-pages
  buildCommand: npm run build
  outputDir: dist
```

## Top level

| Field | Type | Required | Meaning |
|---|---|---|---|
| `apiVersion` | `urbex/v1` | yes | Manifest format version. |
| `project` | string | yes | The project's name on the platform: 3-40 characters, lowercase letters, digits, `-`, starting with a letter. It names the repo on Forgejo, the LXCs, the images, and the folders in the GitOps repo, so changing it means a new project. |
| `services` | list | one of `services` or `frontend` | The services to build and run. At least one if present. |
| `environments` | `[staging, prod]` or `[prod]` | `[staging, prod]` | The environments of the stack. With `[prod]` the stack runs in production only: `urbex apply staging` is refused, and `urbex release` and `urbex promote` do not apply, since versions are set in production directly with `urbex deploy prod` ([ADR-0028](../decisions/0028-application-model.md)). |
| `frontend` | object | | See [`frontend`](#frontend). |
| `observability.logs` | boolean | `true` | Ship the services' logs to the platform's Loki ([ADR-0023](../decisions/0023-service-logs-to-loki.md)); `false` removes the log agent from the project's LXCs. |
| `domain`, `observability.metrics`, `email` | object | | Validated, [not acted on yet](#declared-not-yet-acted-on). |

Unknown fields are errors.

## `services[]`

Each service gets, per environment, its own LXC
(`<project>-<service>-<env>`), its own Komodo Build
(`<project>-<service>`, shared by the environments), its own image
(`<registry>/<org>/<project>-<service>`), and its own folder in the
GitOps repo. An application from a published image has neither a Build
nor an image of its own: its LXC pulls the image it declares (see
[applications from published images](#applications-from-published-images)).

| Field | Type | Default | Meaning |
|---|---|---|---|
| `name` | string | required | 2-40 characters, lowercase letters, digits, `-`, starting with a letter. Unique in the project; not `web` with a web `frontend`, which is deployed under that name. |
| `runtime` | `go`, `java`, `python`, `docker` | required (without `image`) | How the image is built - see [runtimes](#runtimes). |
| `image` | image reference without tag | required (without `runtime`) | A published image to run instead of building one, such as `docker.io/library/postgres` or `ghcr.io/immich-app/immich-server`. A name without a registry refers to Docker Hub. Only public images are supported. |
| `version` | image tag | required with `image` | The tag to run, such as `17.6`. Each environment runs the digest this tag pointed to when it was resolved, recorded in its `version.env`, until `urbex deploy` resolves it again. |
| `dockerfile` | path | required with `docker` | Path of the Dockerfile from the repo root; its directory is the build context. Ignored for other runtimes. |
| `public` | boolean | `false` | Publish the service on the internet through the platform's Cloudflare Tunnel, at `<service>-<project>-urbex.<domain>` (prod) and `<service>-staging-<project>-urbex.<domain>` (staging). Its own auth is its gate. Needs Cloudflare in the [platform config](platform-config.md#public-hostnames); with `cloudflare.quickTunnel` the address is a temporary `*.trycloudflare.com` one instead. |
| `port` | 1-65535 | required with `runtime` | The port the service listens on. The container gets `PORT` set to it, and it is published on the LXC's IP at the same number. An application from a published image may omit it; if it declares one, the port is published in the same way, but `PORT` is not set, since such an image reads its own variables. `public` and `healthcheck` require a port. |
| `healthcheck` | HTTP path, or `tcp` | none | What tells that the service is healthy, checked every 30 s from inside the container. **An HTTP path**: a GET - `wget -q -O /dev/null http://localhost:<port><path>`, or `curl -fsS` when the image has no `wget` (an endpoint may refuse `HEAD`); an image with neither (or without a shell, such as a distroless one) can't be probed, and Docker's health log says so. **`tcp`**: something listens on `port` - for a service that doesn't speak HTTP, or whose health path asks for credentials; the image needs a shell and nothing else, so a distroless one can't be probed this way either. It says less than a path: use a path when there is one. Three failures mark the container unhealthy, and `urbex` waits for healthy. Without it, a running container counts. |
| `volumes` | list | | What the application keeps: named volumes and shares, mounted in the container. See [volumes](#volumes). |
| `devices` | list of paths under `/dev` | | Device files of the machine the container gets, such as `/dev/net/tun` for a VPN client. An LXC gets them once the operator binds them from the node. See [devices](#devices). |
| `provides` | `postgres` | none | The interface the application implements, so that Urbex configures it and passes its connection to the applications that use it. See [linked applications](#linked-applications). |
| `uses` | list of names | | The applications of the stack this one needs. Its Stack waits until they are healthy before it starts, and it gets their connection. See [linked applications](#linked-applications). |
| `ready_within` | `<n>s` or `<n>m` | `60s` | How long the application may take to be healthy after it starts. The applications that use it wait for it that long, and after a reboot Proxmox waits that long, up to 5 minutes, before it starts their LXCs. |
| `lxc` | group name | none | The machine the application shares with the applications of the stack that name the same group, one per environment (`<project>-<lxc>-<env>`). Same rules as `name`. See [LXC groups](#lxc-groups). |
| `network` | name of an application | none | An application of the same group whose network this one joins, as qBittorrent joins Gluetun's: it has no network of its own, and starts once the other is healthy. See [a shared network](#a-shared-network). |
| `capabilities` | `[NET_ADMIN]` | none | Linux capabilities the container gets beyond Docker's defaults: `NET_ADMIN`, which a VPN client needs. |
| `machine` | `lxc`, `vm` | `lxc` | What the application runs on: an unprivileged LXC, or a VM in the platform's pool for what an LXC can't do without root - the `keyctl`, `mount` or `fuse` features. See [machine](#machine). |
| `resources.cpu` | integer ≥ 1 | `1` | Cores of the LXC or VM. |
| `resources.memory` | `<n>Mi` or `<n>Gi` | `1Gi` | Memory of the LXC or VM. A VM gets at least `1Gi`, and gives back what it doesn't use down to half of it (ballooning). |
| `resources.disk` | `<n>Mi` or `<n>Gi` | `5Gi`, `8Gi` for a VM | Root disk of the LXC or VM, rounded up to whole GiB. A VM's is at least `5Gi`, the size of its template. A disk only grows: with a smaller size the machine keeps the one it has, and `plan` and `apply` say so. |
| `env.staging`, `env.prod` | map of strings | | Configuration of the service in that environment. `urbex apply` writes it to the service's `config.env` in the GitOps repo, and brings later changes there; a value edited there by hand is kept ([`config.env`](gitops-repo.md#configenv)). Never put secrets here - use `urbex secret`. |
| `auth.keycloak` | boolean | `false` | The service authenticates users with Keycloak: it gets `KEYCLOAK_REALM`, `KEYCLOAK_ISSUER` and `KEYCLOAK_JWKS_URL` (its environment's realm, the issuer the tokens carry, the signing keys) to validate tokens ([ADR-0024](../decisions/0024-keycloak-realm-per-environment.md)). |
| `auth.roles` | list | | Realm roles the service checks: created in each environment's realm (`<project>-<env>`); in staging, a test user per role (`test-<role>`, see `urbex users`). |

## Machine

Every application runs in an unprivileged LXC unless it says
`machine: vm` ([ADR-0033](../decisions/0033-vm-for-keyctl-mount-fuse.md)):

```yaml
services:
  - name: backup
    image: rclone/rclone
    version: "1.76"
    machine: vm
```

An LXC is enough for almost every application, Docker included. A VM is
for what an unprivileged LXC can't get without `root@pam`: the `keyctl`,
`mount` (NFS or SMB from inside the machine) or `fuse` features (rclone
mounts, sshfs, some backup tools). It has its own kernel, so it can do
all of that with nothing asked of the Proxmox node.

A VM is a linked clone of urbex's VM template, which `urbex apply` builds
the first time an application asks for one, from the cloud image named
by [`proxmox.vmImage`](platform-config.md#a-vm-image) in the platform
config. It is otherwise like an LXC: its own VMID and IP from the
allocation ledger, Docker and Komodo Periphery, a record in the internal
DNS zone, its logs and resources in Grafana, and its Stack deployed by
Komodo. `apply` names the applications that run in a VM.

It costs more: about 300-400 MB of memory more than an LXC (a kernel and
its page cache) and a boot of tens of seconds instead of a few. Ask for
one only when the application needs it.

- **Switching** an application between `lxc` and `vm` replaces its
  machine: `urbex apply` deletes the old one and creates the new one.
  It refuses to for a machine with named volumes, even with
  `--delete-data`.
- **Named volumes** are disks of the VM, mounted where an LXC mounts
  them: see [volumes](#volumes).
- **Devices**: a VM has its own `/dev/net/tun`, so an application in a
  VM needs no command on the node for it. See [devices](#devices).
- **Not yet in a VM:** shares. `urbex apply` refuses an application with
  `machine: vm` that declares one; the VM will mount them itself over
  NFS or SMB ([urbforge/urbex-cli#83](https://github.com/urbforge/urbex-cli/issues/83)).

## Runtimes

For `go`, `java`, and `python`, Urbex supplies the Dockerfile; the
project only follows a convention. Builds run on the Komodo LXC from the
project's repo at the pushed commit.

| Runtime | Build | Image | Start |
|---|---|---|---|
| `go` | `golang:1.26`: `go build ./cmd/<service>` if that directory exists, else `go build .` at the module root (`go.mod` at the repo root) | `alpine:3.22`, non-root | the binary |
| `python` | `python:3.12-slim`: `pip install -r requirements.txt` if present | same, with `wget`, non-root | `python main.py` |
| `java` | `maven:3.9-eclipse-temurin-21`: `./gradlew build -x test` if `gradlew` exists, else `./mvnw` or `mvn -DskipTests package` | `eclipse-temurin:21-jre`, with `wget`, non-root | `java -jar` on the built jar (from `target/` or `build/libs/`, excluding `-plain`, `-sources`, `-javadoc`) |
| `docker` | `docker build` of `dockerfile`, with its directory as context | yours | yours |

In every case:

- the service must listen on `$PORT`;
- the build gets `--build-arg SERVICE=<service name>`;
- with an HTTP `healthcheck`, the image must contain `wget` or `curl` (Urbex's have `wget`); with `tcp`, a shell;
- there is one image per commit of `main`, tagged with the commit's short
  hash, plus one tag per release (`1.4.2`) on the same image.

### Java memory

In Docker on an LXC the JVM sees no memory limit of its own, and would
size its heap on the Proxmox node's memory. So Urbex tells a `runtime:
java` application's JVM how much it has: `-XX:MaxRAM` set to the
application's `resources.memory` less 256 MiB (at least half of it), in
`JDK_JAVA_OPTIONS`, from its
[`urbex.defaults.env`](gitops-repo.md#urbexdefaultsenv). The JVM's
default percentages apply to it: with the default 1 GiB, `MaxRAM` is
768 MiB and the heap at most 192 MiB.

- For a bigger heap, raise `resources.memory`, or set the JVM's own
  flags: `-Xmx` or `-XX:MaxRAMPercentage` in `JAVA_TOOL_OPTIONS`, in
  `config.env`. Keep `-XX:-UseBASE64Intrinsics` in it: the image sets
  it there, and your value replaces the image's.
- To set `JDK_JAVA_OPTIONS` yourself, put it in `config.env`: it
  replaces Urbex's, `MaxRAM` included.

## Applications from published images

An application can run a published image, pulled as it is, instead of
an image built from the project's repository
([ADR-0028](../decisions/0028-application-model.md)):

```yaml
apiVersion: urbex/v1
project: acme-site
environments: [prod]

services:
  - name: web
    image: docker.io/library/nginx
    version: "1.31"
    port: 80
```

On the first `urbex apply` of an environment, the tag in `version` is
resolved, through the registry, to the digest of the image it refers to
at that moment. The environment records both in its `version.env`
(`VERSION=1.31@sha256:...`) and runs that digest. A new prod of a stack
with staging is the exception: it takes the tag and digest that staging
runs, if staging has them, so that production never runs a digest
staging has not run. The digest remains in
place when the tag is later moved by its publisher; it changes only
through `urbex deploy <env> --update`, which resolves the tag again,
through `urbex deploy <env> --app <name> --version <tag>`, which pins
another tag, and through `urbex promote`, which copies to production the
digest that staging runs. The [CLI reference](cli.md#urbex-deploy)
describes these forms.

Changing `version` in `urbex.yaml` therefore changes nothing by itself:
`urbex apply` reports the difference, and `urbex deploy <env> --app
<name> --update` applies it. In the opposite direction, `urbex deploy
<env> --app <name> --version <tag>` writes the new tag into `version`
when the environment is the first one of the stack, as the [CLI
reference](cli.md#urbex-deploy) describes.

An application from a published image is never built and never follows
`main`. A stack may combine such applications with services built from
source: `urbex release` and the builds concern the latter only, while
`urbex promote` moves both, the releases of the services built from
source and the digests of the applications from images.

The image must be reachable without credentials: a registry that
requires authentication is refused when the tag is resolved.

## LXC groups

By default each application has a machine of its own per environment.
Applications of one stack that name the same `lxc` share one instead
([ADR-0037](../decisions/0037-groups-and-presets.md)):

```yaml
services:
  - name: sonarr
    image: lscr.io/linuxserver/sonarr
    version: "4"
    port: 8989
    lxc: arr
  - name: radarr
    image: lscr.io/linuxserver/radarr
    version: "5"
    port: 7878
    lxc: arr
  - name: jellyfin
    image: docker.io/jellyfin/jellyfin
    version: "10.11"
    port: 8096
```

`media-arr-prod` runs Sonarr and Radarr; `media-jellyfin-prod`, Jellyfin.

- **The group is the machine**: one LXC (or VM), one address, one Komodo
  Server, one telemetry agent. Its cores, memory and root disk are the
  sum of its applications' `resources`; its volumes and shares are all of
  theirs. The machine's own metrics carry the group's name as `service`.
- **Taking an application out** gives back its cores and memory, not its
  disk: the machine keeps the size it has, and an application added later
  grows it only if the new sum is larger. The others keep running, with
  no restart. With named volumes it needs `--delete-data`, which empties
  them: the empty volumes stay on the machine until it is destroyed.
- **Each application keeps** its own Komodo Stack, folder in the GitOps
  repo, internal name (all pointing to the group's address), port,
  healthcheck and version. Their containers' logs and metrics carry their
  own name.
- **Refused by `urbex apply`**: two applications of a group publishing
  the same port; `lxc` and `vm` in one group; a group named after an
  application that isn't in it. With a Quick Tunnel, one public
  application per machine.
- **Moving an application** to another group, into one or out of one is
  a replacement: without named volumes it moves; with them `apply`
  refuses and names them. `--delete-data` starts it on its new machine
  with empty volumes, and the old ones stay where they are until that
  machine is destroyed. Back the data up first.

### A shared network

An application of a group can join another's network, the way a
download client goes through a VPN client
([urbforge/urbex-cli#139](https://github.com/urbforge/urbex-cli/issues/139)):

```yaml
services:
  - name: gluetun
    image: docker.io/qmcgaw/gluetun
    version: v3.40.0
    port: 8000                  # its control server
    healthcheck: /v1/publicip/ip
    lxc: download
    capabilities: [NET_ADMIN]
    devices: [/dev/net/tun]
  - name: qbittorrent
    image: lscr.io/linuxserver/qbittorrent
    version: "5.1"
    port: 8080
    lxc: download
    network: gluetun
```

- **One network, held by `net`**: Gluetun's Stack gets a `net` service,
  a container that only holds the network. Gluetun and qBittorrent both
  join it (`network_mode:`), so everything qBittorrent sends goes where
  Gluetun's rules send it, and nothing gets out while Gluetun is down.
- **Ports on `net`**: `net` publishes 8000 and 8080 on the group's
  address, where both applications' internal names point.
- **It uses the other**: `network` implies `uses`, so qBittorrent's Stack
  starts once Gluetun is healthy. Gluetun needs a `port` and a
  `healthcheck`, as any application others use.
- **Gluetun can be recreated**, with a new version for instance, without
  qBittorrent noticing: the network is `net`'s. When `net` itself starts
  again, as after a reboot of the node, a `rejoin` service in Gluetun's
  Stack restarts Gluetun and qBittorrent onto it.
- **Refused**: joining an application outside the group, or one that
  joins another itself; a provider (`provides`) joining one.

The VPN provider's credentials are secrets of Gluetun's
(`urbex secret set prod gluetun WIREGUARD_PRIVATE_KEY`), never in
`urbex.yaml`. An unprivileged LXC gets `/dev/net/tun` from the operator
([devices](#devices)).

## Volumes

An application keeps data in volumes, mounted into its container at
`path` ([ADR-0028](../decisions/0028-application-model.md)):

```yaml
services:
  - name: jellyfin
    image: jellyfin/jellyfin
    version: "10.11.11"
    port: 8096
    volumes:
      - { name: config, path: /config, size: 5Gi }
      - { share: media, path: /media, readOnly: true }
```

| Field | Type | Default | Meaning |
|---|---|---|---|
| `name` | string | one of `name` or `share` | A named volume: 2-40 characters, lowercase letters, digits, `-`. Unique in the application. |
| `share` | string | one of `name` or `share` | A share of the platform, declared in [`storage.shares`](platform-config.md#shares) of `urbex.platform.yaml`. |
| `path` | absolute path | required | Where the container sees it. Two volumes of an application can't have the same path. |
| `size` | `<n>Mi` or `<n>Gi` | `10Gi` | Size of a named volume, rounded up to whole GiB. Not for a share. |
| `readOnly` | boolean | `false` | Mounts the share read-only. Not for a named volume. |
| `backup` | boolean | `true` | Whether the backups' file layer copies the named volume ([below](#backup)): `false` for what can be rebuilt, such as a cache. Not for a share, which the backups never copy. |

A **named volume** is a mount point of the application's LXC on the
platform's storage (`proxmox.storagePool`). It is mounted on the LXC at
`/srv/volumes/<application>/<name>` (the application is in the path, so
that applications sharing an LXC can each have a volume of the same
name) and, in the container, is a Docker named volume on that folder:
as for any named volume, Docker fills it the first time with what the
image keeps at `path`, owners included, so an image that doesn't run as
root (Grafana, Prometheus) can write to it; on an ext4 storage such
as `local-lvm`, `apply` first removes the new volume's empty
`lost+found`, which would keep Docker from filling it. `urbex
apply` creates it with `backup=1`, so that Proxmox's backups (vzdump) of
the LXC include it, and grows it when `size` grows. It can't be shrunk:
`apply` refuses a smaller `size`. The data stays across redeploys,
updates, re-applies and changes of the LXC's `resources`, which are made
in place. A change that would make Terraform replace the LXC is refused
by `apply`, since Proxmox deletes an LXC's volumes with it (see [known
limitations](../known-limitations.md)). `urbex destroy` deletes the
volumes only with `--delete-data`. So does `urbex apply` for an
application removed from `urbex.yaml`: without the flag it refuses, since
Terraform deletes the LXC and Proxmox its volumes; on the machine of an
[LXC group](#lxc-groups), which stays, `apply` empties them. A volume removed from
`urbex.yaml` is no longer mounted in the container, but stays on the LXC
until `urbex destroy --delete-data`.

In a **VM** ([`machine: vm`](#machine)) a named volume is a disk of the
VM instead, on the same storage, with `backup=1`, and the serial
`<application>-<name>` (cut to Proxmox's 20 characters with a hash when
longer), by which the VM finds it whatever its order. `urbex apply`
plugs it in while the VM runs; Ansible formats it ext4 the first time
and mounts it with a systemd unit, by its filesystem's UUID, at the same
`/srv/volumes/<application>/<name>`, before Docker starts. Everything
else holds as for an LXC: Docker fills it from the image, it grows when
`size` grows (the disk, then the filesystem, online), it can't shrink,
and it goes only with `--delete-data`. Switching an application with
named volumes between `lxc` and `vm` is refused.

A **share** is a folder of the Proxmox node that exists outside Urbex,
such as a NAS's media library. The operator declares it once in
`urbex.platform.yaml`, and every application that names it mounts it, at
`/srv/shares/<share>` on its LXC. `urbex plan` and `urbex apply` refuse
a share the platform doesn't declare. Binding a folder of the node into an
LXC needs `root@pam`, which an API token never has, so the operator
binds it. In a group (`lxc: <group>`), a share is one mount point of
the group's LXC, whichever of its applications name it: one command,
read-only on the LXC only if every one of them only reads it (each
container still binds it read-only when it asks). Until an application's LXC has its shares, `urbex apply`
prints the commands to run on the node, deploys the rest of the stack
without that application, and exits with an error:

```
Some applications need shares or devices their LXC doesn't have yet. Binding a folder or a device of the Proxmox node to an LXC needs root@pam: on the node, as root, run
  pct set 9112 -mp1 /mnt/pve/nas/media,mp=/srv/shares/media,ro=1
Then run 'urbex apply prod' again.
not deployed until what they keep is mounted: jellyfin
```

A mount point Proxmox can't mount into a running LXC at once stays
pending until the LXC restarts: `apply` restarts it once, saying so
first, and with it the containers on it. An application never starts
before its volumes and shares are mounted: a named volume's container refuses to start
without its folder, and one started without a share would write to the
LXC's own disk. If one is still not mounted after the
restart, `apply` leaves that application out, names it and the volumes,
and exits with an error; the next `apply` tries again. Urbex never
deletes a share.

### Backup

With the platform's file layer of the backups on
([`backups.files`](platform-config.md#backups),
[ADR-0036](../decisions/0036-backups-and-restore.md)), the daily backup
run copies each application's named volumes with restic, and
`urbex restore <env>` puts them back
([reference](cli.md#an-environments-data-from-the-file-layer)). Two
fields shape what it copies:

```yaml
services:
  - name: files
    image: docker.io/library/caddy
    version: "2.10"
    port: 80
    backup:
      before: date > /data/flushed
    volumes:
      - { name: data, path: /data }
      - { name: cache, path: /cache, backup: false }
```

| Field | Type | Default | Meaning |
|---|---|---|---|
| `backup.before` | string | none | A command run in the application's container, with `sh -c`, before its volumes are copied: a flush to disk, a dump of its own into a volume. If it fails, the run reports it and copies the volumes anyway. |
| `volumes[].backup` | boolean | `true` | `false` leaves the named volume out of the copies. |

A PostgreSQL (`provides: postgres`) is always copied as its dumps - one
per database, taken by the backup run just before - never as its live
data directory, and restored from them: nothing to set.

## Devices

`devices` gives the application's container device files of its
machine, passed as they are (`devices:` in its compose file):

```yaml
services:
  - name: gluetun
    image: qmcgaw/gluetun
    version: v3.40.0
    devices: [/dev/net/tun]
```

Each is a path under `/dev`, named once. An unprivileged LXC sees a
device of the node only once it is passed to it, and passing one needs
`root@pam`, as binding a share does, so the operator does it, with
`pct set <vmid> -dev<n> <path>` (Proxmox VE 8.1 or later). Until an
application's LXC has its devices, `urbex apply` prints the commands,
deploys the rest of the stack without that application, and exits with
an error, as for a [share](#volumes):

```
Some applications need shares or devices their LXC doesn't have yet. Binding a folder or a device of the Proxmox node to an LXC needs root@pam: on the node, as root, run
  pct set 9114 -dev0 /dev/net/tun
An application in a VM (machine: vm) needs no command for /dev/net/tun: the VM has its own.
Then run 'urbex apply prod' again.
not deployed until their LXC has what they keep and the devices they need: gluetun
```

Proxmox VE 9 passes the device to the running LXC at once, and the next
`apply` deploys the application. A device Proxmox leaves pending until
the LXC restarts makes `apply` restart it once, saying so first. A
device the operator passed with options (`,gid=104`, `,mode=0666`) counts
as passed: urbex compares the path. In a group (`lxc: <group>`), the
LXC has the devices of all its applications: a device two of them need
is one command, printed once. [`urbex doctor`](cli.md#urbex-doctor),
run in the project's folder, checks the devices of each environment's
LXCs, once per machine, and prints the missing commands.

In a VM (`machine: vm`), `/dev/net/tun` is there without any command
on the node. Hardware such as a GPU for transcoding (`/dev/dri/...`) is
in a VM only if the operator passes the PCI device through to it, which
Urbex doesn't do; in an LXC, `/dev/dri/renderD128` usually needs
`,gid=<the render group's id in the container>` added to the command.

## Linked applications

An application lists in `uses` the applications of the stack it needs.
Urbex passes it their connection, and its Stack does not start it until
they are healthy ([ADR-0028](../decisions/0028-application-model.md),
[ADR-0031](../decisions/0031-readiness-between-stacks.md)).

```yaml
services:
  - name: db
    image: docker.io/library/postgres
    version: "17"
    provides: postgres
    ready_within: 90s
    volumes:
      - { name: data, path: /var/lib/postgresql, size: 10Gi }
  - name: api
    image: docker.io/library/caddy
    version: "2.11"
    port: 80
    healthcheck: /
    uses: [db]
  - name: web
    image: docker.io/library/caddy
    version: "2.11"
    port: 80
    uses: [api, db]
    env:
      prod:
        API_ADDRESS: ${api.url}
```

What an application gets from what it uses.

| Provider | The provider gets | An application that uses it gets |
|---|---|---|
| `provides: postgres` | `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB`, `PGDATA` in its volume | `DATABASE_URL`, `PGHOST`, `PGPORT`, `PGDATABASE`, `PGUSER`, `PGPASSWORD`, for a role and a schema of its own, named after it ([ADR-0030](../decisions/0030-postgresql-application.md)) |
| any other application | nothing | `<APP>_HOST`, `<APP>_PORT`, `<APP>_URL`, where `<APP>` is the name in capitals with `_` for `-` |

An application that uses two providers of the same interface gets each
one's variables prefixed with its name, such as `ANALYTICS_DATABASE_URL`.
An image that reads other names maps them in `env` with references to
what it uses, `${<app>.<key>}`. A `postgres` provider exports `host`,
`port`, `url`, `user`, `password` and `database`; any other application
exports `host`, `port` and `url`. A value with a reference is resolved by
every `urbex apply` and `urbex deploy`, and kept in the generated files, not in `config.env`;
one that holds a password is kept encrypted.

Rules that `urbex apply` enforces.

- An application used by others must have a `port` and a `healthcheck`,
  or an interface. A port that answers does not always tell that the
  application can take calls: where it does, say it with
  `healthcheck: tcp`.
- A `postgres` provider has exactly one named volume, and no `port`,
  `public` or `healthcheck`; Urbex gives it a healthcheck with
  `pg_isready`.
- `uses` names applications of the same stack, never the application
  itself, and forms no cycle. A reference names an application in `uses`
  and a key its interface exports.
- The variables Urbex generates cannot be set with `urbex secret`, since
  `apply` would overwrite them.

What a `postgres` provider holds. One server and one database, named
after the project (`-` turned into `_`), per environment. Each
application that uses it has a role and a schema named after it (`-`
turned into `_`, so `admin-ui` gets `admin_ui`), the schema owned by the
role and first in its `search_path`: the application reads and writes its
own tables without naming the schema, and has no rights on the other
applications' schemas nor on `public`. `urbex apply` makes them on every
run, once the provider takes connections and before the applications
start, through a Komodo exec in the provider's container, and changes
only what is missing; the password is sent as a SCRAM-SHA-256 verifier,
never in clear. The server's own user, `urbex`, is for Urbex only. An
application that needs a database to itself declares a provider of its
own. An application removed, or that stops using the provider, keeps its
role and schema, with their data, until `urbex apply <env> --delete-data`
drops them, naming them first.

How the order holds. Each application that uses others has, in its
compose file, a service `wait` that probes them as the application will
reach them, a `postgres` provider by logging in with the application's
own role (so the role must exist too) and any other with its
healthcheck: a GET of its path, or a connection to its port for `tcp`. A provider counts as healthy once it has answered every
probe for 20 seconds; a single failure starts the 20 seconds again. The
wait gives up after the longest chain of `ready_within` upstream, plus
20 s per level, and the application then does not start. The
reconciler of the platform, the Komodo Action `urbex-reconcile`, deploys
it again once what it uses is healthy, and does the same after a reboot
of the node or a change pushed while a provider was down (see
[`urbex status`](cli.md#urbex-status) and
[platform resources](platform-resources.md#urbex-reconcile-action)).

## `frontend`

```yaml
frontend:
  type: web                    # web | mobile
  provider: cloudflare-pages   # cloudflare-pages for web, firebase for mobile
  buildCommand: npm ci && npm run build
  outputDir: dist
```

All four fields are required; `web` must use `cloudflare-pages` and
`mobile` `firebase`.

Every frontend gets a public OIDC client in each environment's Keycloak
realm (`<project>-<env>`): `web` for a web frontend, redirecting to its
hostname; `mobile` for a mobile app, redirecting to `<project>://...`.
Use authorization code with PKCE; the issuer is printed by `urbex apply`
and `urbex users`.

A **web** frontend is deployed to Cloudflare Workers with static assets
([ADR-0022](../decisions/0022-cloudflare-tunnel-access-workers.md)),
alongside the services and with the same flow:

- every push to `main` (the last one, after several in a row) builds it
  once: in a `node:22` container on the
  builder, at the repo root, `buildCommand` runs (install the
  dependencies there), and `outputDir` becomes the site;
- staging follows `main`, `urbex release` and `urbex promote` move the
  same build to prod, `urbex deploy --version` rolls back;
- each environment is a Worker, `urbex-<project>-web-<env>`, at
  `<project>-urbex.<domain>` (prod) and `staging-<project>-urbex.<domain>`;
  unknown paths serve `index.html` (single-page apps).

It needs Cloudflare configured in the platform, and at least one service
in the manifest (a frontend-only project isn't supported yet). In the
GitOps repo it appears as a service called `web`.

> ⚠️ `mobile` (Firebase) is validated, not acted on: deploy with
> Firebase's tooling.

## Declared, not yet acted on

These are validated, so a manifest can already state them, but no
command uses them yet (see [`status.md`](../status.md)).

| Field | Meaning, once implemented |
|---|---|
| `domain.subdomain` | A custom name for the project's public hostnames (today they are derived from the project's name). |
| `observability.metrics` | Scraping of the services' metrics by Prometheus. |
| `email.provider` (`brevo`), `email.fromAddress`, `email.fromName` | Transactional email; the provider key will be a secret. |

## What changes take effect how

| Change | Takes effect with |
|---|---|
| Code | A push to `main` (staging); then `urbex release` and `urbex promote` (prod). |
| `port`, `healthcheck` | `urbex deploy <env>` (it regenerates the compose files). |
| `runtime`, `dockerfile` | `urbex apply <env>` (it updates the Build), then the next push to `main`. |
| `version` of an application from an image | `urbex deploy <env> --app <name> --update` in each environment, or `urbex deploy staging --app <name> --update` followed by `urbex promote`. |
| `environments` | `urbex apply <env>` for an environment added; an environment removed from the list is not destroyed: run `urbex destroy <env>` before removing it. |
| `resources` | `urbex plan <env>`, then `urbex apply <env>`. |
| `machine` | `urbex apply <env>`, which replaces the machine; refused for one with named volumes. |
| `network`, `capabilities` | `urbex apply <env>`, which regenerates both applications' compose files. |
| `lxc` | `urbex apply <env>`: the application moves to its new machine, and [is taken down on the old one](cli.md#applications-that-move-to-another-machine) first; refused for one with named volumes unless `--delete-data`, which starts it with empty volumes (the old ones stay on their machine until it is destroyed). |
| `provides`, `uses`, `ready_within`, references in `env` | `urbex apply <env>`, which regenerates the generated files and the wait. |
| `volumes` | `urbex apply <env>`, which adds a new named volume and grows a bigger one. A new share needs the operator's `pct set` first. |
| `devices` | `urbex apply <env>`, after the operator's `pct set` for a new device on an LXC; it regenerates the compose file, and restarts the LXC if the device is still pending. |
| A new service | `urbex apply <env>` in each environment. |
| `public` | `urbex apply <env>` (it routes or unroutes the service). |
| `frontend` added | `urbex apply <env>` in each environment. |
| A removed service | `urbex apply <env>` deletes it from the environment, with its LXC if no other service is on it, refusing one with named volumes unless `--delete-data`. `urbex plan <env>` names it first ([what goes](cli.md#services-removed-from-urbexyaml)). |
| `env` | `urbex apply <env>`: variables added, changed or removed reach the service, which restarts; `urbex plan <env>` names them first. Values edited by hand in `config.env` are kept ([`config.env`](gitops-repo.md#configenv)). `apply` uses the `urbex.yaml` you have, whatever release the environment runs. |
| `observability.logs` | `urbex apply <env>` (it installs or removes the log agent). |
