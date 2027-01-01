# Upgrading

Urbex is released from [`urbforge/urbex-cli`](https://github.com/urbforge/urbex-cli/releases):
the `urbex` binaries, `urbex-op`, and its image
`ghcr.io/urbforge/urbex-op:<version>`. Moving to a new release changes
the tools on your machine. The workspace, the GitOps repo, the platform
and your projects stay as they are.

While Urbex is 0.x (a preview), a minor release may still change how
something works. **Read the release's notes first** - its GitHub release,
or the `CHANGELOG.md` of [urbex-cli](https://github.com/urbforge/urbex-cli/blob/main/CHANGELOG.md)
and of [this repository](../CHANGELOG.md): their *Breaking* and
*Upgrading* sections say when a command is needed after upgrading.

## What changes in 1.1

`urbex bootstrap` and `urbex teardown` are deprecated from 0.4: each
prints a note on standard error. **Nothing to do yet**: they work as
before, and until 1.1 they are still the commands to use. The ones in
the right column don't work before 1.1: today `urbex apply` and `urbex
plan` need an environment.

| Until 1.1 | From 1.1 |
|---|---|
| `urbex bootstrap` | `urbex apply` |
| `urbex bootstrap --dry-run` | `urbex plan` |
| `urbex bootstrap --restore`, `--config`, `--at` | `urbex apply` with the same flags |
| `urbex teardown` | `urbex destroy --platform` |

In 1.1 the old commands still work, as aliases of the new ones. The
release after it removes them: change your scripts while you are on 1.1
([urbforge/urbex-cli#25](https://github.com/urbforge/urbex-cli/issues/25)).

## From 0.3.1 to 0.3.2

A security release: Keycloak 26.8.3, with the fix for a login bypass
through an external identity provider (CVE-2026-127227, critical) and
seven other Keycloak vulnerabilities
([urbforge/urbex-cli#217](https://github.com/urbforge/urbex-cli/issues/217)).
Upgrade soon, even if your realms have no identity provider: some of
the fixes apply without one. Keycloak's data, realms and users stay.

1. Upgrade the tools ([with urbex-op](#with-urbex-op), or
   [natively](#native)).
2. `urbex bootstrap`. It recreates Keycloak on 26.8.3, which migrates
   its realms at the first start, and adds Grafana's alert when
   Technitium stops answering (a `blackbox-exporter` in the
   observability Stack). Projects and environments need nothing.

At its first start after 26.8.2, Keycloak may log one
`ERROR ... Split-brain detected for cluster 'ISPN'`: the old
container's entry is still in its database. It is harmless and can be
ignored: Keycloak replaces the entry and goes on, and later starts
don't log it. `urbex doctor` then checks Technitium too (its **dns**
group).

## From 0.3.0 to 0.3.1

Fixes only; the platform doesn't change.

1. Upgrade the tools ([with urbex-op](#with-urbex-op), or
   [natively](#native)).
2. `urbex apply <env>` for each environment with a `runtime: java`
   application. Its JVM is then sized on the application's memory,
   `resources.memory`, not on the Proxmox node's
   ([urbforge/urbex-cli#202](https://github.com/urbforge/urbex-cli/issues/202)):
   with the default 1 GiB the heap is at most 192 MiB, where until now
   it could grow past the LXC and swap. If the application needs more,
   raise `resources.memory`, or set `-Xmx` in `JAVA_TOOL_OPTIONS` in
   its `config.env` ([Java memory](reference/manifest.md#java-memory)).
   Other environments need nothing.

`urbex bootstrap` now pauses the `urbex-gitops` Procedure while it runs,
as `urbex apply` does, so it no longer stops on *Stack busy* when the
Procedure deploys a Stack meanwhile
([urbforge/urbex-cli#211](https://github.com/urbforge/urbex-cli/issues/211)).

## From 0.2.0 to 0.3.0

0.3.0 is an in-place upgrade: the platform, its data and your projects
stay. It brings backups and restore (off until you configure `backups`
in `urbex.platform.yaml`, see
[platform config](reference/platform-config.md)) and the Java4Shell
fix: Keycloak 26.8.2 and the `runtime: java` JRE on OpenJDK 21.0.13.1.
Nothing in the workspace, the platform config or the manifests needs to
change.

1. Upgrade the tools ([below](#with-urbex-op)) and run `urbex doctor`.
2. `urbex bootstrap`. Once, it:
   - restarts each platform LXC, one at a time, for 10-20 seconds:
     every LXC now resolves through Technitium only, and Proxmox applies
     a nameserver only when an LXC starts;
   - recreates Komodo Core and its telemetry agent (a new mount, for the
     backups' metrics);
   - restarts Keycloak on 26.8.2, with its heap sized on its LXC's
     memory.

   With 0.3.1 or later, bootstrap pauses the GitOps Procedure meanwhile.
   0.3.0 itself could stop on *Stack busy* (`urbex-keycloak`), when the
   Procedure deployed Keycloak while bootstrap ran: run it again
   ([urbforge/urbex-cli#211](https://github.com/urbforge/urbex-cli/issues/211)).
3. `urbex apply <env>` for each environment of each project. Once, it
   restarts each of the environment's LXCs for 10-20 seconds, for the
   same nameserver. From now on `urbex apply` pauses the `urbex-gitops`
   Procedure while it deploys: pushes made meanwhile are deployed when it
   ends. If an apply is killed outright, `urbex doctor` warns that the
   Procedure is paused, and the next `urbex bootstrap` or `urbex apply`
   resumes it.
4. A `runtime: java` service gets the fixed JRE with its next build: a
   push to `main` for staging, then a release for production.

When you turn the backups' file layer on with a share of the node as
target, `urbex bootstrap` and `urbex apply` print the `pct set` commands
to run as root on the node to bind it, and each bootstrap keeps a copy
of the platform config and of the credentials, encrypted for the age
key, next to the backups.

## From 0.1.0 to 0.2.0

0.2.0 brings the Java4Shell mitigation (CVE-2026-114938: Keycloak's JVM
and the `runtime: java` images run without the vulnerable Base64
intrinsic) and replaces the forge: **Forgejo 15 LTS instead of Gitea 1.24**
([ADR-0034](decisions/0034-forgejo-lts-forge.md)).

Forgejo can't open the database of Gitea 1.24, so a platform created by
0.1.0 can't be bootstrapped again in place: `urbex bootstrap` with 0.2.0
sees that its forge is Gitea and refuses, changing nothing. To get
0.2.0's platform, Java4Shell's mitigation included, start the platform
again:

1. Back up what you keep in the applications' named volumes ([back up
   and restore an application's data](cookbook.md#back-up-and-restore-an-applications-data)):
   they go with their LXCs.
2. `urbex destroy <env>` for each environment of each project.
3. `urbex teardown --yes`: the platform's LXCs go, Gitea's repositories
   and images with them.
4. Upgrade the tools (below), then `urbex bootstrap`.
5. Push each project's repository again from your clone, and `urbex
   apply` its environments; restore the volumes' data.

The workspace needs no change: the credentials and the platform config
that 0.1.0 wrote are read as they are (`giteaToken`, `git.giteaUrl`; the
new names `forgeToken`, `git.forgeUrl` win when both are set).

Staying on 0.1.0 is possible: keep its `urbex-op` and don't run 0.2.0
against that platform. Its Keycloak then keeps the Java4Shell exposure
on CPUs with AVX-512 VBMI ([urbex-cli#130](https://github.com/urbforge/urbex-cli/issues/130)).

## With urbex-op

Download the new release's `urbex-op` over the old one. Its next command
pulls the new image:

```sh
curl -fsSLo ~/bin/urbex-op https://github.com/urbforge/urbex-cli/releases/download/v0.3.2/urbex-op
urbex-op version                 # urbex-op 0.3.2, image ghcr.io/urbforge/urbex-op:0.3.2
urbex-op 'urbex version'         # pulls the image the first time
urbex-op 'urbex doctor'
```

Put the version you are moving to in the URL (`v0.3.2` above is an
example). The old image stays on your machine until you remove it, e.g.
`podman rmi ghcr.io/urbforge/urbex-op:0.1.0`. To go back, download the
old release's `urbex-op`.

### From a checkout of urbex-cli

If you ran Urbex before the first release, `urbex-op` is a link to a
checkout of `urbex-cli`, and its image is the one `urbex-op build` made.
Download the release's `urbex-op` in its place, as above. Unset
`URBEX_OPERATOR_IMAGE` if you set it: a release's `urbex-op` runs its own
image. The workspace stays the same.

To keep working from the checkout instead (to work on urbex), pull it
and run `tools/operator/urbex-op build` again.

## Native

Download the new archive and replace `urbex`, as in
[Native tools](getting-started/with-the-cli.md#native-tools). Also check
that Terraform, Ansible, sops and age are at the versions the release's
`mise.toml` pins: `urbex doctor` lists them.

## The Claude Code plugin

The plugin has its own version. It works with any `urbex` of the same
major version (0 today). While both are 0.x it also needs a minimum,
which its `cli` skill states: urbex 0.1.0 for plugin 0.2.3. Plugin 0.2.4
to 0.2.8 still work with urbex 0.1.0 and 0.2.0, but their backup and
restore steps need urbex 0.3.0.

### Plugin and CLI versions

| Plugin | urbex |
|---|---|
| 0.2.0 to 0.2.3 | 0.1.0 or later, major 0 |
| 0.2.4 to 0.2.8 | 0.1.0 or later, major 0; 0.3.0 for the backups and restore |

The plugin checks `urbex version` once per session. When `urbex` is
older than it needs, it says so and points here. When the major versions
differ, update the plugin or use an `urbex` of the plugin's major.

To update the plugin, refresh its marketplace in Claude Code:

```text
/plugin marketplace update urbex
```

Then update `urbex` from the `/plugin` menu if it didn't update by
itself, and restart Claude Code.
