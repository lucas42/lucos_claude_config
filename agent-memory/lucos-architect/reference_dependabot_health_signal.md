---
name: dependabot-health-signal
description: Dependabot run conclusion is noise; "no PR since K failed scheduled runs" is the signal. Run/PR lists are public; lucos-repo-audit App permissions
metadata:
  type: reference
---

Measured 2026-12-11 (lucos_repos#561, convention `dependabot-updates-flowing`; sibling #562 node-version-pins-consistent):

- Dependabot runs are Actions runs, `path == dynamic/dependabot/dependabot-updates`, `event=dynamic`. The title is `<eco> in <dir> - Update #N`. A ` for x,y` clause means a security-update run.
- **Run `failure` is useless as a signal.** Healthy repos fail daily on per-package errors (registry_error and the like) and still open PRs. Annotations are byte-identical between broken and healthy runs. The discriminator is whether `create_pull_request` happened, i.e. whether a Dependabot PR came out.
- Rule: the last 3 scheduled runs failed AND no PR since the oldest of them, OR no run in 2× interval+1d. Express it in runs, not days (about 30% of entries are weekly).
- Run and PR lists are **publicly readable** on public repos, with no `actions` permission needed. Private repos return 403.
- `lucos-repo-audit` App permissions: administration, contents, dependabot_secrets, issues, metadata, secrets (read via `gh-as-agent apps/<slug>`). It has no actions, pull_requests or vulnerability_alerts.
- Silent-dead-config precedent: 8 `docker` entries in Dockerfile-less repos failed weekly for about 37 weeks unnoticed. Nobody reads run failures.

**How to apply:** for any "is automation X still working" detector, look for an outcome artefact (a PR, an event) instead of the job's status.
