# ADR-0040: GitHub as an alternative to Forgejo for a project's repo

## Status

Proposed ([urbforge/urbex#153](https://github.com/urbforge/urbex/issues/153)).
Would extend [ADR-0004](0004-gitops-gitea-komodo.md),
[ADR-0018](0018-image-build-komodo-gitea-registry.md) and
[ADR-0021](0021-staging-follows-main.md), which stay as they are for a
project on Forgejo. The points to agree on are under
[Open points](#open-points).

## Context

Urbex manages one Git server, the platform's Forgejo. Someone whose code
is on GitHub has to move it, or push every change twice. The maintainers
decided that the user chooses: Forgejo stays available, and GitHub
doesn't replace it.

"The Git server" does three jobs in Urbex, and they can be separated:

| Job | What uses it |
|---|---|
| **The projects' repos** | People push to them; Komodo builds from them; the `urbex-release` Action reads their branches and tags |
| **The GitOps repo** | Every `urbex` command pushes to it; Komodo deploys from it; the Action commits staging's versions to it |
| **The registry** | Komodo pushes the images, the Action retags them, every machine pulls them |

Only the first is where a user's code lives. Four facts limit the design:

- **A platform on a LAN can't receive GitHub's webhooks.** Something on
  the platform has to ask GitHub.
- **ghcr.io needs a classic token.** GitHub Packages accepts only
  classic personal access tokens
  ([docs](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry)),
  which can't be limited to one repository. Fine-grained tokens can, but
  don't work there.
- **The Terraform state in the GitOps repo isn't encrypted yet**
  (see [status](../status.md#not-supported-yet)), and it can hold
  sensitive values.
- **Forgejo has pull mirrors**: read-only copies of a repo elsewhere,
  which it keeps in sync.

### What a trial of the mirror showed

On Forgejo 15.0.11, the version urbex installs, with a pull mirror of a
private repo and the push webhook urbex creates today (the source was
another repo on the same Forgejo, not GitHub):

| At the source | On the mirror |
|---|---|
| Tags that were there before the mirror | No webhook: nothing old is built |
| A push to `main` | A `push` event with the new commit, within 6 seconds of asking for a sync |
| A `vX.Y.Z` tag, annotated or not | A `push` event with `refs/tags/vX.Y.Z`, the form the Action already reads |
| A tag moved to another commit | No webhook in the 15 seconds after asking for a sync |
| - | A push to the mirror is refused; a tag created on it through the API is accepted and calls the webhook, then the next sync removes it |

With the sync only on a schedule, every minute, two pushes reached the
webhook after 51 and 118 seconds.

The last row of the table is the problem of
[urbforge/urbex-cli#222](https://github.com/urbforge/urbex-cli/issues/222).

## Decision

**A project's repo can be on GitHub. The platform's Forgejo keeps a
read-only mirror of it, and everything after the mirror works as
today.** The GitOps repo and the images stay on Forgejo.

```
GitHub  <-- git fetch, every minute --  Forgejo (mirror)  -- webhook -->  Komodo: build, staging, release
```

### 1. The choice is per project, in `urbex.yaml`

```yaml
project: acme-app
repository: https://github.com/acme/acme-app   # default: the platform's Forgejo
```

- Without `repository`, nothing changes.
- `urbex apply` creates the mirror `<org>/<project>` on Forgejo, instead
  of an empty repo it pushes the local `HEAD` to.
- **It can change later**, in both directions, and `urbex apply` does it.
  It first checks that the new repo has the commits the environments
  run, and otherwise stops. The images stay: they are named after the
  commit, which is the same in both.
  - Forgejo to GitHub: the project's repo is replaced by a mirror, so
    apply also checks that every branch and tag of it is on GitHub, and
    asks before replacing it.
  - GitHub to Forgejo: the mirror becomes a normal repo.

### 2. The GitOps repo stays on Forgejo

It holds the platform's own state, not the user's code. On Forgejo it
needs no internet connection to deploy, roll back or restore, and the
unencrypted Terraform state doesn't leave the platform.

### 3. Pushes and tags are found by polling

- Forgejo syncs the mirrors every minute: its settings
  `mirror.MIN_INTERVAL` and `cron.update_mirrors`, on the platform's
  Forgejo. A sync that finds something new calls the webhook, and the
  `urbex-release` Action does the rest.
- `urbex apply`, `deploy --follow-main` and `release` ask for a sync
  first, so they never work on an old copy.
- While GitHub can't be reached, what runs keeps running, and deploys,
  promotes and rollbacks of images that exist still work. New commits
  arrive when it is back.

### 4. The images stay in Forgejo's registry

ghcr.io would need a classic token with access to every package of the
account, on Komodo and, for private images, on every machine. It would
also make every deploy and rollback depend on the internet connection.
Publishing a project's images on ghcr.io as well is a separate feature,
for whoever wants to share them.

### 5. One read-only token, and none for a public repo

- **`githubToken`** in `~/.urbex/credentials.yaml`
  (`URBEX_GITHUB_TOKEN`): a fine-grained personal access token, limited
  to the projects' repositories, with *Contents: read* (GitHub adds
  *Metadata: read*).
- It is given to Forgejo only, for the mirrors. Komodo and the projects'
  machines never have it.
- A fine-grained token belongs to one account or organization: with
  projects under several, there is one token for each.
- An organization can require approval for these tokens, and they can
  expire: `urbex doctor` says when one is refused or about to.
- Forgejo's API has no call to change a mirror's token, so replacing it
  means creating the mirror again; `urbex apply` does it.

Urbex can't write to GitHub. The operator pushes code and tags with
their own access.

### 6. What the commands do

| Command | With the repo on GitHub |
|---|---|
| `urbex release` | Picks the version and the commit as today, then **prints the `git tag` and `git push` to run** and waits for the images. It never tags the mirror, where the next sync would remove the tag |
| `urbex deploy`, `promote` | No change: they work on the GitOps repo |
| `urbex status` | Shows the repo on GitHub and when the mirror last synced |
| `urbex doctor` | Checks that each mirror has synced recently, that GitHub accepts the token, and the token's expiry |
| `urbex destroy` | No change: the repo on Forgejo stays, here the mirror. GitHub is never touched |
| Backups and restore | No change: the mirror is in Forgejo's data, so the backups hold a copy of the code. After a restore, a sync brings what is newer on GitHub, and its webhook starts the builds |

## Alternatives

| | A. Mirror on Forgejo (**recommended**) | B. Komodo builds from GitHub | C. No Forgejo: GitHub for everything |
|---|---|---|---|
| Projects' repos | GitHub, copied to Forgejo | GitHub | GitHub |
| GitOps repo, images | Forgejo | Forgejo | GitHub, ghcr.io |
| Finding pushes | Forgejo's own sync | A new Action that polls GitHub's API | The same new Action |
| Release Action, Builds | Unchanged | Read two different APIs | Rewritten for GitHub's API and ghcr.io |
| Tokens | One, read-only | One, read-only, in Komodo too | One that writes the GitOps repo, and a classic one for ghcr.io |
| Without internet | Runs, deploys, rolls back; builds what is already copied | Runs, deploys, rolls back | Runs; no deploy or rollback |
| Code in the backups | Yes | No | No |
| Memory | As today | As today | About 310 MB less: no Forgejo |

- **B** works, and polling GitHub is cheap: conditional requests that
  find nothing new don't count against the 5,000 requests an hour. But it
  gives the Action and the CLI a second forge to talk to, for the same
  result.
- **C** is what "GitHub instead of Forgejo" could also mean. It saves an
  LXC, and it is the most work: the platform's state on someone else's
  server, broader tokens, and no deploys while the connection is down.
  Nothing in A prevents it later.
- **GitHub's webhooks**, for a platform with a Cloudflare tunnel, would
  save up to two minutes per push. They need write access to the
  repository's webhooks, or a step by hand, and polling anyway for the
  events that get lost. Later, if the wait matters.
- **GitHub Actions** building the images: another CI/CD, a separate entry
  in the [roadmap](../roadmap.md)'s v2+ list.

## Rationale

- The user gets what they asked for: they push to GitHub and staging
  follows; they tag on GitHub and a release exists.
- The path from a commit to production stays one, tested every night,
  whatever the Git server.
- The platform holds the least access possible: it reads the chosen
  repositories and writes nothing.
- The same mirror would work with GitLab or any Git server over HTTPS.

## Consequences

- Forgejo stays on every platform, with its LXC and memory.
- A push reaches Komodo up to about two minutes later than with Forgejo.
- Pull requests, issues and reviews stay on GitHub: only commits, branches
  and tags are copied.
- `urbex release` takes one more step, the push of the tag.
- Moving or deleting a release's tag on GitHub doesn't change the images
  already published.
- The platform's Forgejo must reach github.com over HTTPS.

## Open points

To agree before this ADR is accepted, each with the recommendation above:

1. **Architecture**: A, the mirror, or C, a platform with no Forgejo?
   *Recommended: A.*
2. **The choice**: per project in `urbex.yaml`, or one for the whole
   platform in `urbex.platform.yaml`? *Recommended: per project; a
   platform can have both kinds.*
3. **`urbex release`**: print the commands and wait, or create the tag
   with a second, optional token that can write? *Recommended: print and
   wait; the optional token later, if asked for.*

To check while implementing, against GitHub itself: the sync with a
fine-grained token, how to read the token's expiry, that creating a mirror
again keeps the images on Forgejo, and that a moved tag never republishes
a release.

## Tasks that follow

In urbex-cli, with the docs in urbex:

1. [urbforge/urbex-cli#222](https://github.com/urbforge/urbex-cli/issues/222)
   (0.4): `urbex release` refuses on a mirror, and the bridge by hand is
   documented. It is the first piece of this ADR.
2. Forgejo's sync settings in bootstrap; `repository` in the manifest
   (schema in urbex first); `githubToken`; `urbex apply` creates the
   mirror.
3. `urbex release` for a project on GitHub.
4. `status` and `doctor`: last sync, token refused or expiring.
5. Changing a project's repo later, in both directions.
6. An e2e step with a mirror of a repo on the test's own Forgejo.
