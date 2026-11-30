---
name: pattern-github-silently-disables-automerge
description: "GitHub can disable auto-merge on a Dependabot PR seconds after the last required check goes green, with no reason recorded — the PR then sits until someone merges it by another path. Occurrence log; a 2nd sighting changes the remedy arithmetic."
metadata:
  type: pattern
---

**Symptom:** a Dependabot PR with all required checks green sits unmerged for days, and `lucos_monitoring`'s `stale-dependabot-prs` check on `lucos_repos` goes red at the 48h mark.

**Tell that distinguishes it from an ordinary blocked PR:** the issue timeline contains an `auto_merge_disabled` event that *nothing in our system asked for*, moments after the final required check reports success. Check it with:

```bash
gh-as-agent --app lucos-site-reliability "repos/lucas42/{repo}/issues/{N}/timeline?per_page=100" \
  --jq '.[]|{event,created_at,actor:.actor.login}'
```

**Occurrence log — append here rather than filing a ticket.**

| # | date | PR | gap | notes |
|---|---|---|---|---|
| 1 | 2026-08-11 | lucas42/lucos_repos#485 | 6d15h | `auto_merge_enabled` 07:11:02Z → last required check (`Analyze (go)`) green 07:14:55Z → `auto_merge_disabled` **07:14:58Z**, both by `lucos-ci[bot]`. Merged 08-17 via the code-reviewer approval path. |
| 2 | 2026-11-29 | lucas42/vue-leaflet-antimeridian#108 | ≥1d4h | enabled 18:53:52Z → required `Analyze (javascript)` green 18:54:34 → disabled **18:54:39** (5s, same shape as #1). DIFFERS from #1: main moved 18:54:20 (#107 merged; both touch package-lock) — so 'base moved' NOT ruled out here. Supervised repo ⇒ code-reviewer approval doesn't merge. Asked sysadmin to rerun the dependabot job 11-30. |
| 3? | 2026-11-30 | lucas42/lucos_media_seinn#694 | — | disabled 22:43:26Z while `test` was red then being re-run by me (flake seinn#696) — probably a DIFFERENT mechanism (failed check + rerun), don't count it toward the GitHub-side tally without checking. |
