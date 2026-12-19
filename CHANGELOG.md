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

## [0.3.2] - 2026-12-19

The docs for urbex 0.3.2, a security release: Keycloak 26.8.3, with the
fix for a login bypass through an external identity provider
(CVE-2026-127227, critical) and seven other Keycloak vulnerabilities.
How to move a 0.3.1 platform is in
[upgrading](docs/upgrading.md#from-031-to-032): the tools, then `urbex
bootstrap`. Also the docs of `urbex doctor`'s Technitium check and of
Grafana's alert when Technitium stops answering. The plugin is
unchanged (0.2.8).

### Changed

- **Keycloak 26.8.3, for its security fixes** (#148): `docs/status.md`
  names the Keycloak version Urbex pins, 26.8.3
  (urbforge/urbex-cli#217).
- **The Technitium check, and Grafana's alert when Technitium stops
  answering** (#146): `urbex doctor`'s new **dns** group in the CLI
  reference - it checks Technitium for an internal and an external
  name, and says what a `fail` for *technitium doesn't answer* means
  and what the lines for a record or for the forwarders mean - and the
  alert's runbook (urbforge/urbex-cli#185).
- **Upgrading**: a *From 0.3.1 to 0.3.2* section (`urbex bootstrap`,
  and the one *Split-brain detected* error Keycloak may log at its
  first start on 26.8.3, which can be ignored), and the install
  instructions moved to 0.3.2.

## [0.3.1] - 2026-12-17

The docs for urbex 0.3.1, a release of fixes: how to move a 0.3.0
platform ([upgrading](docs/upgrading.md#from-030-to-031): the tools,
then `urbex apply` for the environments with a `runtime: java`
application), a `runtime: java` application's memory, and `urbex
bootstrap` pausing the GitOps Procedure. The plugin is unchanged
(0.2.8).

### Changed

- **A `runtime: java` application's JVM is sized on its own memory**
  (#141): the manifest reference's *Java memory* and the GitOps repo
  reference say how its heap follows `resources.memory`
  (`urbex.defaults.env`), and how to override it in `config.env`
  (urbforge/urbex-cli#202).
- **`urbex bootstrap` pauses the `urbex-gitops` Procedure** while it
  runs, as `urbex apply` does: in the CLI reference, doctor's *gitops*
  check and the known limitations (urbforge/urbex-cli#211). The
  *Stack busy* note of the 0.2.0 to 0.3.0 upgrade (#145) now says that
  0.3.1 fixes it, and the known limitation is gone.
- **Upgrading**: a *From 0.3.0 to 0.3.1* section, and the install
  instructions moved to 0.3.1.

## [0.3.0] - 2026-12-11

The docs for urbex 0.3.0: backups and restore, the full-loss rebuild of
the platform, applications that share an LXC, use a device or join a
VPN's network, the Java4Shell fix, and how to move a 0.2.0 platform in
place ([upgrading](docs/upgrading.md#from-020-to-030)). The plugin is
0.2.8: its backup and restore steps need urbex 0.3.0.

### Plugin 0.2.8

Needs **urbex 0.1.0 or later, major 0**; `urbex bootstrap --restore` needs
urbex 0.3.0.

- **Added**: the `cli` skill runs `urbex bootstrap --restore` only when
  the user says the platform is lost, then applies and restores each
  environment it lists (urbforge/urbex-cli#123).

### Plugin 0.2.7

Needs **urbex 0.1.0 or later, major 0**; `urbex restore <env>` needs the
urbex 0.3.0.

- **Added**: the `cli` skill asks the user before `urbex restore <env>
  --yes`, which puts an environment's data back from the file layer
  (urbforge/urbex-cli#123).

### Plugin 0.2.6

Needs **urbex 0.1.0 or later, major 0**; `urbex restore platform` needs
urbex 0.3.0.

- **Added**: the `cli` skill asks the user before `urbex restore platform
  --yes`, as for a whole machine, and runs `urbex bootstrap` after it
  (urbforge/urbex-cli#122).

### Plugin 0.2.5

Needs **urbex 0.1.0 or later, major 0**; the file layer of the backups
needs urbex 0.3.0.

- **Added**: the `setup` skill tells the user to store the backup
  password with the age key, off the platform, when bootstrap shows it,
  and to confirm it with `backupSecretsStored` - without repeating the
  password itself (urbforge/urbex-cli#122).

### Plugin 0.2.4

Needs **urbex 0.1.0 or later, major 0**; `urbex restore` needs the
urbex 0.3.0.

- **Added**: the `cli` skill asks the user before `urbex restore ...
  --yes`, after showing which backup the command without `--yes` would
  restore (urbforge/urbex-cli#121).

### Docs

- **Added**: *From 0.2.0 to 0.3.0* in the upgrading guide - an in-place
  upgrade: the tools, `urbex bootstrap`, then `urbex apply` for each
  environment, and what those commands do once.
- **Added**: backups and restore, ADR-0036 as built - the Proxmox layer
  and the backup token (#121), the file layer, the backup password and
  the bucket's key (#129), the projects' data and `urbex restore <env>`
  (#134), `urbex restore --machine --from proxmox` (#124) and `urbex
  restore platform` (#130), the backups alert runbook and their state in
  status and doctor (#133), and *Rebuild the platform after a full loss*
  with `urbex bootstrap --restore`, from the drill on our test node
  (#135).
- **Added**: applications that share one LXC, `lxc:` (#108, ADR-0037
  proposed in #106); devices such as `/dev/net/tun` for a VPN client
  (#115, #126); an application joining another's network, `network:` and
  `capabilities:` (#119); a share in a group is one mount point of its
  LXC (#118).
- **Added**: the Proxmox node's metrics and alerts, with an optional
  read-only token (#104); `docker.registryMirrors`, to pull from Docker
  Hub through a cache (#107).
- **Changed**: the home-lab recipes get their healthchecks back, now that
  a healthcheck falls back to `curl` and probes with a GET (#116, #127);
  `urbex apply` refuses an `urbex.yaml` not committed in a git repository
  before creating anything (#117).
- **Changed**: every LXC resolves through Technitium only - ADR-0027
  amended (#132); `urbex apply` pauses the GitOps Procedure while it
  deploys, and `urbex doctor` checks it (#136).
- **Security**: Java4Shell fixed in Keycloak and the `runtime: java` JRE
  (OpenJDK 21.0.13.1), not only mitigated (#137).
- **Changed**: the README has an architecture diagram (#123) and sends
  testers to Urbex's Discord server (#114); the install docs move to
  0.3.0.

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

[Unreleased]: https://github.com/urbforge/urbex/compare/v0.3.2...HEAD
[0.3.2]: https://github.com/urbforge/urbex/releases/tag/v0.3.2
[0.3.1]: https://github.com/urbforge/urbex/releases/tag/v0.3.1
[0.3.0]: https://github.com/urbforge/urbex/releases/tag/v0.3.0
[0.2.0]: https://github.com/urbforge/urbex/releases/tag/v0.2.0
[0.1.0]: https://github.com/urbforge/urbex/releases/tag/v0.1.0
