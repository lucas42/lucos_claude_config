---
name: project-stale-dependabot-priority
description: Top strategic priority from 2026-12-11 — fix flapping lucos_repos stale-dependabot-prs check (alert fatigue + hands-off auto-updates)
metadata:
  node_type: memory
  type: project
  originSessionId: 5226ef3b-4c2d-46c3-9546-1445850e14cb
  modified: 2026-12-11T16:43:08.860Z
---

On 2026-12-11 lucas42 made fixing the flapping lucos_repos `stale-dependabot-prs` check the **#1 strategic priority**, with two angles: (1) reduce alert fatigue — he is fed up with the number of emails from that check; (2) keep software up to date automatically with no human or agent involvement.

**Why:** the check flaps constantly from varied causes (pre-release base images, broken Dependabot runs, auto-merge races), and each flap is an email.

**How to apply:** tickets advancing either angle get Priority = High and sit at the top of the board. SRE leads angle 1, architect leads angle 2 (also updating `lucos/docs/priorities.md`, which still listed the completed photos migration). Initial set raised/moved: lucos_media_metadata_manager#504, #465; .github#77; lucos#273; lucos_repos#561, #562. lucos_deploy_orb#202 deliberately NOT raised: requiring checks there makes failing Dependabot PRs sit open, which would add stale-PR fires — left for the architect to weigh.
