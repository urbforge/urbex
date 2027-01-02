# ADR-0038: One `urbex apply` creates the platform and the environments

## Status

Accepted (2027-01-01, by Teg and Stefano). They decided the principle on
2026-10-09: `urbex bootstrap` and `urbex apply` become one command,
`urbex apply`, which creates whatever is missing
([urbforge/urbex#17](https://github.com/urbforge/urbex/issues/17)). This
ADR decides how. It amends [ADR-0006](0006-bootstrap-command.md): the
two modes stay, the command changes. The implementation is
[urbforge/urbex-cli#25](https://github.com/urbforge/urbex-cli/issues/25),
planned for [1.1](../roadmap.md#11--team-operations). Teg added on
2027-01-01, after the approval, that `bootstrap` and `teardown` are
marked as deprecated already from 0.4 (points 4 and 5).

## Context

Two commands bring the infrastructure to what files declare:

| Command | Declaration | Converges |
|---|---|---|
| `urbex bootstrap` | `urbex.platform.yaml`, in the GitOps repo | the platform: its LXCs, the forge, Komodo, Technitium, Keycloak, observability, the tunnel |
| `urbex apply <env>` | `urbex.yaml`, in the project's repo | one environment of one project |

Both are idempotent, and they do the same kind of work: Terraform, then
Ansible, then the services' APIs. A first setup still needs both, and
`bootstrap` runs twice: the first run only scaffolds
`urbex.platform.yaml` and exits. In the meantime `urbex discover` has
come to write a complete, checked `urbex.platform.yaml` from what it
finds on the node (`--write`), so the scaffold is no longer the only way
to start.

`bootstrap` is also how a platform is upgraded (`docs/upgrading.md`: a
new CLI, then `urbex bootstrap`), and, with `--restore`, `--config` and
`--at`, how it is rebuilt after a full loss
([ADR-0036](0036-backups-and-restore.md)). `teardown` is its inverse;
`destroy <env>` is `apply`'s.

A full platform converge takes minutes even when nothing changed: Ansible
runs over every platform LXC. `apply <env>` can't simply run it first
every time.

## Decision

### 1. `urbex apply` converges the platform, then the environment

`urbex apply` brings the platform to `urbex.platform.yaml`, then the
named environment to `urbex.yaml`. A first setup on an empty node is one
run; a second run changes nothing.

- **The platform first.** `apply` creates it when it is missing, and
  converges it when it changed, exactly as `bootstrap` does today. Then
  it applies the environment, as `apply <env>` does today.
- **"Changed" is a fingerprint**, recorded in the GitOps repo
  (`state/platform/applied.yaml`, committed and pushed with the rest)
  after each successful platform converge:
  - the CLI's version, which versions the platform's assets (Terraform,
    Ansible, Stacks) embedded in it ([ADR-0017](0017-embedded-base-infra-assets.md));
  - a hash of `urbex.platform.yaml`;
  - the names of the credentials that change the platform (a Cloudflare
    token, a backup key), never their values.

  `apply <env>` skips the platform when the fingerprint matches and the
  forge, Komodo and Technitium answer. It prints one line -
  `platform: up to date (urbex 1.1.0, urbex.platform.yaml unchanged)` -
  and adds no noticeable time.
- **A platform changed by hand** (an LXC removed, a service
  misconfigured) isn't in the fingerprint. `urbex apply` with no
  environment always runs the full converge (point 3), and `urbex
  doctor` is where such drift shows.
- **A change of the platform is a change for every project on it.**
  When `apply <env>` of one project converges the platform, it says so
  first, and `plan` shows it.

### 2. Writing the declaration stays separate: `urbex init --platform`

`apply` never writes the file it applies. `urbex init` writes
`urbex.yaml`, and **`urbex init --platform`** writes
`urbex.platform.yaml`:

```sh
urbex-op set proxmoxToken                                 # once, as today
urbex-op 'urbex init --platform --proxmox https://pve.example.com:8006'
# check gitops/urbex.platform.yaml: every value says where it comes from
urbex-op 'cd projects/acme && urbex init'                 # urbex.yaml, as today
urbex-op 'cd projects/acme && urbex apply staging'        # the platform, then staging
```

- `init --platform` writes `discover`'s proposal (the node, the LAN, a
  free block of addresses, Cloudflare's zones), never over an existing
  file. With an existing file it validates it, as `urbex init` and
  `urbex validate` do for `urbex.yaml`. Without a token or a reachable
  node it writes the commented template that `bootstrap` scaffolds today.
- `urbex discover` becomes read-only again: `--write` stays one release
  as an alias of `init --platform`, then goes.
- `apply` without `urbex.platform.yaml` refuses before creating
  anything, and names the command that writes it.

Alternatives:

- **`apply` takes the values as flags or environment variables**
  (`--proxmox`, `--domain`, ...) and writes the file itself: one command
  less, but the platform has about fifteen values, the file is written
  by the command that changes the infrastructure, and nobody reviews it
  first. Agents in particular should show the declaration before
  creating machines.
- **`apply --config <file>`** copies a prepared file: useful for
  scripted setups, but `cp` does the same. `--config` keeps its current
  meaning, the copy kept next to the backups (point 4).
- **`apply` runs `discover` when the file is missing**, asking to
  confirm: interactive, and wrong for agents and CI.

### 3. The CLI shape

| Command | Does |
|---|---|
| `urbex apply` | The platform only, always the full converge. Runs anywhere, without `urbex.yaml`. The upgrade step after a new CLI. |
| `urbex apply <env>` | The platform if missing or changed (point 1), then `<env>` of the project in `--file`. |
| `urbex plan` | What `urbex apply` would do: create or converge, and why (the fingerprint's differences, e.g. `urbex 1.0.0 -> 1.1.0`, `urbex.platform.yaml changed`), and `terraform plan` of the platform's machines. |
| `urbex plan <env>` | The same platform line, then the environment's plan as today. |

Ansible's changes are not previewed, as today. `bootstrap --dry-run`
becomes `urbex plan`.

`urbex apply` without an environment does **not** apply every
environment of `urbex.yaml`. Re-applying an environment that runs
something redeploys it, so an implicit `apply prod` would redeploy
production. An environment is always named.

Alternatives:

- **`urbex apply` = the platform and every environment of `urbex.yaml`**:
  "converge everything" in one word, closest to Terraform's `apply`.
  It needs `apply` to stop redeploying a running environment (a
  separate change), and it makes production a side effect.
- **`urbex apply --platform`** for the platform only, and `urbex apply`
  without arguments refused: more explicit, one more flag to learn.

### 4. `bootstrap`: deprecated from 0.4, an alias in 1.1, then removed

- From 0.4, `urbex bootstrap` prints that it is deprecated
  ([urbforge/urbex-cli#254](https://github.com/urbforge/urbex-cli/issues/254)).
  It works as before, and until 1.1 it is still the command to use: the
  notice says so, and doesn't send users to a command that doesn't exist
  yet.
- In 1.1, the release that ships this ADR, `urbex bootstrap` runs `urbex
  apply` (no environment) and still prints that it is deprecated. Its
  flags move:
  - `--dry-run` becomes `urbex plan`;
  - `--restore`, `--config` and `--at` become `urbex apply --restore
    [--config <folder>] [--at <time>]` and `urbex apply --config
    <folder>`: creating the platform from its backups is still creating
    the platform. They take no environment; `urbex restore <env>` keeps
    restoring each one.
- The release after 1.1 removes it. The docs, the plugin's skills and
  the e2e move to `urbex apply` in 1.1.
- Alternative: **remove it at once**. What
  [1.0 promises](../roadmap.md#10--production-ready) covers the two
  files, not the commands, so that is allowed, but `docs/upgrading.md`,
  the plugin and users' scripts say `urbex bootstrap`, and an upgrade is
  exactly when an old command is typed.

### 5. `teardown` and `destroy` follow the same model

| Command | Does |
|---|---|
| `urbex destroy <env>` | As today: the environment, never the platform, not even when it was the last one. |
| `urbex destroy --platform` | What `urbex teardown` does: refuses while any environment exists, without `--yes` only says what it would destroy, keeps the GitOps working copy and the credentials it must keep. |
| `urbex destroy` | Refused: an environment or `--platform` is always named. |

`teardown` follows `bootstrap`: marked as deprecated from 0.4
(urbforge/urbex-cli#254) and still the command to use until 1.1, an
alias of `urbex destroy --platform` in 1.1, removed one release later.

Alternative: **keep `teardown`** as a separate verb. Deleting the
platform deletes every project's repo and images on the forge, and a
word of its own is a guard. `--platform`, the refusal while environments
exist and `--yes` are the guards instead.

### 6. Events stay imperative

`apply`, `plan` and `destroy` converge what files declare. What happens
once stays a command of its own, outside the declaration: `release`,
`promote`, `deploy` (rollback included), `secret`, `restore`, `users`.

### 7. Next: the platform converges on its own (out of scope)

Today the GitOps Procedure redeploys the environments' Stacks on every
push. The platform could follow its declaration the same way: a push
that changes `urbex.platform.yaml` would converge the platform with no
`urbex apply` run. That needs the platform to hold its own Proxmox and
Cloudflare credentials, the platform credentials of
[urbforge/urbex-cli#16](https://github.com/urbforge/urbex-cli/issues/16),
and is left to it.

## Rationale

- One verb for one job: "make the infrastructure match the files". The
  user, and the agent, learn `init` to declare and `apply` to converge,
  for both files.
- A fingerprint keeps `apply <env>` as fast as today. The full converge
  stays one word away (`urbex apply`), for upgrades and repairs.
- `init --platform` reuses `discover`, which already proposes a complete
  file with the origin of each value. The first setup loses the
  scaffold-and-run-again step, and keeps a reviewed declaration.
- Naming the environment every time, and `--platform` for deletion,
  keeps production and the platform out of reach of a command with a
  missing argument.
- Aliases for one release cost little code and spare users who upgrade
  with an old command in their notes.

## Consequences

- urbforge/urbex-cli#254 marks `bootstrap` and `teardown` as deprecated
  in 0.4, before their replacements exist.
- urbforge/urbex-cli#25 implements these decisions:
  - `apply` and `plan` with an optional environment, the fingerprint
    in `state/platform/applied.yaml`;
  - `init --platform`, `apply --restore/--config/--at`, `destroy
    --platform`;
  - `bootstrap` and `teardown` as deprecated aliases; `discover
    --write` as an alias of `init --platform`;
  - `--events json` and `status --progress` report the platform phase
    and the environment phase of one `apply`;
  - the e2e rewritten around one `apply` from an empty node.
- The docs follow in a companion PR in urbforge/urbex: the CLI
  reference, the three getting started guides (one `apply` instead of
  two `bootstrap` runs), the cookbook, `docs/upgrading.md` (a new CLI,
  then `urbex apply`), the full-loss drill, `docs/status.md` and the
  architecture page.
- The plugin's skills move to the new commands, with a version bump.
  The confirmation rule changes with them: the agent asks before the
  `apply` that creates or converges the platform, and before `apply
  prod`.
- The release that ships it has a Breaking note for `discover --write`
  and an Upgrading note: `bootstrap` and `teardown` still work, for one
  release.
- [ADR-0006](0006-bootstrap-command.md)'s *Status* points here.
