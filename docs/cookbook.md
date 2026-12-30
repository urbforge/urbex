# Cookbook

Recipes for what you do with Urbex after [getting started](getting-started.md).
Each one says what to run and what happens; details of every command are in
the [CLI reference](reference/cli.md), of every file in
[the GitOps repo reference](reference/gitops-repo.md).

The examples use project `acme-app` with a service `api`, Forgejo at
`192.168.1.200:3000`, and `URBEX_GITOPS_REPO` pointing at your working
copy of the GitOps repo.

**Shipping**

- [Ship a change to staging](#ship-a-change-to-staging)
- [Release and promote to production](#release-and-promote-to-production)
- [Release by hand with git](#release-by-hand-with-git)
- [Release something other than what staging runs](#release-something-other-than-what-staging-runs)
- [Fix production quickly](#fix-production-quickly)
- [Roll back production](#roll-back-production)
- [Hold staging on a version, then follow main again](#hold-staging-on-a-version-then-follow-main-again)
- [Deploy a specific commit](#deploy-a-specific-commit)
- [Gate production behind a pull request](#gate-production-behind-a-pull-request)

**On the internet**

- [Put the platform on the internet](#put-the-platform-on-the-internet)
- [Publish a service](#publish-a-service)
- [Deploy a web frontend](#deploy-a-web-frontend)
- [Let someone else into Forgejo and Komodo](#let-someone-else-into-forgejo-and-komodo)
- [Protect an endpoint with a role](#protect-an-endpoint-with-a-role)

**Configuration and secrets**

- [Change configuration](#change-configuration)
- [Add, rotate, or remove a secret](#add-rotate-or-remove-a-secret)
- [Edit secrets with sops directly](#edit-secrets-with-sops-directly)

**Shape of a project**

- [Add a service](#add-a-service)
- [Check urbex.yaml in CI](#check-urbexyaml-in-ci)
- [Keep applications from images up to date](#keep-applications-from-images-up-to-date)
- [Use your own Dockerfile](#use-your-own-dockerfile)
- [Several services in one repo](#several-services-in-one-repo)
- [Change a port or the healthcheck](#change-a-port-or-the-healthcheck)
- [Give a service more CPU, memory, or disk](#give-a-service-more-cpu-memory-or-disk)
- [Run an application in a VM](#run-an-application-in-a-vm)
- [Keep an application's data](#keep-an-applications-data)
- [Back up and restore an application's data](#back-up-and-restore-an-applications-data)
- [Rebuild the platform after a full loss](#rebuild-the-platform-after-a-full-loss)
- [Mount a NAS share](#mount-a-nas-share)
- [Give an application a device of the node](#give-an-application-a-device-of-the-node)
- [Link a database to the applications that use it](#link-a-database-to-the-applications-that-use-it)
- [Upgrade PostgreSQL to a new major version](#upgrade-postgresql-to-a-new-major-version)
- [Run a home lab app from its image](#run-a-home-lab-app-from-its-image)
- [Run Jellyfin with a NAS](#run-jellyfin-with-a-nas)
- [Run a stack of linked apps: Paperless-ngx with PostgreSQL and Redis](#run-a-stack-of-linked-apps-paperless-ngx-with-postgresql-and-redis)
- [Run a distributed stack: the *arr stack with Jellyfin and a NAS](#run-a-distributed-stack-the-arr-stack-with-jellyfin-and-a-nas)
- [Several projects on one platform](#several-projects-on-one-platform)
- [Decommission an environment or a project](#decommission-an-environment-or-a-project)
- [Remove the whole platform](#remove-the-whole-platform)

**Operating**

- [Find every endpoint](#find-every-endpoint)
- [Resolve a service by name on the LAN](#resolve-a-service-by-name-on-the-lan)
- [See what runs where](#see-what-runs-where)
- [Read logs, watch resources](#read-logs-watch-resources)
- [Run urbex from a container](#run-urbex-from-a-container)
- [Run urbex from another machine or a new agent session](#run-urbex-from-another-machine-or-a-new-agent-session)
- [A push didn't deploy](#a-push-didnt-deploy)
- [Pull from Docker Hub through a cache](#pull-from-docker-hub-through-a-cache)
- [A build or a deploy failed](#a-build-or-a-deploy-failed)
- [The reconciler holds applications back](#the-reconciler-holds-applications-back)
- [The reconciler is not running](#the-reconciler-is-not-running)
- [A disk is filling up, or a machine is running out of memory](#a-disk-is-filling-up-or-a-machine-is-running-out-of-memory)
- [The backups alert](#the-backups-alert)
- [Get the alerts on Telegram or Discord](#get-the-alerts-on-telegram-or-discord)
- [An LXC was recreated](#an-lxc-was-recreated)
- [Bootstrap was interrupted](#bootstrap-was-interrupted)
- [Ansible refuses an LXC: host key changed](#ansible-refuses-an-lxc-host-key-changed)
- [The LXCs can't resolve names](#the-lxcs-cant-resolve-names)
- [Technitium is not answering](#technitium-is-not-answering)
- [Drive Urbex from an LLM agent](#drive-urbex-from-an-llm-agent)
- [Known limitations and workarounds](#known-limitations-and-workarounds)

---

## Ship a change to staging

```sh
git commit -am "Paginate the orders endpoint"
git push origin main
```

That's all. Komodo builds the commit (`acme-app-api:<short hash>`), sets
staging to it with a commit to the GitOps repo, and deploys it, usually
within a couple of minutes. Watch it with:

```sh
urbex status staging
```

or in Komodo's UI: the `urbex-release` Action run, then the
`acme-app-api-staging` Stack.

Branches and pull requests on the project repo work as usual - only what
lands on `main` is built.

## Release and promote to production

```sh
urbex release      # v0.4.0 on the commit staging runs
urbex promote      # prod runs v0.4.0
```

`release` picks the next patch version (`--version v0.5.0` for another)
and tags **the commit staging runs**, so the release is exactly what was
tested. Komodo publishes that commit's images under the version - no
rebuild. `promote` finds the release on staging's commit and writes it
into prod's version files.

If staging runs a commit that isn't released, `promote` refuses and says
so: release first.

## Release by hand with git

A release is just a tag, so this is equivalent to `urbex release`:

```sh
git tag -a v0.4.0 -m "Release 0.4.0" 3f9c2e1   # the commit staging runs
git push origin v0.4.0
```

Only `vMAJOR.MINOR.PATCH` tags are releases; anything else
(`v1.0.0-rc.1`, `nightly`) is ignored. `urbex status staging` shows the
commit staging runs.

## Release something other than what staging runs

```sh
urbex release --ref main          # main's head, built or not
urbex release --ref 3f9c2e1       # any commit
urbex release --ref v0.3.0        # e.g. re-tag an existing release
```

If `main` never built that commit (a tag on an old commit, say), Komodo
builds it first; the release takes a minute longer.

## Fix production quickly

Trunk-based: the fix goes on `main` like any change, then is released and
promoted.

```sh
git commit -am "Fix the null total on refunds" && git push
urbex status staging              # wait until staging runs the fix
urbex release && urbex promote
```

If `main` has moved on with things that must not reach production yet,
release the fix's commit explicitly and deploy it to prod:

```sh
urbex release --ref <fix-commit>
urbex deploy prod --version 0.4.1
```

## Roll back production

```sh
urbex deploy prod --version 0.3.2
```

The image of every release stays in the registry, so this is a commit to
the GitOps repo and a redeploy - no build. Equivalently, revert the
commit that changed `environments/prod/acme-app/*/version.env` and push.

If the bad release also changed configuration or secrets, those were
separate commits to prod's folder: revert them too.

## Hold staging on a version, then follow main again

To test something on staging without every push replacing it:

```sh
urbex deploy staging --version 0.4.0      # a release, or a commit hash
```

Deploying a version removes the `TRACK=main` line from staging's version
files, so pushes to `main` are still built but no longer deployed there.
To resume:

```sh
urbex deploy staging --follow-main        # back on main's head, and following it
```

## Deploy a specific commit

Every commit pushed to `main` has an image tagged with its short hash:

```sh
urbex deploy staging --version 8d41b07
```

Production only ever gets releases from `urbex promote`; `urbex deploy
prod --version <commit>` works, but skips the release - avoid it.

## Gate production behind a pull request

`urbex promote` and `urbex deploy prod` commit straight to the GitOps
repo. To have production changes reviewed instead:

1. In Forgejo, add a branch protection rule on `main` of `urbex/gitops`
   with **protected file patterns** `environments/prod/**`: direct
   pushes touching prod are refused, pull requests are not. Staging,
   which Komodo and `urbex` update directly, keeps working.
2. Change prod in a branch and open a pull request:
   ```sh
   cd ~/urbex-gitops && git pull && git switch -c promote-0.4.0
   sed -i 's/^VERSION=.*/VERSION=0.4.0/' environments/prod/acme-app/*/version.env
   git commit -am "acme-app 0.4.0 to prod" && git push -u origin promote-0.4.0
   ```
3. Merging it deploys: Komodo deploys what lands on `main`.

## Put the platform on the internet

With a domain on Cloudflare, add to `urbex.platform.yaml`:

```yaml
domain: example.com          # the Cloudflare zone
cloudflare:
  accountId: <account id>
  zoneId: <zone id of example.com>
  access:
    emails: [you@example.com]
```

then, with a token with the [permissions it needs](reference/credentials.md#cloudflare-api-token):

```sh
export URBEX_CLOUDFLARE_TOKEN=...
urbex bootstrap
```

```
Published on Cloudflare: Keycloak https://auth-urbex.example.com (its admin console behind Access), webhooks https://hooks-urbex.example.com;
behind Access: Forgejo https://git-urbex.example.com, Komodo https://komodo-urbex.example.com, Technitium https://dns-urbex.example.com, Grafana https://grafana-urbex.example.com, Prometheus https://prometheus-urbex.example.com, Loki https://loki-urbex.example.com.
```

Bootstrap adds a small LXC running `cloudflared`, sets up Access first
(the one-time PIN login if missing, a policy for the listed e-mails, an
application per protected service), then routes and DNS. Nothing on the
Proxmox side is opened to the internet. Names are one level under the
zone (`auth-urbex`), which Cloudflare's free certificate covers; with
Advanced Certificate Manager, `cloudflare.hostnames: nested` gives
`auth.urbex.example.com` instead.

## Publish a service

```yaml
# urbex.yaml
services:
  - name: api
    runtime: go
    port: 8080
    public: true
```

```sh
urbex apply staging     # https://api-staging-acme-app-urbex.example.com
urbex apply prod        # https://api-acme-app-urbex.example.com
```

The service's own authentication is its gate (Keycloak, at
`https://auth-urbex.example.com`, once realms are wired). Set `public:
false` and apply again to take it off the internet.

## Deploy a web frontend

```yaml
# urbex.yaml
frontend:
  type: web
  provider: cloudflare-pages
  buildCommand: npm ci && npm run build
  outputDir: dist
```

```sh
git commit -am "Add the frontend" && git push
urbex apply staging
```

The frontend is built with every push to `main`, like the services, and
staging serves it at `https://staging-acme-app-urbex.example.com`.
`urbex release` and `urbex promote` put the same build on
`https://acme-app-urbex.example.com`; `urbex deploy prod --version 0.3.0`
rolls it back. Each environment is a Cloudflare Worker with static
assets, `urbex-acme-app-web-<env>`; unknown paths serve `index.html`.

## Let someone else into Forgejo and Komodo

Add their e-mail to `cloudflare.access.emails` and run `urbex bootstrap`.
They open `https://git-urbex.example.com`, enter the address, and get a
PIN by e-mail. That opens the door; Forgejo and Komodo still ask for their
own login (`urbex-admin`, or accounts you create in them).

## Protect an endpoint with a role

Declare that the service uses Keycloak, and the roles it checks:

```yaml
services:
  - name: api
    runtime: go
    port: 8080
    public: true
    auth:
      keycloak: true
      roles: [member]
```

```sh
urbex apply staging
```

Each environment gets its realm, `acme-app-staging` and `acme-app-prod`,
with the role `member`; the service gets `KEYCLOAK_ISSUER` and
`KEYCLOAK_JWKS_URL` to validate the bearer tokens it receives (signature
with the realm's keys, issuer, expiry) and reads the roles from the
token's `realm_access.roles`. The sample service in `urbex-cli`'s
`e2e/app` does it with Go's standard library: `/` is public, `/member`
needs the role.

In staging there is a user per role, to try it:

```sh
urbex users staging        # test-member and its password, and the curl for a token
TOKEN=$(curl -s https://auth-urbex.example.com/realms/acme-app-staging/protocol/openid-connect/token \
  -d grant_type=password -d client_id=urbex-test -d username=test-member -d password=... | jq -r .access_token)
curl -H "Authorization: Bearer $TOKEN" https://api-staging-acme-app-urbex.example.com/member
```

A web frontend logs users in with the realm's `web` client
(authorization code with PKCE). Production's realm has no test users:
create real ones in Keycloak's console (*acme-app-prod → Users*) and give
them the role.

## Change configuration

Change the service's `env` block in `urbex.yaml`, then:

```sh
urbex plan staging    # names the variables added, changed and removed
urbex apply staging   # the service restarts with them
```

`apply` takes `env` from the `urbex.yaml` you have, so before
`urbex apply prod` check out what production should be configured with.

For a value that belongs to one environment and not to the project, edit
the service's `config.env` in the GitOps repo instead:

```sh
cd $URBEX_GITOPS_REPO && git pull
$EDITOR environments/staging/acme-app/api/config.env
git commit -am "acme-app staging: enable the new checkout" && git push
```

Komodo redeploys the service with it. A value edited there wins over
`urbex.yaml` and is kept by later applies, which name it; how to go back:
[`config.env`](reference/gitops-repo.md#configenv).

## Add, rotate, or remove a secret

```sh
printf %s "$DB_PASSWORD" | urbex secret set prod api DB_PASSWORD   # add or rotate
urbex secret list prod api                                         # names only
urbex secret unset prod api DB_PASSWORD
```

The value is read from standard input (never from the command line),
encrypted with SOPS for the platform's age key into
`environments/prod/acme-app/api/secrets.sops.env`, committed, and pushed;
the service is redeployed with the new value in its environment. Needs
`sops` and `URBEX_AGE_KEY`.

The service gets the value exactly as it is, `$`, `#` and quotes
included. A file with several lines works too:

```sh
urbex secret set prod api TLS_KEY < tls.key
```

Secrets are per environment: setting one in staging doesn't set it in
prod.

## Edit secrets with sops directly

The files are ordinary SOPS dotenv files, encrypted according to the
repo's `.sops.yaml`:

```sh
export SOPS_AGE_KEY="$URBEX_AGE_KEY"
cd $URBEX_GITOPS_REPO && git pull
sops environments/prod/acme-app/api/secrets.sops.env    # opens the decrypted file in $EDITOR
git commit -am "acme-app prod: rotate DB_PASSWORD" && git push
```

Write each secret as `KEY=value`, with no spaces around `KEY` and no
quotes: the service would get the quotes too. For a value with several
lines use `urbex secret set`.

A service with no secrets has a placeholder file (a comment, not
encrypted); `urbex secret set` replaces it. Don't delete the file - the
Stack expects it.

## Add a service

```yaml
# urbex.yaml
services:
  - name: api
    runtime: go
    port: 8080
  - name: worker
    runtime: go
    port: 9000
```

```sh
git commit -am "Add the worker" && git push
urbex apply staging      # a new LXC, Build, folder, and Stack for the worker
```

The other services are untouched. Staging then runs the worker built from
`main`. For prod, `urbex apply prod`, then release and promote as usual -
releases made before the worker existed have no image for it.

## Check urbex.yaml in CI

`urbex validate` lists every error `urbex plan` would find in
`urbex.yaml` itself, and exits non-zero. It needs no credentials, no
platform and no network, so a pull request with a wrong file can fail
before it is merged - on Forgejo or on the forge you mirror from. On
GitHub, `.github/workflows/urbex.yml`:

```yaml
name: urbex.yaml
on:
  pull_request:
    paths: [urbex.yaml]
jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: urbex validate
        shell: bash
        run: |
          url=https://github.com/urbforge/urbex-cli/releases/download/v0.3.2
          file=urbex_${url##*/v}_linux_amd64.tar.gz
          curl -fsSLO "$url/$file"
          curl -fsSL "$url/checksums.txt" | grep " $file\$" | sha256sum -c
          tar xzf "$file" -C /tmp urbex
          /tmp/urbex validate
```

Use the version of `urbex` you deploy with: a newer one can accept what
yours refuses. What depends on the platform - its shares, Cloudflare for
a web frontend, the VMs' image - is still checked by `urbex plan`;
`validate` says so when the project uses them.

## Keep applications from images up to date

An application from a published image runs the digest it was given
until you move it: a security fix in nginx, PostgreSQL or Vaultwarden
reaches it only through you. Check now and then, and when an image's
project announces a vulnerability:

```sh
urbex updates
```

It lists, per environment, the newer images: the tag you asked for
moved (`urbex deploy <env> --update` runs it), a newer minor or patch
(`urbex deploy <env> --app <app> --version <tag>`), a new major (read
its release notes first). See [`urbex updates`](reference/cli.md#urbex-updates).

Pin a tag that receives fixes - `1.31` rather than `1.31.9` - so that
`--update` picks them up, and follow the project's security notices.
A case in point, [NGINX2Root](https://xint.io/blog/nginx2root-remote-code-execution)
(CVE-2026-123007): remote code execution in nginx 1.9.5 to 1.31.8 when
it serves **HTTP/2**, fixed in 1.31.9. Through the Cloudflare Tunnel an
application is reached over HTTP/1.1, but don't turn on HTTP/2 in an
nginx older than 1.31.9, and move such an image to `1.31` with
`urbex deploy <env> --app <app> --version 1.31`.

## Use your own Dockerfile

```yaml
services:
  - name: web
    runtime: docker
    dockerfile: ./web/Dockerfile      # built with ./web as context
    port: 3000
    healthcheck: /health
```

The container gets `PORT` set to `port`; a healthcheck runs `wget`, or
`curl`, inside the container, so the image needs one of them. With
`healthcheck: tcp`, healthy once something listens on the port, a shell
is enough.

## Several services in one repo

For Go, `./cmd/<service>` is built if it exists, so one module can hold
several services:

```
acme-app/
  go.mod
  cmd/api/main.go
  cmd/worker/main.go
```

For other languages, give each service its own Dockerfile
(`runtime: docker`). See [runtimes](reference/manifest.md#runtimes).

## Change a port or the healthcheck

Edit `urbex.yaml`, commit, then regenerate the compose files:

```sh
urbex deploy staging --follow-main     # staging: regenerate and keep following main
urbex deploy prod --version 0.4.0      # prod: regenerate at its current release
```

`deploy` rewrites `compose.yaml` in each service's folder from the
manifest. A changed port is also where the service is reached:
`http://<ip>:<new port>`.

## Give a service more CPU, memory, or disk

```yaml
services:
  - name: api
    resources: { cpu: 2, memory: 2Gi, disk: 20Gi }
```

```sh
urbex plan prod      # read the plan: a disk change may replace the LXC
urbex apply prod
```

CPU and memory change in place; growing a disk usually does too, but
read the plan. If the LXC is replaced, `apply` redeploys onto it. An LXC
with named volumes is never replaced: `apply` refuses the change.

## Run an application in a VM

For an application that needs what an unprivileged LXC can't do without
root - `keyctl`, mounting NFS or SMB itself, FUSE - ask for a VM
([ADR-0033](decisions/0033-vm-for-keyctl-mount-fuse.md)). Everything
else stays in LXCs.

1. Once per platform, put the Debian 13 cloud image on the node and name
   it in `urbex.platform.yaml` as `proxmox.vmImage` - see
   [a VM image](reference/platform-config.md#a-vm-image).
2. In `urbex.yaml`:
   ```yaml
   services:
     - name: web
       image: docker.io/library/nginx
       version: "1.31"
       port: 80
       healthcheck: /
       machine: vm
   ```
3. `urbex apply prod`. The first time, it builds urbex's VM template
   (about five minutes), then the VM, a linked clone of it:
   ```
   Running in a VM (machine: vm): web.
   Preparing the VM template urbex-vm-template (version 80099cbbca4d) from local:import/debian-13-genericcloud-amd64.qcow2...
   VM template ready: new VMs are linked clones of urbex-vm-template (9080).
   ...
   Deployed acme-app (prod):
     web              http://192.168.1.233:80  1.31@sha256:689fbc6a...
   ```

The VM is `<project>-<service>-<env>` in the pool, with its address from
the allocation ledger, Periphery, its internal DNS name, and its logs and
resources in Grafana, like an LXC. The next VMs reuse the template and
take about half a minute. A VM has 1 core, 1 GiB of memory with
ballooning and an 8 GiB disk unless `resources` says otherwise. Its
named volumes are disks of the VM, mounted at the same paths as in an
LXC ([volumes](reference/manifest.md#volumes)); shares are not available
in a VM yet, and a VM has no boot order
([known limitations](known-limitations.md)).

## Keep an application's data

Declare a named volume where the application writes:

```yaml
services:
  - name: vault
    image: vaultwarden/server
    version: "1.37.5"
    port: 80
    volumes:
      - { name: data, path: /data, size: 5Gi }
```

```sh
urbex apply prod
```

What happens. With a token that has the permissions of the setup, the
server's administrator has nothing to do:

1. Urbex asks Proxmox for a disk of `size` (default `10Gi`) on
   `proxmox.storagePool` and mounts it on the application's LXC at
   `/srv/volumes/vault/data`, with `backup=1`. This is done through the
   Proxmox API, with the token of the platform, which needs to manage
   the LXC and allocate disks on `proxmox.storagePool` (see
   [the token](reference/credentials.md#proxmox-api-token)).
2. If Proxmox can't mount it into the running LXC at once, `apply` says
   so and restarts the LXC once.
3. The compose file declares `data` as a Docker volume on that folder.
   The first time, Docker fills it with what the image keeps at
   `/data`, owners included, so an image that doesn't run as root can
   write to it.
4. The application starts only when the folder is a mount point.

The volume is kept across deploys, updates, re-applies and changes of
`resources`, and included in Proxmox's backups of the LXC. To grow it,
raise `size` and apply again; it can't shrink. A change that would make
Terraform replace the LXC is refused, since Proxmox would delete the
volume with it, and so is removing the application from `urbex.yaml`.
`urbex destroy prod` refuses too, until you add `--delete-data`, and
`urbex apply prod --delete-data` deletes an application you removed from
`urbex.yaml`, with its volumes. See [volumes](reference/manifest.md#volumes).

## Back up and restore an application's data

Proxmox's backups do the job for a whole machine: a backup
(`vzdump`) of the application's LXC includes its named volumes, because
Urbex mounts them with `backup=1`. Shares are not included; the NAS
backs those up. In the backup's log:

```text
INFO: including mount point rootfs ('/') in backup
INFO: including mount point mp0 ('/srv/volumes/vault/data') in backup
```

Back up from the Proxmox UI (the LXC, *Backup*, *Backup now*), with a
backup job of the node, or with `vzdump`:

```sh
vzdump <vmid> --storage local --mode snapshot --compress zstd
```

`snapshot` mode stops the application for only a few seconds. The LXC
is `<project>-<application>-<env>` in Proxmox, in the pool `urbex`, and
its VMID is shown next to it.

**Look at the data without touching the application**: restore to a new
VMID, in the platform's pool. From the UI: the archive on the backup
storage, *Restore*, a free CT ID. Or as root on the node (9198 is a
free VMID):

```sh
pct restore 9198 local:backup/vzdump-lxc-<vmid>-<date>.tar.zst \
  --storage local-zfs --pool urbex
```

The volume comes back as a mount point at
`/srv/volumes/<application>/<name>`, with the data it held at backup
time. The copy has the same hostname, IP address and MAC address as the
original, so don't start the two together: stop the original first, or
give the copy another address (*Network* on the copy) before starting
it. Urbex doesn't know about the copy, so delete it when you are done.

**Put the application back as it was at backup time**: with
[`backups.proxmox`](reference/platform-config.md#backups) set, Urbex
restores the machine for you, from its newest backup or the newest at
or before `--at`:

```sh
urbex restore prod --machine vault --from proxmox            # says which backup
urbex restore prod --machine vault --from proxmox --yes      # restores it
```

It stops the LXC, restores the backup over it and starts it again
([reference](reference/cli.md#urbex-restore)). By hand, for a backup
Urbex didn't take: shut down its LXC, then restore over it. From the
UI: the LXC, *Backup*, the archive, *Restore*. Or:

```sh
pct shutdown <vmid>
pct restore <vmid> local:backup/vzdump-lxc-<vmid>-<date>.tar.zst \
  --storage local-zfs --force
pct start <vmid>
```

The restore deletes the LXC's disks, its volume included, and writes
the archive's in their place. Whatever the application wrote after the
backup is lost. The disks get new names, and the LXC's root disk no
longer shares blocks with the template, so it takes its full size on
the storage. Then:

```sh
urbex apply prod
```

`apply` finds the volume where it expects it: Terraform has no changes,
no mount point is added, and the application runs on the restored data.

With an API token instead of root, the same restore is a `POST` to
`/nodes/<node>/lxc` with `ostemplate=<archive>`, `restore=1`, `vmid`,
`storage` and, for a new VMID, `pool`; add `force=1` to restore over an
existing LXC. The token needs to allocate the LXC in the pool and read
the backup storage.

**Put only the data back**, not the whole machine: with the file layer
([`backups.files`](reference/platform-config.md#backups)) on, each
backup run copies the application's named volumes - a PostgreSQL as its
dumps - off the node with restic, and Urbex puts them back into the
running environment, as one run left them:

```sh
urbex restore prod                    # says which run, and what it stops
urbex restore prod --yes              # every application with data
urbex restore prod --app vault --yes  # one application only
```

It stops the applications meanwhile, and starts them again
([reference](reference/cli.md#an-environments-data-from-the-file-layer)).
Leave a cache out of the copies with `backup: false` on its volume, and
flush to disk first with `backup.before`
([manifest](reference/manifest.md#backup)).

## Rebuild the platform after a full loss

The node is gone, and the workspace with it. What's left: the **age key**
and the **backup password** you kept in a password manager, and the
backups' **target** - the bucket, or the NAS share - with the copy of
`urbex.platform.yaml` and `urbex.credentials.age` that each
`urbex bootstrap` keeps there
([ADR-0036](decisions/0036-backups-and-restore.md), point 7). That is
enough. Rehearse it on a test node once in a while: the steps below are
the drill run on urbex's own test node.

1. **A new node, a new workspace.** Install Proxmox, and create what the
   [getting started](getting-started.md) asks: the pool, a Proxmox API
   token, the LXC template; a Cloudflare token if the platform used
   Cloudflare. Then a workspace, with `urbex-op init` (a new SSH key),
   and store the two tokens, the age key and the backup password:

   ```sh
   urbex-op set proxmoxToken
   urbex-op set cloudflareToken
   urbex-op set ageKey
   urbex-op set backupPassword
   ```

   With a bucket, also the bucket's key (`backupS3AccessKeyId`,
   `backupS3SecretAccessKey`).

2. **The copy.** Download `urbex.platform.yaml` and
   `urbex.credentials.age` from the target into a folder of the
   workspace: from the bucket's prefix (its web console, `rclone`, `aws
   s3 cp`), or from the share's folder on the NAS. They sit next to the
   restic repository's `config`, `data/`, `snapshots/`.

3. **Bootstrap from the backups:**

   ```sh
   urbex bootstrap --restore --config copy
   ```

   It puts the lost platform's credentials back (your new tokens stay),
   takes `urbex.platform.yaml` with your new SSH key in it, and creates
   the platform. Check `proxmox` in `urbex.platform.yaml` first if the new
   node differs from the lost one (its name, the storage): stop at the
   first error, edit, run again. With a share target it stops after
   creating the LXCs and prints the `pct set` commands: run them on the
   node as root, then the same command again. Then it restores the
   forge's and Komodo's data, takes the restored GitOps repo as the
   working copy, deploys the platform, restores Keycloak's data, and
   lists the environments. `--at "2026-11-25"` picks an older backup run
   ([reference](reference/cli.md#rebuild-a-lost-platform---restore)).
   On urbex's test node, the drill printed (the Ansible output left out):

   ```text
   Restored the lost platform's credentials into ~/.urbex/credentials.yaml (the Proxmox and Cloudflare tokens are yours).
   Took urbex.platform.yaml from copy: check its proxmox section if the new node isn't the lost one.
   Its proxmox.sshPublicKey is this workspace's now (home/.ssh/urbex.pub): the lost one went with the old workspace.
   ...
   The backups' share isn't bound into the platform's LXCs yet, and binding a folder of the node needs root@pam: on the node, as root, run
     pct set 9000 -mp0 /srv/urbex-backup,mp=/mnt/urbex-backup
     pct set 9001 -mp0 /srv/urbex-backup,mp=/mnt/urbex-backup
     pct set 9003 -mp0 /srv/urbex-backup,mp=/mnt/urbex-backup
   then 'urbex bootstrap --restore' again, which goes on from there.
   ```

   and, run again:

   ```text
   Resuming the bootstrap --restore begun on this node.
   Technitium doesn't know the stored API token: minting a new one.
   The backup run of 2026-12-05 16:25 CET:
     gitea     snapshot ebd75593 of 2026-12-05 16:25:39
     komodo    snapshot 9787f52e of 2026-12-05 16:25:47
   Restored gitea, komodo to 2026-12-05 16:25.
   The working copy ~/urbex-gitops is the restored GitOps repo now, with the new platform's Terraform state.
   ...
   Restored keycloak to 2026-12-05 16:25.
   Restored the platform from the backup run of 2026-12-05 16:25 CET.
   Next, for each environment - in a clone of its project's repo, on the restored forge:
     demo (prod)              urbex apply prod, then urbex restore prod --yes
     demo (staging)           urbex apply staging, then urbex restore staging --yes
     keeptest (prod)          urbex apply prod, then urbex restore prod --yes
   ```

   About 25 minutes, most of it creating the LXCs and restoring
   Komodo's database.

4. **Each environment.** Clone each project's repo from the restored
   forge (its repositories are back), then in it:

   ```sh
   urbex apply prod          # the environment's LXCs, new; with a share target, its pct set
   urbex restore prod        # which run, what it stops
   urbex restore prod --yes  # its volumes and databases, as the backup left them
   ```

   `apply` forgets the lost LXCs and creates them again, at the same
   addresses. With a share target, `apply` prints the `pct set` that
   binds the share into the machines with data: run it, `apply` again,
   then restore:

   ```text
   The backup run of 2026-12-05 16:26 CET:
     db           its databases, from their dumps, snapshot 4afa7d88 of 2026-12-05 16:25:56
     files        its volumes, snapshot 957c71e2 of 2026-12-05 16:26:02
   Stopping keeptest-files-prod...
   db: recreating its databases from the dumps...
   db: restored.
   files: restored.
   Restored db, files to 2026-12-05 16:26.
   ```

5. **After.** `urbex status` and `urbex doctor`; the next `urbex-backup`
   run backs up the new platform into the same repository, and the old
   snapshots are still there.

**If a PBS survived** - on another device, as it should be - the
machines can come back whole from the Proxmox layer instead, faster and
with everything on their disks, the projects' too. On the new node, as
root:

1. Add the PBS as a storage (*Datacenter*, *Storage*, *Add*, *Proxmox
   Backup Server*: the server, the datastore, a token that may read it,
   the fingerprint), with the same name as `backups.proxmox.storage`.
   Give the backup token its role on it (see
   [`backups.proxmox.storage`](reference/platform-config.md)).
2. Restore each machine onto its VMID, in the pool, and start it - the
   platform's, then the projects':

   ```sh
   pct restore 9000 <pbs>:backup/ct/9000/<date> --storage local-zfs --pool urbex --unprivileged 1
   pct start 9000
   ```

   Only root can restore a machine with a bind mount (the backups'
   share, an app share), and Proxmox's token-based permissions hide the
   backups of machines that no longer exist: do it as root, in a shell
   that survives a dropped connection (`nohup`), or from the UI (the
   PBS storage, *Backups*, the machine's newest, *Restore*).
3. Give each machine the new workspace's SSH key: `pct restore` keeps
   the old `authorized_keys` and ignores `--ssh-public-keys`.

   ```sh
   pct exec 9000 -- sh -c 'cat >> /root/.ssh/authorized_keys' < urbex.pub
   ```

Then, in the new workspace, with the age key and the backup password
stored, and the copy fetched next to the backups:

```sh
urbex bootstrap --config ./copy
```

It puts the credentials back from the copy, takes the GitOps repo from
the restored forge, sets the workspace's SSH key in
`urbex.platform.yaml` and runs as usual over the machines: nothing is
created, the LXC template is rebuilt with the new key. The projects'
machines are back too, data included - no `urbex restore <env>` needed.
For a machine whose PBS backup is missing or too old, `urbex apply` and
`urbex restore <env>` bring it back from the file layer.

## Mount a NAS share

A share is a folder that already exists on the Proxmox node, such as a
NAS's media library. Urbex mounts it into the application's LXC and never
changes or deletes it. Binding a folder of the node needs `root@pam`,
which an API token never has, so the steps are split between the
administrator of the node and whoever runs `urbex`. The first two are
done once per NAS folder, on the node.

**1. Mount the NAS on the node.** Either in `/etc/fstab`, or as a Proxmox
storage (*Datacenter* → *Storage* → *Add* → *NFS* or *SMB/CIFS*), which
mounts it at `/mnt/pve/<storage>`. For a share that is only bound into
LXCs, `/etc/fstab` is the simpler one: Proxmox may create folders of its
own on a storage when it activates it (`images/`, `dump/`, ..., depending
on the storage's content types), and on a NAS you would rather it
didn't. If you add a storage, check what appeared on the NAS. In step 3
use the folder the application needs, not the whole export.

**2. Make the files accessible to user 100000.** The LXCs are
unprivileged: root in the container is user 100000 on the node, and the
users above it are shifted the same way (user 1000 in the container is
100000 + 1000). A file the node sees as owned by someone else shows up as
`nobody` in the container, and an empty or read-only folder is the
usual symptom. Make the NAS present the files as user 100000.

For NFS, in the export on the NAS:

```
/volume1/media  <node-ip>(rw,sync,all_squash,anonuid=100000,anongid=100000)
```

Export it to the Proxmox node's address only (`192.168.1.10`, for
instance), not to the whole network: `all_squash` makes every client
that can write there act as user 100000, so any host in the range would
write to the NAS as the user the containers use.

`all_squash` also makes every user of the container write as 100000, so
a file that user 1000 writes in the container shows up there as owned by
root. An application that checks the owner of its files, as some do when
they start, may need to run as root, or the NAS must keep its own owners
(below).

For SMB, in the mount options of the storage or of `/etc/fstab`:

```
//nas/media  /mnt/nas/media  cifs  credentials=/root/.nas-credentials,uid=100000,gid=100000,file_mode=0664,dir_mode=0775  0  0
```

Check it on the node, with numeric ids:

```sh
ls -ln /mnt/pve/nas/media | head
```

With NFS, the owner column must read `100000` (with the export above,
every file does). With SMB, it doesn't tell you anything: the client
shows every file and folder as owned by `100000`, as `uid=` and `gid=`
say, even a folder the NAS denies, and writing there from the container
still gives `Permission denied`. What decides is what the NAS lets the
user of the credentials do: check it on the NAS, or write a test file
from the node:

```sh
touch /mnt/nas/media/.urbex-test && rm /mnt/nas/media/.urbex-test
```

If the NAS must keep its own owners, give user 100000 read access
there instead, and mount the share read-only. With an NFS export that
squashes only root (`root_squash`, the default, without `all_squash`),
the folder must also be readable by the user that the node's root
becomes on the NAS, usually `nobody`. Otherwise Proxmox can't open it,
and `pct set` fails in step 4 before the container is involved, as
starting the LXC would:

```
400 Parameter verification failed.
mp1: unable to hotplug mp1: cannot open directory //mnt/pve/nas/media: Permission denied
```

**3. Declare it, name it, apply.** In `urbex.platform.yaml`:

```yaml
storage:
  shares:
    media:
      path: /mnt/pve/nas/media
```

In the application ([shares](reference/platform-config.md#shares),
[volumes](reference/manifest.md#volumes)):

```yaml
    volumes:
      - { share: media, path: /media, readOnly: true }
```

```sh
urbex apply prod
```

`apply` deploys the rest of the stack, leaves this application out, and
prints the command for the node, then exits with an error:

```
pct set 9112 -mp1 /mnt/pve/nas/media,mp=/srv/shares/media,ro=1
```

**4. Run it on the node, as root, then apply again.** The next
`urbex apply prod` restarts the LXC if the mount point is still pending,
and deploys the application. `readOnly: true` adds `ro=1`: use it when the
application only reads, so that it can't change the NAS. Without it, the
container writes, and the NAS must allow user 100000 to.

A share is not in Proxmox's backups of the LXC (`vzdump` skips bind
mount points: *excluding bind mount point ... (not a volume)*). The NAS's
data is backed up on the NAS; the application's named volumes are in the
LXC's backups.

**If the folder is empty in the container, or says `Permission denied`,**
check in this order:

1. On the node, `ls -ln /mnt/pve/nas/media`: empty means the NAS isn't
   mounted there (a Proxmox storage mounts only when it is enabled and
   reachable); `nobody` or another owner means step 2 is missing. A
   folder that user 100000 can't read (owned by root with mode 700, for
   instance) is not empty in the container: it gives `Permission denied`
   on listing, reading and writing, and step 2 is the fix. With SMB the
   owners are always `100000`, so check the permissions on the NAS
   instead (step 2).
2. If `pct set` itself fails with `cannot open directory ...: Permission
   denied`, the node's root can't read the folder: with NFS and
   `root_squash`, see the end of step 2.
3. `pct config <vmid> | grep mp`: a line with `mp=/srv/shares/media`
   must be there. If not, the command wasn't run or was for another LXC.
4. In the LXC, `ls -ln /srv/shares/media` shows what the container sees.

A share through a VM, without root on the node, is tracked in
[urbex-cli#40](https://github.com/urbforge/urbex-cli/issues/40).

## Give an application a device of the node

A VPN client such as Gluetun needs `/dev/net/tun`; a media server that
transcodes on the GPU needs `/dev/dri/renderD128`. Declare them on the
application:

```yaml
# urbex.yaml
services:
  - name: gluetun
    image: qmcgaw/gluetun
    version: v3.40.0
    devices: [/dev/net/tun]
```

The LXCs are unprivileged, and passing a device of the node to one needs
`root@pam`, so the first `urbex apply prod` deploys the rest of the stack
and prints the command for the administrator of the node:

```
  pct set 9114 -dev0 /dev/net/tun
```

The applications that use the one waiting - such as a client that
joins Gluetun's network (`network: gluetun`) - wait with it, and
`apply` names them:

```
qbittorrent: not deployed until gluetun is - it uses it, and started now it would wait for it in vain.
```

Run it on the node, as root (Proxmox VE 8.1 or later), then
`urbex apply prod` again: it deploys the application. Proxmox VE 9 passes
the device to the running LXC at once; if your node leaves it pending,
`apply` restarts the LXC first. `urbex doctor`, run in the
project's folder, says which LXCs still miss a device, with the
command.

For `/dev/dri/renderD128`, the container's user must be in the group
that owns it: add `,gid=<the render group's id in the LXC>` to the
command (`getent group render` in the LXC). Urbex compares only the
path, so any options you add are kept.

**Without root on the node**, run the application in a VM
(`machine: vm`, see [run an application in a VM](#run-an-application-in-a-vm)):
a VM has `/dev/net/tun` of its own, and `urbex apply` prints no command.
A GPU in a VM needs PCI passthrough, which Urbex doesn't set up.

## Link a database to the applications that use it

Declare the PostgreSQL as an application that `provides: postgres`, and
list it in `uses` of the applications that need it.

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
    runtime: go
    port: 8080
    healthcheck: /healthz
    uses: [db]
  - name: web
    image: docker.io/library/nginx
    version: "1.31"
    port: 80
    uses: [api]
    env:
      prod:
        BACKEND_URL: ${api.url}
```

```sh
urbex apply prod
```

What happens.

1. Urbex generates the provider's user, password and database, and
   gives `api` its `DATABASE_URL` and `PG*`, and `web` the address of
   `api` in `BACKEND_URL`. The passwords are kept encrypted in the
   GitOps repo, in each application's `urbex.sops.env`.
2. `db` is deployed first. Once it takes connections, Urbex makes the
   role and the schema `api` on it, with `api`'s password, and says what
   it made (`db: created the role api.`); a later apply changes only
   what is missing.
3. The other Stacks follow. The Stack of `api` starts a `wait` first,
   which logs in to `db` as `api`, and the Stack of `web` one that probes
   `api` on its healthcheck; each starts the application once what it
   uses has answered for 20 seconds without a failure.
4. If `db` takes longer than its `ready_within` on the first start,
   raise it, since what uses `db` waits for it that long.

`api` must have a `port` and a `healthcheck`, since `web` uses it; without
them `apply` refuses the manifest. `api` creates its tables in its own
schema, `api`, without naming it; another application on `db` gets its
own, and neither can read the other's. `urbex status prod` lists them. See
[linked applications](reference/manifest.md#linked-applications).

When an application stops using `db`, or leaves `urbex.yaml`, its role
and schema stay, with their data, and `apply` names them as unused.
`urbex apply prod --delete-data` drops them.

To look at the data, decrypt an application's credentials from the
GitOps repo (`sops decrypt environments/prod/<project>/api/urbex.sops.env`)
and connect from the LAN with its `DATABASE_URL`, or to the address
`urbex status prod` shows.

## Upgrade PostgreSQL to a new major version

A new major (`17` to `18`) can't open the data directory of the old
one, so `urbex deploy` refuses it, `--allow-major` or not, while the
data directory is the old major's. By hand, in staging first, with `db`
the PostgreSQL of `<project>`:

1. In Komodo, stop the Stacks of the applications that use `db`, so that
   nothing writes.
2. Dump everything, on `db`'s LXC (`ssh root@<its address>`, which
   `urbex status <env>` shows):
   `docker exec <project>-db-<env>-app-1 pg_dumpall -U urbex > /root/dump.sql`.
3. In Komodo, stop the Stack `<project>-db-<env>`. Then, on the LXC, move
   the data directory aside, inside the volume:
   `mv /srv/volumes/db/data/pgdata /srv/volumes/db/data/pgdata-17`.
4. `urbex deploy <env> --app db --version 18 --allow-major`. It can't read
   the data directory of a stopped PostgreSQL, says so and deploys: the
   new major initialises an empty data directory, with the same user and
   password.
5. Restore: `docker exec -i <project>-db-<env>-app-1 psql -U urbex -d postgres < /root/dump.sql`.
   The deploy has made the applications' roles and schemas already, so
   the errors saying a role or a schema already exists are expected; the
   tables and their data are restored into them.
6. `urbex apply <env>`: it checks every role and schema and starts the
   applications again. Set `version: "18"` in `urbex.yaml`.
7. Once the applications are fine, delete `pgdata-17` and the dump. For
   production, do the same around `urbex promote --allow-major`.

To go back instead, stop the Stack, put `pgdata-17` back as `pgdata` and
`urbex deploy <env> --app db --version 17 --allow-major`.

## Run a home lab app from its image

Self-hosted apps - Vaultwarden, Jellyfin, Paperless-ngx, the *arr stack -
come as published images. In Urbex each is an **application**: one
service in an `urbex.yaml`, with `image` and `version` instead of a
runtime, its own LXC, its data in named volumes. A project of such
applications needs no code: its `urbex.yaml` alone, committed in a git
repository of its own, which Urbex publishes on Forgejo the first time.
A home lab usually runs it in production only (`environments: [prod]`).

Vaultwarden, the password manager, in `~/urbex-work/projects/vault/urbex.yaml`:

```yaml
apiVersion: urbex/v1
project: vault
environments: [prod]

services:
  - name: vaultwarden
    image: docker.io/vaultwarden/server
    version: "1.37.5"            # the image's tag: check the current one
    port: 80
    healthcheck: /alive
    volumes:
      - { name: data, path: /data, size: 2Gi }
```

Commit it, then apply:

```sh
cd ~/urbex-work/projects/vault
git init -b main && git add urbex.yaml && git commit -m "Vaultwarden"
urbex-op 'cd /work/projects/vault && urbex apply prod'
```

Without the commit, `apply` stops before creating anything:
`urbex.yaml isn't in a git repository (--repo-dir .): urbex creates the
project's repo on Forgejo from it`, with the command to run. The
project's changes, `urbex.yaml`'s among them, go through this
repository: later changes to `urbex.yaml` are committed the same way.

`apply` creates the LXC, resolves `1.37.5` to its digest and runs it: on
the LAN at the address it prints, and by its internal name
(`vaultwarden.vault.urbex.example.com`, see [resolve a service by name](#resolve-a-service-by-name-on-the-lan)).
Its data is in the named volume `data`, kept across redeploys and in
Proxmox's backups ([keep an application's data](#keep-an-applications-data)).

- **`healthcheck: /alive`** is Vaultwarden's own: the image has `curl`
  and no `wget`, and Urbex's probe uses whichever the image has.
- **HTTPS for the web vault and the apps**: Bitwarden's clients refuse a
  plain `http://` address other than `localhost`. On the LAN the page
  loads but login doesn't. Give it HTTPS with `public: true`, through
  Cloudflare ([publish a service](#publish-a-service)), and its login is
  then its only gate; or behind your own reverse proxy.
- **Close sign-ups once your account exists**: create it, then set
  `SIGNUPS_ALLOWED=false` in the service's `config.env` in the GitOps
  repo and redeploy ([change configuration](#change-configuration)).
  Setting it in `env` from the start leaves no way to create the first
  account without the admin page.

Moving to a newer image is deliberate: `urbex updates` lists what is
newer, `urbex deploy prod --app vaultwarden --version <tag>` runs it
([applications from published images](reference/manifest.md#applications-from-published-images)).
Secrets such as an admin token go in with `urbex secret`
([add a secret](#add-rotate-or-remove-a-secret)), never in `env`.

## Run Jellyfin with a NAS

Run one Jellyfin server on the LAN. Jellyfin keeps its settings and library
index in a persistent volume at `/config` and reads media from the NAS at
`/media`. This recipe awaits verification on a physical Proxmox node.

1. On an [installed Urbex platform](getting-started/with-the-cli.md),
   [mount the NAS share](#mount-a-nas-share) on the node and declare it as
   `media` in `urbex.platform.yaml`. Choose a folder with a media file
   Jellyfin can read.
2. Save this manifest as `urbex.yaml` in `~/urbex-work/projects/media` on your
   workstation and commit it to Git.

```yaml
apiVersion: urbex/v1
project: media
environments: [prod]
services:
  - name: jellyfin
    image: docker.io/jellyfin/jellyfin
    version: "10.10.7"
    port: 8096
    healthcheck: /health
    resources: { cpu: 2, memory: 4Gi }
    volumes:
      - { name: config, path: /config, size: 5Gi }
      - { share: media, path: /media, readOnly: true }
```

3. Apply the manifest from your workstation with the operator wrapper.

   ```sh
   urbex-op 'cd /work/projects/media && urbex apply prod'
   ```

   On first use, Urbex prints a `pct set` command for this container. Run
   that command as root on the Proxmox node to attach the share read-only,
   then repeat the apply command on your workstation.
4. Look up Jellyfin’s LAN address.

   ```sh
   urbex-op 'cd /work/projects/media && urbex status prod'
   ```

   Open the address on port 8096, complete Jellyfin’s setup and add a library
   with `/media` as its folder. Scan the library and play a file to verify
   the server can read the NAS.

## Run a stack of linked apps: Paperless-ngx with PostgreSQL and Redis

Apps that work together are **one stack**: the applications of one
`urbex.yaml`, deployed and upgraded together. Each declares what it
**uses**; Urbex gives it the address of what it uses, and starts it only
once those are healthy ([linked applications](reference/manifest.md#linked-applications)).

> **Not yet tested on our lab**: written from the manifest reference and
> the images' documentation. Tell us how it goes.

Paperless-ngx, the document manager, with its database and its queue:

```yaml
apiVersion: urbex/v1
project: docs
environments: [prod]

services:
  - name: db
    image: docker.io/library/postgres
    version: "17"
    provides: postgres           # Urbex makes a role and a schema for each app that uses it
    volumes:
      - { name: data, path: /var/lib/postgresql, size: 10Gi }

  - name: broker
    image: docker.io/valkey/valkey
    version: "8"
    port: 6379
    healthcheck: tcp             # it speaks no HTTP: ready once its port answers
    volumes:
      - { name: data, path: /data, size: 1Gi }

  - name: paperless
    image: ghcr.io/paperless-ngx/paperless-ngx
    version: "2.18"              # check the current tag
    port: 8000
    healthcheck: /
    ready_within: 3m
    uses: [db, broker]
    resources: { memory: 2Gi }
    volumes:
      - { name: data, path: /usr/src/paperless/data, size: 2Gi }
      - { name: media, path: /usr/src/paperless/media, size: 20Gi }
    env:
      prod:
        PAPERLESS_DBHOST: ${db.host}
        PAPERLESS_DBNAME: ${db.database}
        PAPERLESS_DBUSER: ${db.user}
        PAPERLESS_DBPASS: ${db.password}
        PAPERLESS_REDIS: redis://${broker.host}:${broker.port}
```

- `db` is a `postgres` provider: `paperless` gets a role and a schema of
  its own, and the connection in `${db.*}`, which the image's own
  variables read. The password stays encrypted in the GitOps repo.
- `broker` is Valkey, which speaks no HTTP: `healthcheck: tcp` says it is
  ready once its port answers, so `paperless` can use it, and starts
  after it. `${broker.host}` is its internal name.
- Each application runs in its own LXC, by default; they reach each other
  by internal name.

Not every app fits a `postgres` provider yet: **Immich** needs PostgreSQL
extensions (VectorChord) that only a superuser creates, and Urbex gives
each application a role without those rights. See the
[known limitations](known-limitations.md#projects-and-deploys).

## Run a distributed stack: the *arr stack with Jellyfin and a NAS

Sonarr, Radarr and Prowlarr find media, a download client fetches it,
Jellyfin plays it - all reading and writing the same media folders on a
NAS. In Urbex: one stack, an application each (so an LXC each), the NAS
folder as a **share** mounted in every application that needs it.

> **Not yet tested on our lab**: written from the manifest reference and
> the images' documentation. Tell us how it goes.

First declare the NAS folder, once, in `urbex.platform.yaml`
([mount a NAS share](#mount-a-nas-share) has the NAS side: NFS or SMB,
user 100000):

```yaml
storage:
  shares:
    media:
      path: /mnt/pve/nas/media
```

Then the stack (the tags are examples: check the current ones):

```yaml
apiVersion: urbex/v1
project: media
environments: [prod]

services:
  - name: qbittorrent
    image: lscr.io/linuxserver/qbittorrent
    version: "5.1.2"
    port: 8080
    healthcheck: /               # its web UI: what sonarr and radarr wait for
    volumes:
      - { name: config, path: /config, size: 1Gi }
      - { share: media, path: /data }

  - name: prowlarr
    image: lscr.io/linuxserver/prowlarr
    version: "2.0.5"
    port: 9696
    volumes:
      - { name: config, path: /config, size: 1Gi }

  - name: sonarr
    image: lscr.io/linuxserver/sonarr
    version: "4.0.15"
    port: 8989
    uses: [qbittorrent]
    volumes:
      - { name: config, path: /config, size: 1Gi }
      - { share: media, path: /data }

  - name: radarr
    image: lscr.io/linuxserver/radarr
    version: "5.27.5"
    port: 7878
    uses: [qbittorrent]
    volumes:
      - { name: config, path: /config, size: 1Gi }
      - { share: media, path: /data }

  - name: jellyfin
    image: docker.io/jellyfin/jellyfin
    version: "10.10.7"
    port: 8096
    healthcheck: /health
    resources: { cpu: 2, memory: 4Gi }
    volumes:
      - { name: config, path: /config, size: 5Gi }
      - { share: media, path: /data, readOnly: true }
```

- **The share** is mounted in each application that lists it, with
  `/data` the same path everywhere, so the paths Sonarr and Radarr hand
  over make sense to the download client and to Jellyfin. The first
  `urbex apply prod` prints one `pct set` per LXC for the operator to run
  on the node, as root ([mount a NAS share](#mount-a-nas-share), step 4);
  Jellyfin mounts it read-only.
- **The links**: `sonarr` and `radarr` use `qbittorrent`, so they start
  after it and get `QBITTORRENT_HOST`/`_PORT`/`_URL`; you still enter that
  address and the API keys in their web UIs, once - the apps keep it in
  their `config` volume. `qbittorrent` has a `healthcheck` because others
  use it.
- **Who writes the files**: the linuxserver images run as `PUID`/`PGID`
  (1000 by default). With the NAS squashing every user to 100000, as the
  share recipe sets it, they all write as that user; files they create
  are readable by the others.
- **Hardware transcoding**: as written, Jellyfin transcodes on the CPU, so
  give it the cores. To use the node's GPU, add
  `devices: [/dev/dri/renderD128]` and pass it to the LXC
  ([give an application a device](#give-an-application-a-device-of-the-node)).
- These apps stay on the LAN and the VPN; put one on the internet with
  `public: true` only if its own login is enough.

## Several projects on one platform

Nothing special: run `urbex apply` from each project's repo with the same
`URBEX_GITOPS_REPO`. Each gets its own LXCs (names
`<project>-<service>-<env>`), addresses from one shared ledger, and its
own folders under `environments/`.

## Decommission an environment or a project

```sh
urbex destroy staging
urbex destroy prod
```

Each takes the environment's containers down, deletes its Stacks and
folders, destroys its LXCs, and frees their addresses. An environment
with named volumes needs `--delete-data`, which deletes them with the
LXCs. With the last
environment gone, the project's Builds and webhook go too. The repo and
its images stay on Forgejo - delete them there if you want them gone.

## Remove the whole platform

First every project's environments, then the platform:

```sh
cd ~/src/acme-app && urbex destroy staging && urbex destroy prod   # each project
urbex teardown            # says what it will destroy and lose
urbex teardown --yes      # destroys the base-service LXCs and urbex's LXC template
```

`teardown` refuses while any project environment exists. It destroys
Forgejo's LXC, and with it every repository and image there: make sure
project repos are pushed somewhere else first. urbex's LXC template
(`vmIdBase+90` onwards) goes too. Afterwards the GitOps repo's working
copy is the only copy left - keep it - and `~/.urbex/credentials.yaml`
keeps only what you provided. `urbex
bootstrap` builds a new platform from that working copy.

## Find every endpoint

```sh
urbex status                 # the platform and every project environment
urbex status staging         # one project's environment, from its folder
```

`urbex status` lists every address of the platform - Forgejo, Komodo and
its webhooks, Keycloak, Technitium, Grafana, Prometheus, Loki - on the
LAN and, with Cloudflare, on the internet, where the logins are, and
then every project environment in the GitOps repo with each service's
LAN and public addresses, version and state.
`urbex status <env>` lists, after each service's state, its LAN address
and, if it is public or the web frontend, its HTTPS address. Both are
computed from `urbex.platform.yaml` and the address ledger in the GitOps
repo; `urbex apply` and `urbex deploy` print a project's addresses too.

The names follow fixed rules (see
[public hostnames](reference/platform-config.md#public-hostnames)): with
the default `flat` names under `example.com`,

| | Address |
|---|---|
| Keycloak / Forgejo / Komodo | `https://auth-urbex.example.com`, `git-urbex`, `komodo-urbex` |
| An API, staging / prod | `https://api-staging-acme-app-urbex.example.com`, `https://api-acme-app-urbex.example.com` |
| The web frontend, staging / prod | `https://staging-acme-app-urbex.example.com`, `https://acme-app-urbex.example.com` |
| A service on the LAN | `http://<its LXC's IP>:<port>` - `state/allocations.json` in the GitOps repo |

## Resolve a service by name on the LAN

Every service has an internal name in Technitium, whether or not
Cloudflare is configured: `api.staging.acme-app.urbex.example.com` for
a project service, `git.urbex.example.com` for Forgejo - `urbex status`
lists them ([ADR-0027](decisions/0027-service-conventions.md)). The
LXCs resolve through Technitium already; from your own machine:

```sh
dig @<technitium ip> api.staging.acme-app.urbex.example.com +short   # or +tcp, see below
```

To resolve them without `@<ip>`, have your router forward the zone
(`urbex.example.com`) to Technitium (conditional forwarding), or use
Technitium as your machine's resolver. Querying it through
a tunnel that only proxies TCP (some userspace VPN/SSH proxies do) needs
`+tcp`, since a plain DNS lookup is UDP by default - that's a property
of the tunnel, not of Technitium.

## See what runs where

```sh
grep -r '^VERSION' $URBEX_GITOPS_REPO/environments/     # what should run
urbex status staging                                    # wanted vs running, per service
git -C $URBEX_GITOPS_REPO log --oneline -- environments/   # every deploy, ever
```

Komodo's UI shows every Stack, Build, and their logs, across projects.

## Read logs, watch resources

Every LXC sends its containers' logs to Loki, and its CPU, memory, disk
and network and each container's CPU and memory to Prometheus
([ADR-0023](decisions/0023-service-logs-to-loki.md)), each labelled with
one kind ([ADR-0027](decisions/0027-service-conventions.md)):

- `kind="platform"`: the base services - `service` is `gitea`, `komodo`,
  `keycloak`, `technitium`, `grafana`, `prometheus`, `loki`, `tunnel`;
- `kind="app"`: the projects' services and web frontends, which also
  carry `project` and `env`;
- `kind="agent"`: the agents next to them - `periphery`, `alloy`,
  `quicktunnel`.

In Grafana - its address and login are in `urbex status` - open
*Dashboards → Urbex*:

- **Urbex logs**: pick the kind, project, environment and service, or
  search a text;
- **Urbex resources**: a table of every LXC's current CPU, memory and
  disk, and their history, then the same per container (CPU and
  memory), with the same filters - choose `agent` to see what Periphery
  and Alloy cost. An LXC's memory is what it uses less the page cache,
  as `free` and Proxmox show it.

Grafana also warns when a disk is filling up or a machine is running
out of memory: see [its runbook](#a-disk-is-filling-up-or-a-machine-is-running-out-of-memory).

![The Urbex resources dashboard: a table of every LXC's current CPU and
memory, labelled by kind (platform or app), service, environment and
project, then the history of CPU, memory, root disk and network per
LXC](images/grafana-urbex-resources.png)

*Urbex resources on the test platform: the six base-service LXCs
(`kind` platform) and the sample project's API in staging (`kind` app),
filterable by kind, project, environment, service and LXC.*

![The Urbex logs dashboard: a graph of log lines per service, coloured
by kind and service, above the log lines themselves, each with its
container, host and service labels](images/grafana-urbex-logs.png)

*Urbex logs: the volume of lines per service, then the lines, each with
its labels (`container`, `host`, `service`, ...). Here every kind and
service is selected; pick a project and environment to see one
service. (Captured before the dashboard's default range became 6 hours
and its note on what isn't in Loki was added.)*

In *Explore*, LogQL and PromQL work on the same labels:

```logql
{kind="app", project="acme-app", env="prod"} |= "error"
{kind="platform", service="komodo"}
{kind="agent", service="periphery", host="acme-app-api-prod"}
```

```promql
100 * (1 - node_memory_MemAvailable_bytes{kind="app", project="acme-app"} / node_memory_MemTotal_bytes{kind="app", project="acme-app"})
# CPU %: busy time over the CPUs (the idle counter is unreliable in an LXC)
100 * sum by (host) (rate(node_cpu_seconds_total{mode!~"idle|iowait|steal", kind="platform"}[5m])) / count by (host) (node_cpu_seconds_total{mode="idle", kind="platform"})
# a container's memory, and the agents' CPU (% of a core)
container_memory_working_set_bytes{kind="app", project="acme-app", service="api"}
100 * sum by (host, service) (rate(container_cpu_usage_seconds_total{kind="agent"}[5m]))
```

From a terminal, Loki's API:

```sh
curl -s -G http://<observability IP>:3100/loki/api/v1/query_range \
  --data-urlencode 'query={project="acme-app", service="api", env="staging"}' | jq -r '.data.result[].values[][1]'
```

A service logs what it writes to stdout and stderr: an API that gets no
requests has nothing new to show, and a web frontend's requests never
reach Loki - Cloudflare serves them from the Worker (its logs are in the
Cloudflare dashboard, *Workers & Pages → the Worker → Logs*). Keycloak
logs every request and every login (`type="LOGIN"`, `type="LOGIN_ERROR"`):

```logql
{kind="platform", service="keycloak"} |= "type=\"LOGIN"
```

The dashboards look at the last 6 hours by default; widen the time range
to see older lines.

The logs are also where they always were: `docker logs` on the LXC, and
the Stack's page in Komodo. Komodo shows every LXC as a Server, the base
services' included, tagged like Grafana's labels: filter its lists by
`platform`, `app`, a project's name, or `staging`/`prod`. To keep a project's logs out of Loki, set
`observability.logs: false` in `urbex.yaml` and run `urbex apply <env>`;
its resource metrics are still collected.

## Run urbex from a container

Rather than installing `terraform`, `ansible-playbook`, `sops` and the
rest, run `urbex` with `urbex-op` (podman or docker): one script, from
each [release](https://github.com/urbforge/urbex-cli/releases), that runs
the release's image `ghcr.io/urbforge/urbex-op:<version>` and pulls it
the first time. It works on a **workspace**: one folder with the
credentials, the SSH and age keys, the GitOps repo and your projects.

```sh
curl -fsSLo ~/bin/urbex-op https://github.com/urbforge/urbex-cli/releases/download/v0.3.2/urbex-op
chmod +x ~/bin/urbex-op
urbex-op -w ~/urbex-work init      # SSH key, age key, folders
urbex-op -w ~/urbex-work set proxmoxToken   # stored in the workspace (or export URBEX_PROXMOX_TOKEN)
urbex-op -w ~/urbex-work 'urbex bootstrap'
urbex-op -w ~/urbex-work 'cd /work/projects/acme-app && urbex apply staging'
urbex-op -w ~/urbex-work shell     # an interactive shell
```

From a checkout of `urbforge/urbex-cli`, `tools/operator/urbex-op build`
builds the image from the checkout instead, and that script runs it.

The workspace is `/work` in the container (`$HOME` is `/work/home`, the
GitOps repo `/work/gitops`). Details in `tools/operator/README.md`.

## Run urbex from another machine or a new agent session

1. Clone the GitOps repo:
   `git clone http://192.168.1.200:3000/urbex/gitops.git ~/urbex-gitops`
   (user `urbex-admin`).
2. Copy `~/.urbex/credentials.yaml` from the machine that ran bootstrap -
   it holds the Proxmox token, the age key, and everything bootstrap
   generated. Treat it like a password manager export.
3. For `apply`, `plan`, and `destroy`: load the SSH key
   (`ssh-add ~/.ssh/urbex`) and install `terraform` and `ansible`.
4. `export URBEX_GITOPS_REPO=~/urbex-gitops`.

`release`, `deploy`, `promote`, `secret`, and `status` only need step 1,
2, and 4.

## A push didn't deploy

Komodo deploys on the GitOps repo's webhook, one deploy at a time:
pushes made close together are deployed by one run, or by one after the
other, and the last commit ends up running. First look at Komodo →
Actions → `urbex-deploy`: a run in progress may be waiting for a deploy
to end. A push whose webhook got lost is deployed by the scheduled run,
at most 15 minutes later. To deploy now, run the `urbex-deploy` Action in
Komodo's UI, or:

```sh
urbex deploy staging --follow-main      # or: urbex deploy <env> --version <its version>
```

## Pull from Docker Hub through a cache

Docker Hub limits anonymous pulls to 100 an hour per address, and every
machine of the platform pulls from the same address. A bootstrap, a
first `apply` of a large stack, or a few redeploys in an hour can reach
it; the deploy then fails with `429 Too Many Requests` from
`registry-1.docker.io`.

A pull-through cache on the LAN pulls each image once and serves it from
then on. Docker's own registry does it, on any machine with Docker - a
NAS, the node's other host:

```sh
docker run -d --name hub-cache --restart unless-stopped -p 5000:5000 \
  -e REGISTRY_PROXY_REMOTEURL=https://registry-1.docker.io \
  -v hub-cache:/var/lib/registry docker.io/library/registry:3.1.2
```

With a Docker Hub account, add `-e REGISTRY_PROXY_USERNAME=<user>` and
`-e REGISTRY_PROXY_PASSWORD=<access token>`: its pulls count against
the account's larger limit. Then, in `urbex.platform.yaml`:

```yaml
docker:
  registryMirrors: ["http://192.168.1.50:5000"]
```

and `urbex bootstrap` (the platform's machines), then `urbex apply
<env>` for each environment. Their Docker pulls Docker Hub's images
through the cache, and falls back to Docker Hub if it doesn't answer.
Images from other registries (`ghcr.io`, `quay.io`, `lscr.io`) are not
cached.

## A build or a deploy failed

- **Build:** Komodo → Actions → `urbex-release` shows the run for the
  push or tag; Builds → `acme-app-api` shows the build log (clone,
  Dockerfile, push).
- **Deploy:** Komodo → Stacks → `acme-app-api-staging` → its latest
  update (pull, `docker compose up`); the container's own logs are on the
  Stack page.
- `urbex deploy`, `promote`, `release` and `apply` wait for the result and
  print the failing step when they can. For a failed build, `urbex apply`
  prints the end of its log.

Common causes: the build fails (the Dockerfile, or the conventions of a
[runtime](reference/manifest.md#runtimes)); the service doesn't listen
on `$PORT`; the healthcheck path is wrong, so the container stays
unhealthy and `urbex` keeps waiting until it times out.

To redo a release whose Action run failed, delete the tag in Forgejo and
create it again (`urbex release --version <same> --ref <commit>`). A tag
pushed while `main` is still building that commit is fine: runs of the
Action queue up.

### A build ran out of memory

The builds have the memory of Komodo's LXC less 768 MiB: 1280 MiB by
default ([how it works](reference/platform-resources.md#builds-memory)).
A build that needs more fails with `cannot allocate memory` or
`exit code: 137`, and `urbex apply` says that it ran out of memory.

- **Make the build need less.** Under Docker in an LXC, a JVM or Node
  sees the Proxmox node's memory, not the builds' limit, and takes more
  than it can have: set its size in the Dockerfile. For Maven,
  `ENV MAVEN_OPTS="-Xmx768m"`; for Gradle, `org.gradle.jvmargs=-Xmx512m`
  and `kotlin.compiler.execution.strategy=in-process` in
  `gradle.properties` (no second JVM for Kotlin); for Node,
  `ENV NODE_OPTIONS="--max-old-space-size=768"`.
- **Give Komodo's LXC more memory**, in `urbex.platform.yaml`:

  ```yaml
  resources:
    komodo:
      memory: 4Gi
  ```

  Then run `urbex bootstrap`: the LXC gets it without a restart, and the
  builds have 3328 MiB.

## The reconciler holds applications back

Grafana's alert "The reconciler holds applications back" means that the
`urbex-reconcile` Action keeps some applications from being deployed.
Find which, and why.

```sh
urbex status prod
```

```
Reconciler: running, last heard from 18s ago.
  restarting (crash loop), what uses them waits: shop-db-prod
```

- A provider in a crash loop restarted twice within 10 minutes. Read its
  logs in Grafana ("Urbex logs") or on its Stack in Komodo, and fix what
  makes it fail, such as its configuration, its volume or its resources. Once it
  stays up for two runs, what uses it is deployed again, with nothing to
  do.
- A circuit open means that the deploys of that Stack failed 5 times in
  a row. Its latest update in Komodo says why; the Action tries again
  after 10 minutes, or deploy the Stack in Komodo once it is fixed.

The Action's last runs, with what it decided for each Stack, are in
Komodo under "Actions", `urbex-reconcile`, and in Grafana with
`{source="urbex-reconcile"}`.

## The reconciler is not running

Grafana's alert "The reconciler is not running" means that the
`urbex-reconcile` Action has not run for five minutes; until it runs,
an application that uses another and goes down stays down. `urbex
status <env>` says the same. Check that Komodo Core is up, and that the
Action is scheduled in Komodo ("Actions", `urbex-reconcile`, schedule
`0 * * * * *`, enabled). `urbex bootstrap` installs it again.

## A disk is filling up, or a machine is running out of memory

Grafana warns before an LXC runs out of disk or memory (folder `urbex`,
group `urbex-resources`), for the platform's LXCs and the applications':

| Alert | When | Severity |
|---|---|---|
| A disk is filling up | a filesystem above 85% for 10 minutes | `warning` |
| A disk is almost full | a filesystem above 95% for 5 minutes | `critical` |
| A machine is running out of memory | less than 10% of its memory available for 10 minutes | `warning` |
| The Proxmox node is running out of memory | the node's memory above 90% used for 10 minutes | `warning` |
| A Proxmox storage is filling up | a storage of the node above 85% for 5 minutes | `warning` |
| A Proxmox storage is nearly full | a storage of the node above 95% for 5 minutes | `critical` |

The last three, and the *Proxmox node* row of the *Urbex resources*
dashboard (CPU, memory used against its total, each storage's use), need
the optional read-only [monitoring token](reference/credentials.md#proxmox-monitoring-token):
the node's memory counts what Proxmox's *Summary* counts, the guests
outside urbex and ZFS's ARC included. They carry `service="proxmox"`,
`node` and `storage`.

Every real filesystem counts: the LXC's root disk and its named volumes
(`/srv/volumes/<service>/<volume>`), not `tmpfs`. Each alert carries the
LXC's `host`, `kind`, `service` and, for an application, `project` and
`env`, and the alert's summary names the filesystem and how full it is.
An LXC that stops reporting, stopped or destroyed, raises nothing.

- **A disk.** See what takes the space in the *Urbex resources*
  dashboard and on the LXC (`du -xh / | sort -h | tail`). For an
  application, give it a bigger disk with `resources.disk`, or a bigger
  volume with its `size`, and `urbex apply`
  ([more resources](#give-a-service-more-cpu-memory-or-disk)). On
  Komodo's LXC the builds' cache is pruned every day (the Stack
  `urbex-build-cache`; its log line in Loki says what it freed, `{service="build-cache"}`):
  if it fills anyway, lower `komodo.buildCache.keepStorage` or
  `keepFor` in `urbex.platform.yaml` and run `urbex bootstrap` (see
  [the platform config](reference/platform-config.md)), or give the
  LXC a bigger disk.
- **Memory.** An LXC's memory is what it uses less the page cache, as
  `free` and Proxmox show it, against its limit. Give an application
  more with `resources.memory`; find what grows in *Urbex resources*,
  per container.

The alerts show in Grafana (Alerting, Alert rules), and in a chat once
you [get them on Telegram or Discord](#get-the-alerts-on-telegram-or-discord).

## The backups alert

Grafana alerts on the backups (folder `urbex`, group `urbex-backups`),
from what the backup Action `urbex-backup` reads after each daily run:
each machine's last backup in each layer that runs - `proxmox` (vzdump,
from the storage's list of backups) and `files` (restic, from its
snapshots) - and whether the run succeeded.

| Alert | When | Severity |
|---|---|---|
| A machine has no recent backup | a machine's last backup in a layer is older than 36 hours - or, for one without any, the layer has backed it up for 36 hours | `critical` |
| The last backup run failed | anything in the last run failed: a dump, a vzdump, restic, the retention, reading the backups back | `warning` |

Start from what failed:

```sh
urbex status     # each machine's last backups, and the last run's failures
urbex doctor     # the backup token, the storage, the password, the share, the last backups
```

Each failure is also an error line in Grafana, `{source="urbex-backup",
level="error"}`, and the Action's last run is in Komodo ("Actions",
`urbex-backup`). The usual causes:

- **The storage or the bucket doesn't answer**: a Proxmox Backup Server
  that is off, a share no longer mounted on the node, a bucket's key
  revoked. `urbex doctor` checks the storage and the token's privileges;
  restic's error is in the failure (`unable to open repository`, `403`).
- **A full storage**: vzdump fails with `No space left on device`. Free
  space there, or lower `backups.proxmox.keep` (see
  [the platform config](reference/platform-config.md#backups)).
- **A database not dumped**: its Stack was down; the machine is still
  backed up, with its last good dump.
- **A machine that is new or was down**: one without a backup is
  alerted 36 hours after the layer started backing it up.

Once fixed, run the Action again in Komodo ("Actions", `urbex-backup`,
Run) rather than waiting for the night: the alert resolves at Grafana's
next evaluation (every 5 minutes) after a run that succeeds. If the
Action doesn't run at all - Komodo Core down, the Procedure `urbex-backup`
disabled - the ages keep growing and *A machine has no recent backup*
fires all the same; `urbex bootstrap` installs the Procedure again.

The *Urbex resources* dashboard has a *Backups* row: each machine's last
backup with its age (orange after 26 hours, red after 36) and size, and
the sizes over time.

## Get the alerts on Telegram or Discord

Grafana sends Urbex's alerts - a disk filling up, memory running out,
the reconciler stuck - to a Telegram chat, a Discord channel or any
webhook, with one or several at once. Each message is one alert on one
machine, with a link to it in Grafana:

```
FIRING [warning] / on urbex-komodo is 91% full. - service komodo - urbex-komodo
https://grafana-urbex.example.com/alerting/grafana/urbex-disk-filling/view?orgId=1
```

and `RESOLVED [warning] ...` when it clears. Alerts of the same rule and
machine are grouped, and repeated at most every 4 hours while they fire.

**Telegram.** Create a bot: in Telegram, talk to
[@BotFather](https://t.me/BotFather), send `/newbot`, pick a name; it
answers with the bot's token (`123456789:AA...`). Add the bot to the
group that will get the alerts (or open a chat with it), send a message
there, then read the chat's id:

```sh
curl -s "https://api.telegram.org/bot<token>/getUpdates" | jq '.result[].message.chat | {id, title}'
```

A group's id is negative (`-1001234567890`). Store the token, then
declare the chat in `urbex.platform.yaml`:

```sh
urbex-op set telegramBotToken
```

```yaml
observability:
  alerts:
    telegram:
      chatId: "-1001234567890"
```

**Discord.** In the channel's settings, *Integrations* > *Webhooks* >
*New Webhook*, *Copy Webhook URL*. Then:

```sh
urbex-op set discordWebhookUrl
```

```yaml
observability:
  alerts:
    discord: true
```

**Any webhook** (`webhook: true`, the credential `alertsWebhookUrl`)
gets Grafana's JSON for each notification.

Then apply it to the platform, and send a test message:

```sh
urbex bootstrap
urbex doctor --test-alerts
```

```
alerts:
  ok    telegram           test message sent
  ok    discord            test message sent
```

The token and the URLs are kept encrypted in the observability Stack,
never in clear in the GitOps repo. Use a test chat first: every alert of
the platform goes there. Removing `observability.alerts` and running
`urbex bootstrap` again stops the messages.

With `observability.alerts`, Urbex owns Grafana's notification policies
(they are provisioned, so Grafana shows them read-only): a contact
point or policy added by hand in Grafana's UI is not used. Without it,
Urbex leaves them alone.

Grafana reaches the channels even while Technitium, the LXCs' only
nameserver, is down: its container alone falls back to the first
forwarder ([Technitium is not answering](#technitium-is-not-answering)).

## An LXC was recreated

When an LXC is destroyed and created again under the same name - `urbex
destroy` then `apply`, or Terraform replacing it - its Komodo agent comes
back with a new identity. `urbex apply` notices, accepts it, and says
so:

```
Komodo server acme-app-api-staging reconnected with a new key (its LXC was recreated): accepted.
```

## Bootstrap was interrupted

Run `urbex bootstrap` again: Terraform resumes from its state, Ansible
skips what's done, and secrets already generated are kept. If it stops
with `found existing Proxmox container(s) ... not tracked`, it found
`urbex-*` containers that the GitOps repo you pointed it at doesn't know
about: point `--gitops-repo` at the right one, or remove the stray
containers.

## Ansible refuses an LXC: host key changed

Symptom: `bootstrap` or `apply` fails with `REMOTE HOST IDENTIFICATION
HAS CHANGED` for an LXC's address. The LXC at that address isn't the one
whose key is recorded in the GitOps repo's `state/known_hosts`. `urbex`
handles the LXCs it creates and destroys itself; this happens when one
was replaced some other way (by hand in Proxmox, or by Terraform when a
change forces it). If you know why it changed, forget the old key and
run the command again:

```sh
ssh-keygen -f $URBEX_GITOPS_REPO/state/known_hosts -R 192.168.1.210
```

If you don't, find out first: that is what the check is for.

## The LXCs can't resolve names

Symptom: `bootstrap` or `apply` fails in Ansible with `Failed to update
apt cache`, while the LXCs can ping the internet. The LXCs resolve
through Technitium only, which forwards public names to
`dns.forwarders` - by default `proxmox.network.dnsServers`, or the
gateway when unset: if the gateway
doesn't answer DNS, or the servers listed aren't reachable from the LXCs
(Tailscale's MagicDNS, `100.100.100.100`, say), nothing resolves.
Give them a resolver on the LAN in `urbex.platform.yaml`:

```yaml
proxmox:
  network:
    dnsServers: [192.168.1.1]
```

and run `urbex bootstrap` (or `urbex apply <env>`) again: Terraform
updates the LXCs and Ansible picks up where it stopped.

## Technitium is not answering

Grafana's alert "Technitium is not answering" (folder `urbex`, group
`urbex-dns`, `critical`) means that for three minutes Technitium has
answered neither the forge's internal name nor an external one.
Technitium is every LXC's only nameserver
([ADR-0027](decisions/0027-service-conventions.md#internal-dns-the-platforms-subdomain-technitium-as-resolver)): until
it answers, no machine resolves any name, internal or external, and
image pulls, `apt`, the forge, Komodo and the applications all fail at
once. `urbex doctor` says the same, from your machine:

```
dns:
  fail  technitium         doesn't answer at 192.168.1.202:53 (git.urbex.example.com: read udp 192.168.1.30:54670->192.168.1.202:53: i/o timeout). It is every LXC's only nameserver: until it answers, no machine resolves any name, and image pulls, apt, the forge, Komodo and the applications fail
                           -> 'urbex status' shows its LXC, urbex-technitium: start it in Proxmox if it is stopped; if it runs, on the LXC as root: 'cd /opt/urbex && docker compose ps', then 'docker compose up -d'
```

and, once it answers:

```
dns:
  ok    internal names     git.urbex.example.com -> 192.168.1.200, through Technitium (192.168.1.202)
  ok    external names     docker.io resolves through Technitium's forwarders
```

Start it again: `urbex status` shows its LXC, `urbex-technitium`. If
the LXC is stopped, start it in Proxmox (`pct start <vmid>` on the
node, as root). If it runs, on the LXC as root:

```sh
cd /opt/urbex && docker compose ps     # is the technitium container up?
docker compose up -d                   # start it
docker compose logs --tail 50          # why it stopped
```

The alert fires about four minutes after Technitium stops answering,
and resolves within a minute of it answering again.

`blackbox-exporter`, in the observability Stack, asks Technitium for
the two names every 30 seconds, and Prometheus reads it inside the
Stack, without going through Technitium. When only one name fails - a
record, or the forwarders - there is no alert: `urbex doctor` tells
them apart.

Grafana itself asks a forwarder (`dns.forwarders`, else
`proxmox.network.dnsServers` or the gateway) when Technitium doesn't
answer, so the alert still reaches Telegram, Discord or the webhook.
It is the one exception to "Technitium only"
([ADR-0027](decisions/0027-service-conventions.md#internal-dns-the-platforms-subdomain-technitium-as-resolver)):
the forwarder is given to Docker, whose resolver asks it only when
Technitium doesn't answer, and the container sees only that resolver,
so the musl race that made Technitium the only nameserver doesn't
apply.

## Drive Urbex from an LLM agent

With Claude Code, install this repository's plugin instead - its skills
set Urbex up and run every command for you, asking before production or
anything destructive
([Getting started with Claude Code](getting-started/with-claude-code.md)).
For any other agent, see
[Getting started with an AI agent](getting-started/with-an-ai-agent.md).

The CLI is built for it: plain output, every command idempotent or
explicit about what it changes, nothing interactive. A minimal briefing
for an agent working on a project:

> This project is deployed with Urbex. Push to `main` deploys to staging
> automatically; check with `urbex status staging`. To ship to
> production: `urbex release && urbex promote`. Configuration and secrets
> are per environment in the GitOps repo (`$URBEX_GITOPS_REPO`); set
> secrets with `printf %s "$VALUE" | urbex secret set <env> <service> KEY`.
> Never edit `compose.yaml` there; change `urbex.yaml` and run
> `urbex deploy <env>`.

Give the agent the credentials file only if it should be able to deploy
to production.

## Known limitations and workarounds

They are all in [`known-limitations.md`](known-limitations.md), each
with what to do meanwhile.
