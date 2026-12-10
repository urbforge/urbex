# Changelog

What changed in each release of urbforge/urbex: the documentation and
the **Claude Code plugin** (`.claude-plugin`, `skills/`). The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), with
**Breaking** and **Upgrading** sections when a release needs them.

urbex is tagged together with urbex-cli (`v0.1.0` in both); the CLI, the
`urbex-op` script and its image have their own changelog, in
[urbforge/urbex-cli](https://github.com/urbforge/urbex-cli/blob/main/CHANGELOG.md).

**The plugin has its own version**, in `.claude-plugin/plugin.json`. It
works with any `urbex` of the same major version; while both are 0.x a
minor may still break, so each plugin version states the minimum `urbex`
it needs (see [Upgrading](docs/upgrading.md#plugin-and-cli-versions)).

Feature and fix pull requests don't touch this file: what users see is
written here in one pull request when a release is prepared (see
`docs/development.md` in urbforge/redemptor), under the release's
version - the release workflow refuses a tag whose version has no entry
here.

## [Unreleased]

## [0.3.0] - 2026-12-10

<!-- The intro: a paragraph for users - what this release brings, and what to read first (Breaking, Upgrading). Then edit the draft below. -->

### Plugin 0.2.8

Needs **urbex 0.1.0 or later, major 0**; `urbex bootstrap --restore` needs
the release after 0.2.0.

- **Added**: the `cli` skill runs `urbex bootstrap --restore` only when
  the user says the platform is lost, then applies and restores each
  environment it lists (urbforge/urbex-cli#123).

### Plugin 0.2.7

Needs **urbex 0.1.0 or later, major 0**; `urbex restore <env>` needs the
release after 0.2.0.

- **Added**: the `cli` skill asks the user before `urbex restore <env>
  --yes`, which puts an environment's data back from the file layer
  (urbforge/urbex-cli#123).

### Plugin 0.2.6

Needs **urbex 0.1.0 or later, major 0**; `urbex restore platform` needs
the release after 0.2.0.

- **Added**: the `cli` skill asks the user before `urbex restore platform
  --yes`, as for a whole machine, and runs `urbex bootstrap` after it
  (urbforge/urbex-cli#122).

### Plugin 0.2.5

Needs **urbex 0.1.0 or later, major 0**; the file layer of the backups
needs the release after 0.2.0.

- **Added**: the `setup` skill tells the user to store the backup
  password with the age key, off the platform, when bootstrap shows it,
  and to confirm it with `backupSecretsStored` - without repeating the
  password itself (urbforge/urbex-cli#122).

### Plugin 0.2.4

Needs **urbex 0.1.0 or later, major 0**; `urbex restore` needs the
release after 0.2.0.

- **Added**: the `cli` skill asks the user before `urbex restore ...
  --yes`, after showing which backup the command without `--yes` would
  restore (urbforge/urbex-cli#121).

### Changed

- **Install instructions and status point to v0.2.0** (#111): The install docs, the README and the known limitations point to v0.2.0 instead of v0.1.0: the `urbex-op` download and image, `urbex version`'s sample output, the native archive, the `mise.toml` link.
- **Pull from Docker Hub through a cache - docker.registryMirrors** (#107): The docs for urbforge/urbex-cli#152: why (100 pulls an hour per address, shared by every machine, `429 Too Many Requests`);
- **The Proxmox node's metrics and alerts, with an optional read-only token** (#104): The docs for urbforge/urbex-cli#136, the Proxmox node's metrics and alerts:
- **ADR-0037, applications grouped on one LXC, presets, and Jellyfin on the LAN only** (#106): `docs/decisions/0037-groups-and-presets.md` (new, **Proposed**): a new ADR that extends ADR-0028, as urbforge/urbex#105 allows. ADR-0028 is long and accepted, so its *Status* only points here.
- **Lxc groups - applications of a stack sharing one machine** (#108): The docs for urbforge/urbex-cli#153, LXC groups: `schemas/urbex.schema.json`: `lxc`, identical to urbex-cli's copy.
- **Point testers to the Discord server** (#114): `README.md`: *Try it early, tell us what's missing* sends testers to [Urbex's Discord](https://discord.gg/hUGWTT6fQT) - `#support` for problems (with the details the old text asked for), `#feedback` for ideas and what's missing, a 🧪 reaction in `#welcome` to try early builds - and says who answers: the support bot first, from the docs of the latest release, then the maintainers.
- **Devices for an application - /dev/net/tun for a VPN client, the operator's pct set** (#115): `devices` in the services table;
- **The healthcheck falls back to curl - the home-lab recipes get theirs back** (#116): `docs/cookbook.md`: Vaultwarden (`healthcheck: /alive`), Paperless-ngx (`/`) and Jellyfin (`/health`) get their healthchecks back. Vaultwarden's "No healthcheck" note becomes a line on `/alive`. *Use your own Dockerfile* now says the image needs `wget` or `curl`.
- **Apply refuses an urbex.yaml not committed in a git repo, before creating anything** (#117): `docs/cookbook.md`: the Vaultwarden recipe says what `apply` prints without the commit: a refusal before anything is created, with the command to run. It used to show git's error after the LXC was made. The commit step stays.
- **A share in a group is one mount point of its LXC** (#118): `docs/reference/manifest.md`, *Volumes*: in a group, a share is one mount point of the group's LXC. That's one command, read-only on the LXC only if every application naming it only reads it.
- **An application joins another's network in its group - a VPN sidecar** (#119): `network` and `capabilities` in the services table;
- **Backups of the machines on Proxmox - the backup token, backups in urbex.platform.yaml, ADR-0036 amended** (#121): `docs/reference/credentials.md`: *Proxmox backup token* - what it may do (`VM.Audit`, `VM.Backup` on the pool; `Datastore.AllocateSpace`, `Datastore.Audit` on the storage), the `pveum` commands to create it, the privilege-separated intersection (the user *and* the token), the storage added by hand, the PBS side (roles on the datastore, PBS on another device, `crypt-mode=none` without a key), turni...
- **An architecture diagram - one CLI, driven by Claude Code, other agents or you** (#123): `README.md`, "How it works": a Mermaid architecture diagram in four layers - who drives Urbex (Claude Code with the urbex plugin, other LLM agents with a shell, the user in a terminal), the `urbex` CLI (its main commands, the two manifests, the urbex-op image), the tools it drives (Terraform, Ansible, Proxmox API, Forgejo, Komodo, SOPS + age, Technitium, Cloudflare Tunnel, Keycloak, Prometheus, Lo...
- **Urbex restore --machine --from proxmox - a whole machine back from its backup** (#124): The docs of `urbex restore <env|platform> --machine <name> --from proxmox [--at]`, ADR-0036's whole-machine restore.
- **The applications that use one waiting for a device wait with it** (#126): `docs/cookbook.md`, *Give an application a device of the node*: the applications that use the one waiting for its device (such as a client with `network: gluetun`) wait with it, and `urbex apply` names them, with its message.
- **The healthcheck probes with a GET** (#127): `docs/reference/manifest.md`: `healthcheck` is probed with a GET, `wget -q -O /dev/null ...`, and an endpoint may refuse `HEAD`.
- **The file layer of the backups - restic to a bucket or a share, the backup password and the bucket's key** (#129): *Backups* introduces the two layers;
- **Urbex restore platform - the forge, Komodo and Keycloak back from the file layer** (#130): The docs of `urbex restore platform`: the forge's, Komodo's and Keycloak's data back from the file layer, as one backup run left them.
- **Every LXC resolves through Technitium only - ADR-0027 amended** (#132): `docs/decisions/0027-service-conventions.md`: **amended**. Every LXC resolves through Technitium only. Technitium's own LXC resolves through itself, then the forwarders (it needs the internal names, and runs before Technitium on a first bootstrap). The template uses the forwarders.
- **Monitoring - the backups alert runbook, status and doctor per layer** (#133): `docs/cookbook.md`: *The backups alert* - the two alerts (*A machine has no recent backup*, *The last backup run failed*), how to find what failed (`urbex status`, `urbex doctor`, the Action's error lines in Grafana, its last run in Komodo), the usual causes, running the Action again, the dashboard's *Backups* row.
- **The projects' data in the file layer, and urbex restore <env>** (#134): The docs of urbforge/urbex-cli#123's first PR: the backups' file layer copies the projects' data, and `urbex restore <env>` puts it back.
- **Urbex bootstrap --restore and the full-loss drill** (#135): //claude.com/claude-code)
- **Apply pauses the GitOps Procedure; urbex doctor checks it** (#136): //claude.com/claude-code)
- **Java4Shell fixed in Keycloak and the runtime: java JRE, not only mitigated** (#137): Docs of urbforge/urbex-cli#204: Keycloak and the `runtime: java` JRE now run OpenJDK 21.0.13.1, with the Java4Shell (CVE-2026-114938) fix.

## [0.2.0] - 2026-11-20

The docs for urbex 0.2.0: Forgejo in place of Gitea and how to move a
0.1.0 platform ([upgrading](docs/upgrading.md)), the Java4Shell and
NGINX2Root notes, the home-lab recipes, alerts to Telegram or Discord,
and the plugin up to 0.2.3, which works with urbex 0.1.0 and 0.2.0.

### Plugin 0.2.3

Needs **urbex 0.1.0 or later, major 0**; works with urbex 0.2.0.

- **Changed**: the `cli` skill knows `urbex bootstrap`'s refusal on a
  platform created by 0.1.0 (its forge is Gitea): it explains it and
  points to the upgrading guide, and runs none of the destroying steps
  unless asked (urbforge/urbex-cli#134).

### Plugin 0.2.2

Needs **urbex 0.1.0 or later, major 0**.

- **Changed**: the `setup` skill goes on without Cloudflare and mentions
  the options, asking only when the user wants public addresses; the
  durations the skills give are the test node's (a first bootstrap about
  20 minutes, a first apply about 6); the default workspace is
  `~/urbex-work`, as `urbex-op`'s (urbforge/urbex#57).

### Plugin 0.2.1

Needs **urbex 0.1.0 or later, major 0**.

- **Changed**: the skills name the forge Forgejo, and its credentials
  `forgeToken` and `forgeAdminPassword`; the `cli` skill's token check
  accepts `giteaToken` too, for a workspace written by urbex 0.1.0.

### Docs

- **Added**: *From 0.1.0 to 0.2.0* in the upgrading guide - Forgejo in
  place of Gitea, why a 0.1.0 platform is started again rather than
  upgraded, the steps, and that 0.2.0 carries the Java4Shell mitigation.
- **Changed**: getting started installs the plugin from the terminal too
  (`claude plugin ...`, then `/reload-plugins`), and gives the test
  node's durations; the default workspace is `~/urbex-work` everywhere.
- **Added**: a home-lab path - recipes for an app from its image with its
  data (Vaultwarden), a stack of linked apps (Paperless-ngx with
  PostgreSQL and Redis), a distributed stack sharing a NAS (the *arr
  stack with Jellyfin); the limitations a home lab meets (non-HTTP
  healthchecks, PostgreSQL extensions, GPUs, app SSO).

- **Added**: `komodo.buildCache` in the platform config, the build cache's
  pruning in the platform resources, the cookbook and ADR-0027's table.
- **Added**: Java4Shell (CVE-2026-114938) in the known limitations - mitigated in Keycloak and the `runtime: java` images, until fixed images exist (urbforge/urbex-cli#130).
- **Added**: getting Urbex's alerts on Telegram, Discord or a webhook - the cookbook's steps (BotFather, the chat id, Discord's webhook), `observability.alerts` in the platform config, the three credentials, `urbex doctor --test-alerts` (urbforge/urbex-cli#95).
- **Changed**: the examples' images moved to current versions - nginx `1.31` (NGINX2Root, CVE-2026-123007, is fixed in 1.31.9), Caddy `2.11`, Vaultwarden `1.37.5`, Jellyfin `10.11.11`, rclone `1.76` - and a cookbook recipe on keeping applications from images up to date, with the HTTP/2 note for nginx (urbforge/urbex#99).

- **Added**: [ADR-0034](docs/decisions/0034-forgejo-lts-forge.md) -
  Forgejo LTS is the platform's forge, in place of Gitea; the known
  limitation for platforms installed with 0.1.0, which stay on Gitea
  1.24.
- **Changed**: Gitea is Forgejo throughout; the reference documents
  `forgeToken`, `forgeAdminPassword`, `URBEX_FORGE_*` and `git.forgeUrl`,
  the old names still read.

## [0.1.0] - 2026-11-17

The first preview release: the docs install urbex from the
[urbex-cli v0.1.0 release](https://github.com/urbforge/urbex-cli/releases/tag/v0.1.0)
instead of a clone.

### Plugin 0.2.0

Needs **urbex 0.1.0 or later, major 0**.

- **Added**: the plugin's own version, and its check of `urbex version`
  once per session: it says when urbex is older than it needs, or of
  another major.
- **Changed**: the `setup` skill downloads `urbex-op` from the newest
  release instead of cloning and building urbex-cli; its prerequisites
  check reads the image from `urbex-op version`.
- The `setup`, `cli` and `manifest` skills: setting up the platform from
  an empty Proxmox node, every `urbex` command with the ones that need
  your confirmation, and writing `urbex.yaml`.

### Docs

- **Added**: [Upgrading](docs/upgrading.md); `urbex version` in the CLI
  reference.
- **Changed**: getting started (with the CLI, Claude Code or another
  agent) and the cookbook install from the release; the README says
  *preview release* and links the known limitations.

### Known limitations

A preview: no backups of the platform yet, Proxmox only, a single
operator. See the [known limitations](docs/known-limitations.md).

[Unreleased]: https://github.com/urbforge/urbex/compare/v0.3.0...HEAD
[0.3.0]: https://github.com/urbforge/urbex/releases/tag/v0.3.0
[0.2.0]: https://github.com/urbforge/urbex/releases/tag/v0.2.0
[0.1.0]: https://github.com/urbforge/urbex/releases/tag/v0.1.0
