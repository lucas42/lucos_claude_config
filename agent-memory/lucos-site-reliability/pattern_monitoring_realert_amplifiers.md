---
name: pattern-monitoring-realert-amplifiers
description: Why a continuously-red check emails repeatedly — dependency-deploy cascade (no pre_existing, #329), partial recovery emailed as alert (#330), lucos_repos restart-green (#563); classify alerts before blaming the check
metadata:
  type: project
---

A check that stays red can send many emails without anything changing. Measured on lucos_repos `stale-dependabot-prs`, 2026-11-12→12-11: 35 emails, of which only 14 were genuine episodes.

- **Dependency-deploy cascade (lucas42/lucos_monitoring#329).** When a window closes, `monitoring_state_server` cascades `#pending_verification{sources=DepSources}` with NO `pre_existing`, so the #277 "failing set unchanged" gate treats every failure as new. Every `fetch-info` probe dependsOn [lucos_router, lucos_dns] ⇒ one dns deploy cascades to ~35 systems, and each router release counts twice (avalon and xwing). Log tell: `Cascading pending_verification to X` → `still unhealthy after deploy — alerting` ~40s later. Control: the system's OWN deploy logs `failing set unchanged — suppressing re-alert`.
- **Partial recovery = alert email (lucas42/lucos_monitoring#330).** `meaningfulChange` = failing-KEY-set differs, so a shrink sends "N failing check" alert. ~4% of estate alerts.
- **Restart reads green (lucas42/lucos_repos#563).** `LastFetchAt.IsZero()` ⇒ ok:true ⇒ false recovery + re-alert ~25s after each repos deploy.
- Also seen, NOT ticketed: monitoring self-restart re-alerts red systems (alerted state is in memory); one unexplained own-deploy re-alert (11-30 08:07).

**How to apply:** when someone says "this check is flappy / too many emails", classify every Alert in Loganne as NEW (ok→red), RE-ALERT (already red: correlate ±5min with deploySystem of the system AND of lucos_router/lucos_dns, monitoringSelfRestart, other checks joining or leaving), or RECOVERY, before touching the check itself. Related: [[pattern-monitoring-realert-per-deploy]], [[pattern-failthreshold-counts-source-updates]].
