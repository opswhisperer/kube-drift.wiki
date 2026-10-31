# kube-drift wiki

The [README](https://github.com/opswhisperer/kube-drift#readme) is the reference: install, every
config key, the API, and what each scan reads. This wiki is for the things that don't belong in it —
worked setups, and how kube-drift sits next to other tools.

## Pages

- **[Argo CD and Renovate](Argo-CD-and-Renovate)** — a real cluster running kube-drift alongside
  Argo CD and a self-hosted Renovate: what to turn on, what each row state means, and how the
  **Upgrade** button turns into a pull request in about a minute.

## Quick links

| | |
|---|---|
| Install | `kubectl apply -k 'https://github.com/opswhisperer/kube-drift//deploy/base?ref=main'` |
| Config reference | [`config/example.yaml`](https://github.com/opswhisperer/kube-drift/blob/main/config/example.yaml) |
| API | `/openapi.json` and `/docs` on your instance |
| Releases | [Releases](https://github.com/opswhisperer/kube-drift/releases) |
| Bugs and questions | [Issues](https://github.com/opswhisperer/kube-drift/issues) |
