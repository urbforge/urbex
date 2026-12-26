# Urbex

Urbex is a self-hosted application platform for Proxmox VE. It gives you
one way to deploy and operate the software you use and the software you build.

## Why

Whether you run a media server or develop a web service, you need to know
which version is running, where its data lives and what happened when a
request failed. Urbex sets up the tools for that work once on your node.
Git records the version and configuration for each environment. Grafana
shows its logs and resource metrics. You can schedule backups when you
configure a destination.

With a published image, you choose the version to deploy and when to update
it. With your own code, Urbex also builds the image and deploys it to staging.
Once you have verified it, you can promote that same image to production.
Developers and coding agents can use the same release process through the CLI.

> **Preview.** Urbex currently supports a single Proxmox node. APIs,
> configuration and behavior may change between releases. We welcome
> feedback from beta testers on [Discord](https://discord.gg/hUGWTT6fQT).

[Getting started](#getting-started) · [Demo project](examples/demo/) ·
[CLI demo](docs/demo/readme.gif) · [Documentation](#documentation)

## Getting started

Allow about an hour for a first installation. The guides below use the
[preview CLI](https://github.com/urbforge/urbex-cli/releases/tag/v0.3.2).
Read the [known limitations](docs/known-limitations.md) before choosing a workload.

| Goal | Guide |
| --- | --- |
| Install Urbex on a Proxmox node | [CLI walkthrough](docs/getting-started/with-the-cli.md) |
| Run a published image on the installed platform | [Jellyfin with a NAS](docs/cookbook.md#run-jellyfin-with-a-nas) · [Check for image updates](docs/cookbook.md#keep-applications-from-images-up-to-date) |
| Build an application from source and promote a release | [Demo project](examples/demo/) · [Staging walkthrough](docs/getting-started/with-the-cli.md#5-staging) |
| Follow the installation with an AI agent | [Claude Code plugin](docs/getting-started/with-claude-code.md) or [another agent with shell access](docs/getting-started/with-an-ai-agent.md) |
| Update an existing installation | [Upgrade guide](docs/upgrading.md) |

For the platform and a first application in two environments, allow about
**6 GiB of free memory and 30 GiB of free disk** on a Proxmox VE 9 node.
Reserve ten LAN addresses for the platform and one per service per
environment. The operator runs the CLI from a Linux or macOS workstation
with Git and Docker or Podman. The installation guide covers the Proxmox API
token, domain configuration and optional public access. [Prerequisites](docs/getting-started.md#prerequisites)

## Features

| Capability | What Urbex provides |
| --- | --- |
| **Published images** | Resolve an image tag to a digest at deployment. Check for newer versions and choose when to apply them. |
| **Builds and releases** | Build Go, Java and Python services from source or supply a Dockerfile. Deploy changes to staging, promote the tested images to production or roll back to an earlier release. |
| **Isolation** | A Linux container (LXC) per service per environment by default. Services can share an LXC or run in a VM. |
| **Networking** | Internal DNS for services, optional public endpoints through Cloudflare Tunnel and Cloudflare Access for administrative tools. Web frontends can deploy to Cloudflare Workers. |
| **Identity and secrets** | A Keycloak realm per project environment. SOPS and age encrypt environment secrets in Git. The target guest decrypts them at deploy time. |
| **Databases and storage** | Applications can declare a PostgreSQL dependency with a dedicated role, schema and credentials. Named volumes persist across deployments, and services can mount NAS shares. |
| **Observability** | Inspect logs and resource metrics by project, service and environment. Send alerts to Telegram, Discord or a webhook. |
| **Recovery** | Machine backups on Proxmox and off-node data backups with restic, enabled when you [configure a destination](docs/reference/platform-config.md#backups). |

## Architecture

The operator defines the shared platform in `urbex.platform.yaml` and runs
`urbex bootstrap` once. Terraform provisions the guests on Proxmox and
Ansible configures the shared services. Each project then uses
`urbex apply <env>` to provision its own application environment.

The [demo project](examples/demo/) builds two Go services from source.
Its public web service calls an internal API. Deploying both services to staging and production creates four
application LXCs on the same node. Each web service calls the API in its
own environment. Both environments use the same platform services.

<a href="docs/images/platform-topology.png"><img src="docs/images/platform-topology.png" width="768" alt="Proxmox VE hosts shared platform services and separate web and API containers for staging and production. Cloudflare provides optional public access. The operator workstation runs the Urbex CLI, Terraform and Ansible."></a>

### Overview

The diagram follows the demo from a source commit through release and
promotion. A service such as Jellyfin starts with an image from its upstream
registry. Once deployed, services from either source send telemetry to the
same monitoring stack.

<a href="docs/images/delivery-cycle.svg"><img src="docs/images/delivery-cycle.svg" width="768" alt="Komodo builds on push. urbex release tags the staged commit and images. urbex promote selects the production version in GitOps. Komodo pulls the selected image from the Forgejo registry for deployment. Alloy forwards metrics and logs for inspection in Grafana."></a>

- **Build and stage.** A push to `main` in the project's Forgejo repository triggers Komodo. Komodo publishes the service images to the Forgejo registry and writes their versions to a separate GitOps repository. That commit tells Komodo what to deploy to staging.
- **Release and promote.** `urbex release` tags the commit running in staging and assigns the release version to its images. `urbex promote` records that version in the production directory of the GitOps repository. Komodo deploys the existing images with production's configuration, secrets and volumes.
- **Observe.** Grafana Alloy on each LXC sends container logs to Loki and resource metrics to Prometheus. In Grafana, the developer can select the service and environment to investigate a change.

## How Urbex works

The platform supplies the shared infrastructure. A **project** describes one
application in Git. Its `urbex.yaml` manifest names the services to run,
where their images come from and which storage they use. An **environment**
is a deployment of that project with its own configuration and data.

When you apply the manifest to an environment, Urbex provisions a Linux
container on Proxmox for each service by default and deploys the service
there. A project can use production alone or declare a separate staging
environment.

### Example: Jellyfin

Jellyfin is a media server. In this example, the project has one service and
one environment, `prod`. The service runs a published image, keeps its
configuration on a persistent volume and reads its media library from a NAS.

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

Applying this manifest starts Jellyfin in production with read-only access
to the media library. The [Jellyfin recipe](docs/cookbook.md#run-jellyfin-with-a-nas)
walks through connecting the NAS, deploying the service and playing a file.

### Deploying with Claude Code

You can run Urbex commands yourself or ask Claude Code to run them for you.
The Urbex plugin gives Claude a set of *skills*, instructions for tasks such
as preparing a manifest, deploying a service and checking which version is
running.

The recording below starts with Urbex already installed and a different
application, the [demo web service and its API](examples/demo/). The
developer asks Claude to deploy the app to staging, where they can try it
before it goes live. Claude then asks for confirmation before releasing
that version to production. At the end, it shows which version is running
in each environment and where to reach it.

![Claude Code deploys the demo to staging, asks before promoting it to production, and reports the running services.](docs/demo/claude.gif)

To try this on your node, follow the [Claude Code guide](docs/getting-started/with-claude-code.md).
It starts with installing the plugin and explains how Claude helps you set
up the platform before your first deployment.

## Documentation

| To | Read |
| --- | --- |
| Write `urbex.yaml` | [Manifest reference](docs/reference/manifest.md) and its [JSON Schema](schemas/urbex.schema.json) |
| Configure the platform, Cloudflare, alerts or backups | [Platform configuration](docs/reference/platform-config.md) |
| Create tokens and keys | [Credentials](docs/reference/credentials.md) |
| Operate an application | [Update published images](docs/cookbook.md#keep-applications-from-images-up-to-date), [promote a release](docs/cookbook.md#release-and-promote-to-production) or [restore application data](docs/cookbook.md#back-up-and-restore-an-applications-data) |
| Follow bootstrap and environment provisioning phase by phase | [Startup reference](docs/reference/startup.md) |
| Look up a command or flag | [CLI reference](docs/reference/cli.md) |
| Understand what Urbex creates and where it keeps state | [Platform resources](docs/reference/platform-resources.md) and [GitOps repository](docs/reference/gitops-repo.md) |
| Understand the design | [Architecture](docs/architecture.md) and [decision records](docs/decisions/) |
| Check what works today and what comes next | [Status](docs/status.md), [known limitations](docs/known-limitations.md) and [roadmap](docs/roadmap.md) |

## Help and feedback

Ask questions and share ideas on [Discord](https://discord.gg/hUGWTT6fQT).
Report problems in the [issue tracker](https://github.com/urbforge/urbex/issues),
or in [urbex-cli's](https://github.com/urbforge/urbex-cli/issues) when they
concern the CLI itself. Include the command that failed, its output and the
result of `urbex version`.

## License

Urbex is licensed under [Apache 2.0](LICENSE).
