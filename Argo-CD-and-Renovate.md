# Argo CD and Renovate

A worked setup from the cluster kube-drift was written for: 77 Argo CD Applications across 74
repositories on a self-hosted forge, with Renovate keeping the manifests and chart pins current.
kube-drift sits between them. It knows what is installed and what upstream has released, and once it
has Renovate's report it also knows what Renovate already has for each row, so a drift row can be
approved in place.

The [README](https://github.com/opswhisperer/kube-drift#argo-cd) documents every key used here.
This page is the shape of the whole thing, and the parts that aren't obvious from the reference.

Hostnames below are placeholders: `git.example.com` is a Forgejo instance, `argocd.example.com` is
Argo CD, `drift.example.com` is kube-drift.

## The loop

```
cluster  ──scan──▶  kube-drift  ──Upgrade ticks a box──▶  dependency dashboard
   ▲                                                              │
   │                                                              ▼
Argo CD  ◀──merge──  pull request (validate + Argo diff)  ◀──PR──  Renovate
```

Two of the six hops are a person's: ticking a box, and merging the pull request. Nothing in it
merges or deploys on its own.

## 1. Turn on the Argo CD scan

Argo CD renders charts itself (`helm template`), so it never writes the Helm release Secrets
kube-drift normally reads releases from. Without this, a chart deployed only by an Application
isn't listed as a release, its workloads show as plain manifests, and a chart moved from
`helm install` to Argo CD stays pinned at whatever version Helm last installed, because the stale
Secret is still there.

```yaml
# config.yaml
argocd:
  enabled: true
  namespaces: [argocd]              # where the Application objects live
  url: https://argocd.example.com   # >= 0.8.0: makes each row's Application a link
```

```yaml
# kustomization.yaml
resources:
  - https://github.com/opswhisperer/kube-drift//deploy/base?ref=v0.8.1
components:
  - https://github.com/opswhisperer/kube-drift//deploy/components/argocd?ref=v0.8.1
```

The component adds one rule to the read-only ClusterRole (`get`/`list` on
`applications.argoproj.io`). It isn't in `deploy/base` because an Application can carry inline Helm
values, so a cluster without Argo CD has no reason to grant it.

With it on, each `chart:` source becomes a release: name from `helm.releaseName`, namespace from
`helm.namespace` or the destination, and the version Argo CD actually deployed from
`status.sync.revision` (or the matching `revisions[i]` for multi-source apps; while out of sync, the
last deployment in its history).

## 2. Turn on the Renovate inbox

```yaml
# config.yaml
renovate:
  enabled: true
  forge:
    type: forgejo                      # forgejo, gitea or github
    url: https://git.example.com
  dashboard_title: "Renovate: dependency dashboard"   # only if you changed dependencyDashboardTitle
```

Then POST Renovate's report after every run. Run Renovate with `reportType: file` and send the file
with an API key:

```yaml
      - name: Renovate
        env:
          RENOVATE_REPORT_TYPE: file
          RENOVATE_REPORT_PATH: /tmp/renovate-report.json
        run: renovate

      - name: Send the report to kube-drift
        env:
          KEY: ${{ secrets.KUBE_DRIFT_API_KEY }}
        run: |
          [ -s /tmp/renovate-report.json ] || { echo "no report file"; exit 0; }
          curl -fsS -X POST -H "Authorization: Bearer $KEY" -H 'Content-Type: application/json' \
            --data-binary @/tmp/renovate-report.json https://drift.example.com/api/renovate/report
```

A report for some repositories (a run limited with `repositories`) replaces just those; the rest
stay as they were. That matters for the one-repository runs in step 4.

## 3. What the rows say

| On the row | Means |
|---|---|
| **Upgrade to v…** | Renovate is waiting for approval in that repository's dashboard. The button ticks the box |
| **Renovate PR #n** | The PR is open (a link) |
| **Renovate: …** | Renovate has the branch planned but is waiting (schedule, rate limit), or you just approved it |
| *tracked* | Renovate watches it and has nothing pending |
| *not tracked by Renovate* | Renovate doesn't know this dependency at all |

That last state is worth watching. A row showing a new version with *not tracked by Renovate*
underneath means a gap in the Renovate config: a file outside `includePaths`, a manager that isn't
enabled, or an image pinned somewhere Renovate doesn't look. Renovate can't report those itself,
because they are the updates it isn't looking for.

Matching is conservative: an image by name (with or without its registry, so `quay.io/org/app`
matches Renovate's `org/app`) and tag; a chart by name and installed version. When the same image
and tag appear in several repositories, the Argo CD Applications of the row's namespace decide which
repository owns it, which only works when `argocd:` is on.

## 4. Approving, and getting the PR straight away

To let **Upgrade** tick the box, put a token that may edit issues in the repositories Renovate
manages into `kube-drift-credentials`, key `renovate-forge-token`:

```bash
kubectl -n <namespace> create secret generic kube-drift-credentials \
  --from-literal=renovate-forge-token='<token>'
```

Use a bot account with **issue write only**. kube-drift edits nothing else, and nothing here touches
the cluster. Without the token the rows still show Renovate's state and approving stays on the forge.

By default Renovate then opens the PR on its *next* scheduled run. To get it in about a minute, have
a workflow in each repository start Renovate when the dashboard issue is edited:

```yaml
# .forgejo/workflows/renovate-trigger.yml
# On GitHub Actions the same file works with runs-on: ubuntu-latest and the dispatch URL
# https://api.github.com/repos/<org>/<renovate repo>/actions/workflows/renovate.yml/dispatches
on:
  issues:
    types: [edited]

jobs:
  trigger:
    # the bot rewrites the dashboard on every run: only a person's edit counts
    if: >-
      github.event.issue.title == 'Renovate: dependency dashboard' &&
      github.event.sender.login != 'renovate-bot'
    runs-on: docker
    container: { image: alpine:3.22 }
    steps:
      - name: Start Renovate for this repo if a box is ticked
        env:
          BODY: ${{ github.event.issue.body }}
          TOKEN: ${{ secrets.RENOVATE_TRIGGER_TOKEN }}
        run: |
          set -eu
          printf '%s\n' "$BODY" | grep -qE '^ *- \[[xX]\] ' || { echo "no ticked box"; exit 0; }
          apk add --no-cache curl >/dev/null
          curl -fsS -X POST -H "Authorization: token $TOKEN" -H 'Content-Type: application/json' \
            -d "{\"ref\": \"main\", \"inputs\": {\"dryRun\": \"none\", \"repos\": \"$GITHUB_REPOSITORY\"}}" \
            "$GITHUB_SERVER_URL/api/v1/repos/<org>/<renovate repo>/actions/workflows/renovate.yml/dispatches"
```

Two conditions keep that from looping: the editor must not be the bot (which rewrites the dashboard
on every run, and that is itself an `edited` event), and a box must actually be ticked.

## Who can do what

Four accounts, four scopes. None of them can merge, and none can change the cluster.

| Account | Can do | Cannot do |
|---|---|---|
| Renovate's forge user | Read the covered repositories, push branches, open PRs, write dashboard issues | Merge; reach the cluster |
| The trigger bot | Start exactly one workflow | Read or write repository contents |
| kube-drift's forge token | Edit issues in the covered repositories | Anything else on the forge |
| kube-drift in-cluster | `get`/`list` (its read-only ClusterRole) | Write anything |

## Notes from running it

- **Scope Renovate from whatever Argo CD already lists.** In this setup Renovate's repository list is
  computed from the same inventory that generates the Applications, so onboarding an app to Argo CD
  puts it in Renovate's scope with no second list to keep in step.
- **A chart pin can live outside the app's repository.** If an Argo CD Application holds the chart
  version (rather than a `Chart.yaml` in the app repo), Renovate needs a custom regex manager to see
  it, and whatever generates your Applications has to re-run in the same commit.
- **Don't close a dependency dashboard.** Renovate only reads an open one; closing it opens a fresh
  issue and loses the approvals, so the **Upgrade** button has nothing to tick.
- **Floating tags.** Apps on `latest` carry no version, so kube-drift compares digests instead
  ("newer image behind tag"). Those are usually better left to an image watcher than to Renovate.

## The long version

A full writeup of this setup, including the Argo CD inventory that generates the Applications, the
pre-approval impact comments and the PR checks that post Argo CD's rendered diff:
**[One loop for updates: Argo CD, Renovate and kube-drift](https://clusterflux.io/infra/argo-renovate-kube-drift/)**.
