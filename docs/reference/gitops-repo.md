# GitOps repo reference

The GitOps repo (`<org>/gitops` on Forgejo) is the platform's single
source of truth: how the infrastructure is built, and what every
environment of every project runs. Komodo deploys from it; `urbex`
writes to it; people can too - every change is a commit.

- [Layout](#layout)
- [A service's folder](#a-services-folder)
  - [`version.env`](#versionenv)
  - [`config.env`](#configenv)
  - [`urbex.applied.env`](#urbexappliedenv)
  - [`secrets.sops.env`](#secretssopsenv)
  - [`urbex.defaults.env`](#urbexdefaultsenv)
  - [`compose.yaml`](#composeyaml)
- [The platform's folders](#the-platforms-folders)
- [How a change is deployed](#how-a-change-is-deployed)
- [Who writes what](#who-writes-what)
- [Infrastructure files](#infrastructure-files)

## Layout

```
gitops/
├── urbex.platform.yaml            platform config (reference/platform-config.md)
├── .sops.yaml                     which key secrets are encrypted for
├── environments/
│   ├── staging/
│   │   └── acme-app/
│   │       ├── api/
│   │       │   ├── version.env        what runs
│   │       │   ├── config.env         configuration
│   │       │   ├── urbex.applied.env  what Urbex last took from urbex.yaml's env
│   │       │   ├── secrets.sops.env   secrets, encrypted
│   │       │   ├── urbex.defaults.env defaults Urbex sets (time zone, Java), config.env wins
│   │       │   ├── urbex.env          what Urbex generates (linked applications)
│   │       │   ├── urbex.sops.env     the same, with passwords, encrypted
│   │       │   └── compose.yaml       how it runs (generated)
│   │       └── worker/ ...
│   └── prod/
│       └── acme-app/ ...
├── platform/                      the platform's services (ADR-0027)
│   ├── keycloak/                  deployed from here: compose.yaml,
│   ├── observability/             config.env, secrets.sops.env, and
│   ├── tunnel/                    their configuration files
│   ├── telemetry/<lxc>/           every LXC's telemetry agent: compose.yaml, config.alloy
│   └── technitium/, gitea/, komodo/   copies, for review: deployed from
│                                      the files on their servers
├── state/allocations.json         VMID/IP of every project LXC
├── state/known_hosts              SSH host keys of the LXCs
├── terraform/
│   ├── base/                      the base services' LXCs, and their state
│   ├── modules/lxc/               the LXC module everything uses
│   ├── project/                   template of a project environment
│   └── projects/<project>/<env>/  each project environment's LXCs, and their state
└── ansible/
    ├── playbook.yml, inventory.yml        base services
    ├── project-playbook.yml               project LXCs
    ├── projects/<project>/<env>/          their inventories
    └── roles/                             gitea, komodo, periphery, ...
```

Only `environments/` is meant to be edited by hand (and the `config.env`
and secrets of `platform/`'s Stacks, with care). `terraform/` and
`ansible/` are written by `urbex` from files embedded in the CLI, so a
newer CLI updates them on its next `bootstrap`, `plan` or `apply`.

## A service's folder

`environments/<env>/<project>/<service>/` describes one service in one
environment. It is created by `urbex apply <env>`, removed by `urbex
destroy <env>`, and deployed by the Komodo Stack
`<project>-<service>-<env>` onto the LXC of the same name.

### `version.env`

What the service runs here.

```sh
VERSION=1.4.2
```

```sh
VERSION=8d41b07
TRACK=main
```

```sh
VERSION=17.6@sha256:4f1d...
```

| Key | Meaning |
|---|---|
| `VERSION` | The image tag to run: a release (`1.4.2`, from the git tag `v1.4.2`) or a commit of `main` (its 7-12 character short hash). For an application from a published image, the tag followed by the digest it was resolved to (`17.6@sha256:...`): the digest is what runs, and the tag records where it came from. Absent: the service isn't deployed. |
| `TRACK` | Only value: `main`. After every build of `main`, the `urbex-release` Action sets `VERSION` to the new commit in every `version.env` that has it, in a single commit (`urbex: <project> main@<hash> to staging`). Without it, `VERSION` only changes when someone changes it. |

An application from a published image never has `TRACK`: its first
`urbex apply` in an environment resolves the tag in `urbex.yaml` and
records the result, which only `urbex deploy --update`, `urbex deploy
--app <name> --version <tag>`, `urbex promote` or an edit by hand
change. A digest written by hand must be the full `sha256:` digest of
the image.

Staging's files are created with `TRACK=main`, prod's without - see
[ADR-0021](../decisions/0021-staging-follows-main.md). `urbex deploy
--version` removes `TRACK`, `urbex deploy --follow-main` adds it, and so
can you. Lines starting with `#` are comments; key order doesn't matter.

### `config.env`

The service's configuration in this environment: `KEY=value` lines,
passed to the container as environment variables.

```sh
LOG_LEVEL=info
FEATURE_CHECKOUT=on
```

`urbex apply` brings `urbex.yaml`'s `env.<env>` block here: variables
added, changed or removed there are added, changed or removed here, and
the service restarts. You can also edit this file and push. What you edit
by hand is kept, and `urbex plan` and `urbex apply` name it (names only,
never values) as long as it differs from `urbex.yaml`:

| By hand, here | `urbex apply` | To go back to `urbex.yaml` |
|---|---|---|
| A value changed | Keeps yours, even if `urbex.yaml` changes. | Set `urbex.yaml`'s value here; from then on it follows again. |
| A variable deleted | Leaves it out. | Add it here with `urbex.yaml`'s value. |
| A variable of your own | Keeps it. | Delete it. |

Only `urbex apply` brings the changes of `env`: `urbex deploy` and
`urbex promote` leave the variables as they are, so a rollback changes
the version alone. `deploy` names the changes still to apply. If a secret of the service has the same name,
the secret wins, and `plan` and `apply` say so. The rest of the file,
comments included, stays as it is.

Urbex tells its own values from yours with `urbex.applied.env`, below. An
environment applied before 0.4 has none: the first `apply` compares with
the `config.env` Urbex created, from this repo's Git history. If the
history can't tell (a repo copied without it, say), every value that
differs is kept, and a variable that is only in `urbex.yaml` is added,
with a line saying that it may be one you had deleted.

> ⚠️ That first `apply` brings every change made to `env` since the
> environment was created, all together. Run `urbex plan <env>` before it.

A value set in `urbex.yaml` reaches the service exactly as it is there:
Urbex puts it in double quotes here, with `\` before what needs it, when
Docker Compose would change it.

A value you write here is read by Compose, by its rules for an
`env_file`:

| Written here | The service gets |
|---|---|
| `pa$sword` | `pa`: `$NAME` and `${NAME}` are expanded, and `$$` becomes `$` |
| `a #b` | `a`: a space and `#` start a comment |
| `"a b"` or `'a b'` | `a b`: the quotes around the value go |
| `"pa$sword"` | `pa`: double quotes don't stop the expansion |
| `'pa$sword #1'` | `pa$sword #1` |

So put a value with `$` or ` #` in single quotes. `urbex plan` and
`urbex apply` name the ones written here that Compose expands or cuts.

> Before 0.4 the values of `urbex.yaml` and the secrets went through the
> same rules. The first `urbex apply` of an environment corrects them and
> restarts only the services that get a different value. `urbex plan
> <env>` names them beforehand, never their values. One written with
> quotes, `$$` or `\$` to work around the rules must be set again without.

No secrets here - the file is plain text in Git.

### `urbex.applied.env`

The variables Urbex last took from `urbex.yaml`'s `env` block, rewritten
by every `apply`: how it tells its own values in `config.env` from those
edited by hand. No container reads it, and a change to it alone deploys
nothing. Don't edit it.

### `secrets.sops.env`

The service's secrets in this environment: a dotenv file encrypted with
[SOPS](https://github.com/getsops/sops) for the platform's age key.
Values are encrypted, names are not:

```sh
STRIPE_KEY=ENC[AES256_GCM,data:...,type:str]
sops_age__list_0__map_recipient=age1...
sops_lastmodified=2026-10-01T10:00:00Z
sops_mac=ENC[AES256_GCM,data:...,type:str]
sops_version=3.10.2
```

Each secret reaches the service exactly as it is, on one line: no
quotes needed, nothing is expanded. `urbex secret set` also takes a value
with several lines, such as a private key, and writes it as
`KEY=urbex-quoted:"line 1\nline 2"`; the service gets the lines.

Manage it with `urbex secret` or `sops` (see the
[cookbook](../cookbook.md#edit-secrets-with-sops-directly)). Without
secrets it holds a placeholder comment; keep the file, the Stack
expects it.

On deploy, Komodo runs compose through `/opt/urbex/bin/urbex-compose`
on the LXC, which decrypts `secrets.sops.env` and `urbex.sops.env` with
the age key the LXC's agent holds into a temporary folder that only root
can read, hands their paths to compose, and removes the folder when
compose exits. Secrets win over configuration with the same name, and
what Urbex generates wins over both.

`.sops.yaml` at the root of the repo sets the recipient for every
`secrets.sops.env`, so `sops` encrypts new files correctly:

```yaml
creation_rules:
  - path_regex: (^|/)secrets\.sops\.env$
    age: age1...
```

### `urbex.defaults.env`

Defaults Urbex sets for an application, rewritten by every `apply` and
`deploy`. Compose loads it before `config.env`, so a variable set in
`config.env` (or in the secrets) wins. It has the platform's time zone,
if there is one ([time zone](platform-config.md#time-zone)), and, for a
`runtime: java` application, its JVM's memory
([runtimes](manifest.md#java-memory)). The time zone changes with `apply`
only.

```sh
# Generated by urbex apply - do not edit: it is rewritten by every apply.
JDK_JAVA_OPTIONS=-XX:MaxRAM=768m
TZ=Europe/Rome
```

### `urbex.env` and `urbex.sops.env`

What Urbex generates for an application that provides or uses something
([linked applications](manifest.md#linked-applications)). `urbex.env`
holds what has no password, such as `PGHOST` or `API_URL`;
`urbex.sops.env` holds the passwords, encrypted like `secrets.sops.env`.
The passwords are created by the first `apply` of the environment and
kept by every later one.

```sh
# Generated by urbex apply - do not edit: it is rewritten by every apply.
PGDATABASE=shop
PGHOST=db.shop.urbex.example.com
PGPORT=5432
PGUSER=api
```

Every `urbex apply` and `urbex deploy` rewrites both, so don't edit them; set the variable
the application reads in `env` of `urbex.yaml`, with a reference such as
`${db.host}`. `urbex secret` refuses a key that Urbex generates.

### `compose.yaml`

How the service runs: a Docker Compose file generated from `urbex.yaml`
by `urbex apply` and `urbex deploy`, overwritten each time - don't edit
it.

```yaml
services:
  app:
    image: git.urbex.example.com:3000/urbex/acme-app-api:${VERSION}
    restart: unless-stopped
    env_file:
      - config.env
      - path: ${URBEX_SECRETS_FILE:-secrets.env}
        required: false
        format: raw
      - path: ${URBEX_SECRETS_LINES_FILE:-secrets.lines.env}
        required: false
    environment:
      PORT: "8080"
    ports:
      - "8080:8080"
    healthcheck:
      test: ["CMD-SHELL", "if command -v wget >/dev/null 2>&1; then wget -q -O /dev/null 'http://localhost:8080/healthz'; elif command -v curl >/dev/null 2>&1; then curl -fsS -o /dev/null 'http://localhost:8080/healthz'; else echo 'urbex healthcheck: the image has neither wget nor curl' >&2; exit 1; fi"]
      interval: 30s
      timeout: 5s
      retries: 3
```

`VERSION` comes from `version.env`; the image is
`<gitea>/<org>/<project>-<service>`. The secrets with several lines are in
a file of their own, because Compose's raw format takes one line per
value.

For an application from a published image, the image is the one it
declares, and `VERSION` carries the tag and the digest, so that Docker
pulls exactly the recorded digest:

```yaml
services:
  app:
    image: docker.io/library/nginx:${VERSION}
    restart: unless-stopped
    env_file:
      - config.env
      - path: ${URBEX_SECRETS_FILE:-secrets.env}
        required: false
        format: raw
      - path: ${URBEX_SECRETS_LINES_FILE:-secrets.lines.env}
        required: false
    ports:
      - "80:80"
```

Such an application receives no `PORT`, and its port is published only
when `urbex.yaml` declares one.

An application that uses others also loads the generated files, and has
a service `wait` that it depends on. The wait probes what the
application uses and exits once they are healthy, so the application
starts only then ([ADR-0031](../decisions/0031-readiness-between-stacks.md)):

```yaml
services:
  app:
    image: docker.io/library/caddy:${VERSION}
    restart: unless-stopped
    depends_on:
      wait:
        condition: service_completed_successfully
    env_file:
      - config.env
      - path: ${URBEX_SECRETS_FILE:-secrets.env}
        required: false
        format: raw
      - path: ${URBEX_SECRETS_LINES_FILE:-secrets.lines.env}
        required: false
      - urbex.env
      - path: ${URBEX_GENERATED_SECRETS_FILE:-urbex.secrets.env}
        required: false
        format: raw
      - path: ${URBEX_GENERATED_SECRETS_LINES_FILE:-urbex.secrets.lines.env}
        required: false
    ...

  # Holds the application back until what it uses answers; see
  # docs/decisions/0028-application-model.md (Order between stacks).
  wait:
    image: docker.io/library/postgres:17-alpine
    restart: "no"
    command: ...
```

The wait has no environment, and so no secret. Komodo leaves it out of
the Stack's state, so that the Stack shows as running once the
application runs.

## The platform's folders

`platform/` holds the platform's own services
([ADR-0027](../decisions/0027-service-conventions.md)), written by
`urbex bootstrap`:

- `keycloak/`, `observability/` (Prometheus, Loki, Grafana - with
  `prometheus.yml` and Grafana's provisioning and dashboards) and, with
  Cloudflare, `tunnel/` are **deployed from here** by the Komodo Stacks
  `urbex-keycloak`, `urbex-observability`, `urbex-tunnel`, like a
  project service: `compose.yaml`, `config.env`, and `secrets.sops.env`
  - Keycloak's and Grafana's admin passwords, the tunnel's token -
  encrypted with SOPS and decrypted on the LXC at deploy time. A push
  that changes them is deployed by the GitOps Procedure. Bootstrap
  rewrites them: change the CLI's files, or the values in
  `~/.urbex/credentials.yaml`, rather than these.
- `telemetry/<lxc>/` is the telemetry agent (Grafana Alloy) of each LXC
  - the platform's, written by bootstrap, and every project
  environment's, written by `urbex apply` and removed by `urbex
  destroy` - deployed by the Stack `urbex-telemetry-<lxc>`, tagged
  `agent`: `compose.yaml` and `config.alloy`, which says how the LXC's
  logs and metrics are labelled.
- `technitium/`, `gitea/`, `komodo/` hold **copies** of the compose
  files their Stacks deploy from their servers (`/opt/urbex`): Komodo
  can't depend on Forgejo or Technitium to deploy them, and `urbex
  bootstrap` restores them if a redeploy breaks one. The copies are for
  review; no secret is in them.

## How a change is deployed

1. A commit lands on `main` of the GitOps repo (a push, a merged pull
   request, `urbex`, or the `urbex-release` Action).
2. Forgejo calls Komodo's webhook for the `urbex-deploy` Action. It runs
   the `urbex-gitops` Procedure, one run at a time, which does *deploy if
   changed* on every Urbex Stack. Commits close together share a run.
3. Each Stack compares its folder with what it last deployed. Only a
   Stack whose `compose.yaml`, `version.env`, `config.env`,
   `secrets.sops.env`, `urbex.env` or `urbex.sops.env` changed is
   redeployed (`docker compose pull` and
   `up -d` on its LXC); an unrelated commit restarts nothing.
4. The same Action also runs every 15 minutes, which catches anything
   a webhook missed.
5. For an application that uses others, `urbex-compose` first runs the
   wait alone. If what the application uses is not healthy, the deploy
   fails and the running version stays up. The `urbex-reconcile`
   Action deploys it once they are healthy.

Komodo caches the repo for a few seconds after reading it: a commit
pushed within ~5 seconds of the previous one can wait for the next run.
`urbex` commands account for this.

Only `main` is deployed: other branches are for pull requests.

## Who writes what

| Path | Written by | When |
|---|---|---|
| `urbex.platform.yaml` | you | Once, then when the platform changes. |
| `.sops.yaml` | `urbex bootstrap` | Every run (from the age key). |
| `…/version.env` | `urbex apply` (new staging; for an application from a published image, its first apply in each environment), `urbex deploy`, `urbex promote`, the `urbex-release` Action (when `TRACK=main`), you | Each deploy. |
| `…/config.env` | `urbex apply`, you | When `env` in `urbex.yaml` changes, or by hand. |
| `…/urbex.applied.env` | `urbex apply` | When `env` in `urbex.yaml` changes. |
| `…/secrets.sops.env` | `urbex apply` (placeholder), `urbex secret`, `sops` | When secrets change. |
| `…/compose.yaml` | `urbex apply`, `urbex deploy` | When `urbex.yaml` changes. |
| `…/urbex.env`, `…/urbex.sops.env` | `urbex apply`, `urbex deploy` | Every run, for an application that provides or uses something. |
| `state/allocations.json` | `urbex plan`, `apply`, `destroy` | New and removed LXCs. |
| `state/known_hosts` | Ansible (through `bootstrap`, `apply`), `urbex` | New and removed LXCs. |
| `terraform/`, `ansible/` | `urbex bootstrap`, `plan`, `apply`, `destroy` | Every run. |

Since `urbex` and Komodo both push, pull before you edit by hand
(`git pull --rebase`). `urbex` itself pulls, rebasing its own commits,
before every change.

## Infrastructure files

- **`terraform/base/`** - the base-service LXCs.
  **`terraform/projects/<project>/<env>/`** - one environment's LXCs.
  Each has its `terraform.tfstate` committed next to it
  ([ADR-0013](../decisions/0013-terraform-state-in-gitops-repo.md)),
  and a `terraform.auto.tfvars.json` with the inputs. The Proxmox token
  is passed through the environment, never written.
- **`ansible/`** - playbooks and roles that configure the LXCs.
  Generated passwords reach them through Ansible's environment, never
  files in the repo.
- **`state/allocations.json`** - the ledger of project LXC addresses:

  ```json
  {
    "entries": {
      "acme-app-api-staging": { "vmid": 9100, "ip": "192.168.1.210" }
    },
    "nextVmid": 9101,
    "nextIpOffset": 211
  }
  ```

- **`state/known_hosts`** - the SSH host keys of the LXCs, which Ansible
  connects to with this file only. An LXC seen for the first time is
  trusted and recorded; one whose key changes is refused. When `urbex`
  creates an LXC that wasn't there (`bootstrap`, `apply`) or destroys one
  (`destroy`, `teardown`), it forgets the key recorded for its address
  first - the address may have belonged to another LXC. Being in the
  repo, the trust is the same on every machine that runs `urbex`. Host
  keys are public: nothing secret here.

The Terraform state and inputs hold no secrets: the LXCs get only the
SSH public key from Terraform; passwords are set by Ansible.
