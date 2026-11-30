# renovate

Self-hosted [Renovate](https://docs.renovatebot.com/) for every repository of the EPFL-CePro organization.

- Preset: [`default.json`](./default.json) holds the configuration applied to all repositories
  (7-day release age, groups, majors on approval, `# renovate:` annotations in Ansible vars, `.env` and compose files).
- Workflow: [`.github/workflows/renovate.yml`](../.github/workflows/renovate.yml) runs Renovate.
- Trigger: [`.github/workflows/renovate-dashboard.yml`](../.github/workflows/renovate-dashboard.yml) reacts to ticked
  Dependency Dashboard checkboxes, called from each repository by a copy of [`dashboard-caller.yml`](./dashboard-caller.yml)
  that [`renovate-dashboard-sync.yml`](../.github/workflows/renovate-dashboard-sync.yml) keeps in place.
  CePro-Active itself has no copy (its file of the same name is the reusable workflow): its ticked boxes are handled
  at the next hourly run.

## What it does

1. Every hour, Renovate scans all repositories the Renovate GitHub App is installed on. No onboarding PR and no
   per-repository `renovate.json` are needed: the preset is applied globally.
2. Each repository gets its own Dependency Dashboard issue and Renovate pull requests.
3. When someone ticks a checkbox in a Dependency Dashboard (approve a major, retry, run again...), the repository's
   trigger workflow calls `renovate-dashboard.yml`, which checks that a box was really ticked and dispatches
   `renovate.yml` on that repository only. Renovate's own dashboard edits never tick boxes, so they do not retrigger it.

Two runs over the same scope never overlap: the second one waits.

A repository can still add a `renovate.json` to override the preset, e.g. to disable Renovate with `{"enabled": false}`.

## Running it by hand

Actions tab → *Renovate* → *Run workflow*. `autodiscover_filter` takes globs or `/regex/`, comma-separated
(e.g. `EPFL-CePro/foo,EPFL-CePro/bar`), and `log_level` can be set to `debug` for troubleshooting.

## Dashboard trigger in each repository

Every repository needs `.github/workflows/renovate-dashboard.yml`, a copy of [`dashboard-caller.yml`](./dashboard-caller.yml).
[`.github/workflows/renovate-dashboard-sync.yml`](../.github/workflows/renovate-dashboard-sync.yml) distributes it:
every day, and whenever `dashboard-caller.yml` changes on `main`, it opens a pull request in each repository where the
file is missing or differs. Edit the file here, never in the repositories.

Until that pull request is merged, ticked checkboxes are still handled, at the next hourly run.

## Setup

Two GitHub Apps, both owned by the organization:

| App | Permissions | Installed on |
|---|---|---|
| Renovate (e.g. *EPFL-CePro Renovate*) | Repository: Administration read, Checks read & write, Commit statuses read & write, Contents read & write, Dependabot alerts read, Issues read & write, Metadata read, Pull requests read & write, Workflows read & write. Organization: Members read. No webhook. | All repositories |
| Renovate trigger | Repository: Actions read & write, Metadata read. No webhook. | CePro-Active only |

The Renovate App's key stays in this repository. The trigger App's key is shared with every repository, but all it
can do is start workflows in CePro-Active.

| Name | Kind | Where | Content |
|---|---|---|---|
| `RENOVATE_APP_CLIENT_ID` | variable | CePro-Active | Client ID of the Renovate App. |
| `RENOVATE_APP_PRIVATE_KEY` | secret | CePro-Active | Private key of the Renovate App. |
| `DOCKERHUB_USERNAME` | variable | CePro-Active | Docker Hub account used to list Docker Hardened Images tags on `dhi.io`. |
| `DOCKERHUB_TOKEN_READONLY` | secret | CePro-Active | Read-only access token of that account. |
| `RENOVATE_TRIGGER_APP_CLIENT_ID` | variable | Organization, all repositories | Client ID of the trigger App. |
| `RENOVATE_TRIGGER_APP_PRIVATE_KEY` | secret | Organization, all repositories | Private key of the trigger App. |