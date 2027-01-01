# Fork maintenance guide

Fork of headplane that adds a Helm chart and nothing else.
`origin` = `k3k8/headplane` (ours), `upstream` = `tale/headplane`.

> `upstream` is fetch-only: set its push URL to `no_push` in every clone, so a
> stray `git push` cannot reach tale/headplane.
> `git remote set-url --push upstream no_push`

This repository is public. Keep hostnames, addresses, keys and the names of
the people and places it is deployed for out of commits, docs and PRs.

## What this fork adds

| Area    | Files                                  | Why                                                                                                                                                                          |
| ------- | -------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Chart   | `kubernetes/headplane/`                | Upstream ships no Helm chart. This one runs Headplane with Headscale as a sidecar in one pod, and mounts Headscale's config read-only so git stays the only source of truth. |
| Release | `.github/workflows/release-chart.yaml` | Packages the chart into a GitHub release and serves the Helm repo index from GitHub Pages.                                                                                   |
| Docs    | `FORK.md`                              | This file.                                                                                                                                                                   |

There is no application code here. The chart runs the official image,
`ghcr.io/tale/headplane`, so there is no image to build. Keep it that way: if
something in the app needs fixing, look for it upstream first (see History).

`git diff --stat upstream/main...main` must list only the files above.

## Two versions to track

- **The base** of `main` is `upstream/main`, the unreleased next minor.
- **The image** the chart runs is upstream's newest _release_, set by
  `appVersion` in `Chart.yaml`. Releases are cut from `release/X.Y`, so they
  are not ancestors of `main`.

What reaches a cluster is the image, not the base. For a security fix, raise
`appVersion`. Merging `upstream/main` alone changes nothing that runs.

## Tracking upstream

Merge upstream into `main`. Do not rebase: that needs a force-push.

```bash
git fetch upstream --tags
git log --oneline main..upstream/main
git worktree add -b chore/follow-upstream-<yyyy-mm> ../follow origin/main
cd ../follow
git merge --no-ff upstream/main
git diff --stat upstream/main HEAD   # only the fork's files
```

Merge the PR with **a merge commit**. Squashing or rebasing it drops upstream's
history, and the next follow starts again from the old base.

Then move the image, if there is a newer release:

1. Read the release notes and `git diff vOLD vNEW -- app drizzle internal
   Dockerfile` with the chart in hand. What matters is
   `app/server/config/` (keys the chart renders in `configmap-headplane.yaml`),
   `app/server/oidc/`, the Kubernetes integration, and `drizzle/` (a new
   migration means no way back to the older image).
2. Set `appVersion` and raise `version` in `Chart.yaml`. Add an "Upgrading to"
   section to the chart's README.
3. Run the checks below.

## Checks

```bash
pnpm install --frozen-lockfile
pnpm run typecheck && pnpm run lint && pnpm test:unit
go test ./internal/...

helm lint kubernetes/headplane
# Compare the render with the chart that is deployed now
helm template headscale <old chart>          -f <values in use> > old.yaml
helm template headscale kubernetes/headplane -f <values in use> > new.yaml
diff old.yaml new.yaml
```

The PR's Build workflow runs upstream's integration tests. They start
Headscale containers, and the agent ones send real signals to processes, so
leave them to CI instead of running them on a shared machine.

For a new image, also start it locally next to Headscale, with the rendered
config mounted read-only and a throwaway OIDC provider such as dex. Sign in on
the old image, swap in the new one on the same data directory, and check that
the session still works and that a new sign-in does too.

## Publishing

- **Merging to `main` publishes the chart** when `Chart.yaml`, `values.yaml` or
  `templates/` changed. Always raise `version` with such a change: the workflow
  overwrites the package of a version that already exists.
- Clusters pin the chart version in their own repository. Nothing changes there
  until that pin moves, so publish first, then move the pin.
- Do not push tags to `origin` by hand, above all not upstream's `v*` tags (no
  `git push --tags`). Any pushed tag starts upstream's Release workflow in this
  fork.
- `Docs (beta)` fails on every push to `main`. It deploys upstream's docs site
  and needs their Cloudflare credentials. Ignore it.

## Before taking the next minor (0.9)

Already on `upstream/main`, not in any 0.8.x image. Check these against the
values in use before `appVersion` moves to it:

- **Headscale's `oidc.allowed_domains` and `oidc.allowed_users` start applying
  to Headplane's own sign-in.** The chart mounts Headscale's config, so this
  turns on by itself. Everyone who signs in to Headplane needs a matching email,
  and the provider has to send `email_verified: true` to Headplane's client too,
  not only to Headscale's. The owner always gets in.
- **`oidc.allowed_groups` applies to Headplane's sign-in as well.** The chart does
  not render that key today, so nothing happens yet. If it is ever added,
  Headplane's own `oidc.scope` needs `groups` too when the provider only sends
  the claim on request, or nobody but the owner gets in.
- **Only owners, admins and IT admins can pick which Headscale user their account
  links to** after signing in. Everyone else links automatically, by subject or
  email, or is linked from the Users page.
- **`disableApiKeyLogin: true` starts refusing API keys** at sign-in while single
  sign-on works. Until now it only hid the field.
- **The Kubernetes integration restarts Headscale** (SIGTERM) instead of sending
  SIGHUP after a config edit. With the config read-only nothing triggers it, and
  the sidecar's `restartPolicy: Always` would bring Headscale back.
- **DNS records become editable again** in the UI with a read-only config, as
  the chart always intended. Update "Where the configuration lives" in the
  chart's README.

## History

| Date       | Base (`upstream/main`)       | Image | Chart  | Notes                                                                                                                                                                                                                                                    |
| ---------- | ---------------------------- | ----- | ------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 2026-10-22 | `fc6f6ce` (after 0.8.1)      | 0.8.1 | 0.1.11 | Rebased, and moved from our own image to the official one. Dropped our fix for linking users: upstream had fixed it.                                                                                                                                     |
| 2026-12-24 | `b02f234` (20 commits later) | 0.8.3 | 0.1.12 | First follow by merge. 0.8.2 fixes GHSA-jhh3-g853-mxjc (images trusted the compromised eMudhra intermediates). 0.8.1 to 0.8.3 has no config, OIDC or migration change. The rest is agent fixes, which the chart does not enable, and a permission check. |
| 2026-12-31 | `6cc25bb` (12 commits later) | 0.8.4 | 0.1.13 | 0.8.4 fixes four permission holes: GHSA-9gqw-6fr2-9c5q, GHSA-5pp7-gqm9-w3w9, GHSA-mxj8-76rx-3rw7 and GHSA-j856-qcm2-p284. 0.8.3 to 0.8.4 has no config, OIDC or migration change, but auditors and viewers can do less with their own machines.          |
| 2027-01-01 | `6cc25bb` (unchanged) | 0.8.4 | 0.1.14 | Key names and the API key command of headscale 0.30. Not a follow: it goes with the headscale image, see "Upgrading to 0.1.14" in the chart README. Headplane calls `/api/v1`, which headscale removes in 0.33, so an image that uses the new API has to come before that. |
