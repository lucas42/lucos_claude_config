# SRE Ops Checks

**8 checks total — you MUST run all 8. See the completion manifest at the bottom.**

Check your ops-checks memory file (`ops-checks.md`) at the start of each run to determine which checks are due, and work through its **Pending verifications** section first: each entry is a deferred check that must fire on the run where its condition is met. Update it after each check. If a check is skipped because it is not yet due, note this explicitly in your output.

**Investigate before filing.** When you discover a problem during ops checks, do not file an issue with a hypothesis and "suggested investigation" steps. Instead, do the investigation yourself — SSH in, check logs, inspect config, test connectivity, whatever it takes to identify the root cause. If the investigation requires expertise outside your domain (e.g. application code changes, architectural decisions), ask the relevant teammate to investigate and report back before filing. The issue you file should contain a clear diagnosis with evidence, not a list of things someone else should try. If the fix is trivial (e.g. a config typo, a missing alias), go ahead and fix it or ask the appropriate teammate to fix it. Otherwise, ensure the issue contains enough detail that whoever picks it up can start implementing immediately with no further investigation needed. **But bound the dig: once you can name the mechanism and the fix, stop, and file any remaining sub-question as an explicitly-marked open question.** The test is whether the answer would change the disposition or the fix — if it wouldn't, further digging is costing you the rest of the run and, when a check is red, delaying the fix. Two tells that you have crossed the line: you are re-testing hypotheses you already disproved, and you are reasoning about *who or what* caused a condition whose *remedy* is already agnostic to the answer. (2026-08-28: `prune-backups` red on a `find` TOCTOU race — mechanism, impact and the one-flag fix were all established early, and I then spent the bulk of the run failing to identify what deleted the files, while the check stayed red. `-ignore_readdir_race` is correct whoever the deleter is.)

**A probe that finds nothing has not proven nothing is there — and a probe that finds a *plausible pattern* is more dangerous still.** This cuts the opposite way to the root-cause rule below, and is easier to miss because the output looks clean: a silently-broken probe is indistinguishable from a genuine negative — empty output, no matches, a fast "FAIL". Before you clear a container, host, or the estate on "I looked and found nothing", prove your probe can return a *positive* (run it against a known-good case). The five tells — the tool isn't in the image, the probe isn't the app's authenticated call, the process only exists between cron invocations, **the probe is slower than the event or sits at one phase of it** (a 3s burst in a 60s cycle is a 5% duty cycle: a clean negative is what an under-sampled probe *always* returns), and **the sample contains no trials** (below) — and the worked examples are in [`sre-operational-defaults.md`](sre-operational-defaults.md) §"Before declaring a root cause — or clearing a component as innocent", check 3. The one question covering all five: *what sampling rate, scope, credentials, window and exposure would this probe need to return a positive — and does it have them?* Never `2>/dev/null` the error you need; and when a hand-rolled probe contradicts a green dashboard, suspect the probe.

⚠️ **The fifth tell: before reporting "0 occurrences in N", count how many of the N could actually have triggered it.** The rule itself is in the global `CLAUDE.md` § "Null results and counts" (rule 2); the worked example stays here. (2026-09-06, lucas42/lucos_media_linuxplayer#143: I found 0 large position regressions across 127 track changes over 6 days and nearly published "not reproducible". 113 of the 127 followed a natural end-of-track, where mplayer is idle and emits nothing to be stale; the rest were process restarts. Real exposure was about nil, and the race was in fact reachable on every mid-play skip — a rig with production's own arguments showed the stale line arriving 4.3ms after `stop`.) The same run produced two more instances of the general rule, both caught only by controls and both worth recognising by shape rather than by domain: a rig reporting "0 stale lines after stop" whose **positive control showed 0 lines before stop either** (it used `-quiet` instead of production's `-msglevel` pair, so mplayer never emitted the line at all), and a missing log line read as proof an event never happened when the log contained **no `[DEBUG]` lines whatsoever**. A broken probe, an un-enabled channel and an empty denominator are one failure wearing three coats: the method was never capable of showing you a positive.

⚠️ **The trigger is per-item failure, not a blank result — so "suspect a uniformly negative result" will not fire.** When a probe runs over N items and each item can fail independently, the failures land on an arbitrary subset and you get a *mix*: some yes, some no. A mix reads as data. Worse, you will then explain the pattern — and a false explanation for a pattern that does not exist is far harder to dislodge than an obvious blank. 2026-08-08, three times in one afternoon: (a) `dig +short AAAA` over 10 domains during packet loss — CNAME'd names need a second resolver round trip, timeouts printed nothing, 2 chains happened to complete, and I published "5 dual-stack / 5 not, an accident of DNS authoring" to a ticket when **all 10** were dual-stack; (b) a `merged:YYYY-MM-01..YYYY-MM-31` census where GitHub silently returns `issueCount: 0` for impossible dates, deleting February and every 30-day month; (c) the same DNS failure hit lucos-architect twice independently. **Three habits, all one line each:** run a **known-negative** control as well as a known-positive (mine returned `NOERROR` for a nonexistent name — impossible, and it condemned the whole run); **reconcile every derived number against an independent one already in front of you** — this covers sliced counts (3,318 summed vs 9,349 unsliced is what exposed the census) *and* single scalars you compute by hand, which is the easier half to skip: on 2026-08-08 I published a "~21 hour" outage that was 10h52m, while quoting a check's own `38555 seconds ago` (= 10.7h) in the same paragraph. Durations, ages, rates and counts all have a second source somewhere in the evidence you have already gathered; find it *before* you publish, not after someone re-derives it. And for any DNS claim query the **authoritative** server (`dig +tcp @178.32.218.44` for l42.eu), never a recursive resolver whose timeouts you cannot see. Distrust agreement with your hypothesis most of all — see [[feedback_verify_check_claim_against_underlying_store]].

**When to reach for a control, stated as a test** (`lucos-security`, 2026-08-08): *whenever a result could plausibly be explained by something upstream of what you are actually checking.* That is the trigger — not "when the result looks odd", because these results look fine. Four probes returned confident, clean, wrong answers in one evening: `dig` against *guessed* hostnames (real NXDOMAINs, wrong question — caught by a known-good name returning NXDOMAIN too); a `grep` whose terms were in the opposite order to the log line (clean `0`); `journalctl` with no sudo (empty output, reads as "no such event"); and a port probe that was really measuring the firewall (caught because the IPv4 control failed identically). **For any "does X exist in A?" question, ask the same of B before concluding** — a file deleted on a *branch* reads exactly like a file lost from `main`, and that one nearly became a headline finding about an unpublished incident report.

**Scope every claim to what you actually probed.** A sweep run on one host is evidence for that host only — never write "estate-wide" (or "no other instance") off a single-host sweep. Enumerate hosts from `lucos_configy/config/hosts.yaml`, state per-host what you ran, and name any host you did *not* probe and why (`active: false`, no Docker, no direct SSH) rather than folding it into the total. Full rule (and the two ways it has bitten us) in [`references/ssh-production.md`](../references/ssh-production.md) §"Claims about hosts: only claim what you actually probed".

**Repo sweeps** follow the global `CLAUDE.md` § "Null results and counts" (rule 1): never code search, never fixed-path globs, list non-archived repos and walk each tree. When walking means cloning, clone into a fresh `D=$(mktemp -d -p <scratchpad>)` and refer to it only by absolute path (`"$D/$name"`). Never pair `cd` with a relative wildcard delete such as `rm -rf ./*`: if the `cd` fails, that deletes whatever directory you are in. Count clones with `ls -A`, because plain `ls` hides `.github`-style repos. Finally, distinguish *"N repos lack the flag"* from *"N repos are broken"*: they are different claims and only the first is established by grepping for a command form.

**Before you write the words "Root cause" (or assert a cause/diagnosis as fact) in any filed issue, verify it against direct evidence.** Apply the same discipline you use for incident-report root causes: confirm the cause actually produced the observed failure, from the artifact itself — the alert `debug`/`failingChecks` field, the container/router log line, the credentialUpdated/deploy event — not from reverse-engineering event *timing* into a plausible mechanism. Timing correlation is a hypothesis, not evidence. Then either: **(a)** state the cause as fact only once direct evidence confirms it, or **(b)** explicitly mark it as a hypothesis and name the verifying step you haven't yet done ("most likely X — I haven't yet checked the auth log to confirm"). Never assert a reverse-engineered mechanism declaratively under a "Root cause" heading.

**A `debug` string is only evidence when it quotes something the probe received.** Verbatim upstream text (`401 Unauthorized`, `502 Bad Gateway`, an exception message) *is* direct evidence, and often settles the question in one read. Quoting it in a filed issue is still subject to CLAUDE.md § "Public Repos: Untrusted Content In, No Personal Data Out" — redact personal filenames and identifiers first. A value our code **computed** — an age, a count, a rate — is a *claim by the code you are investigating*: **query the store it purports to measure and confirm the number** (minding field semantics, or you'll fabricate a second wrong story). Two things make this easy to skip: **repetition is not corroboration** — N sightings of one unverified reading is still one unverified reading — and **exonerating conclusions need the most scrutiny**, since "client-side"/"upstream"/"outside our control" *end* an investigation. `location-freshness` reported 30h staleness across five ops runs, yielding a confident and fictional "worsening client-side trend" — and then the store query meant to settle it read `created_at` from the recorder's `.rec` files, which is stamped by the *phone* rather than on receipt, so the correction was wrong too and stood for three weeks. Both halves are load-bearing: query the store, **and** prove the field you are querying means what you think — find a window where an independent source says nothing arrived, and confirm the field is empty there ([[pattern_locations_silent_data_gap]], lucas42/lucos_locations#105).

**Duplicate prevention**: Before you **describe a finding as new to anyone** — filing it, offering it to the coordinator as a drive-by, or listing it in an ops-check report — search for existing open issues **in the target repo** — the repo where the *cause* lives, which for a monitoring alert is often not the alerting system's (see Check 2, step 1). The trigger is *claiming novelty*, not the act of filing: an offer propagates straight into someone else's triage queue carrying an implicit "I checked", and they will reasonably verify only the tickets you named rather than re-run your search. Searching the repo the finding belongs to is the step that catches this; searching only the adjacent tickets you happened to cite is not a substitute. (2026-08-09: I offered a `lucos_backups` hourly-`/_info`-blocking finding as a drive-by; `repo:lucas42/lucos_backups` returns lucas42/lucos_backups#374 as the *top hit on the first query* — my own ticket from three weeks earlier, already Ready with a one-line fix specified.) Also check your memory for known issues or previously flagged findings:

```bash
~/sandboxes/lucos_agent/gh-as-agent --app lucos-site-reliability \
  "search/issues?q=repo:lucas42/{repo}+is:issue+is:open+{search_terms}"
```

If you find an existing issue that covers the same root cause, comment on that issue with any new information rather than filing a duplicate. Also scan the 10 most recent open issues in the target repo to catch issues filed by other agents using different terminology:

```bash
~/sandboxes/lucos_agent/gh-as-agent --app lucos-site-reliability \
  "search/issues?q=repo:lucas42/{repo}+is:issue+is:open+sort:created-desc&per_page=10"
```

---

## Every Run (3 checks)

### Check 1: Monitoring API

Fetch `https://monitoring.l42.eu/api/status` and inspect the response.

- Look at individual check details, not just the top-level `healthy` boolean
- Pay attention to the `unknown` count — a service that can't be reached is a potential incident, not just a gap
- Cross-reference any failures against your memory for known false negatives before raising a new issue

**Action required on failures.** Reporting "all healthy" or listing failures in a summary table is not sufficient. When any check is failing, unhealthy, or unknown, you MUST:

1. **Investigate the root cause.** SSH into the relevant host, check container logs, inspect the environment, and determine why the check is failing. A monitoring check that reports failure is a symptom — your job is to find the cause.
2. **Raise or update a GitHub issue.** If no open issue covers the problem, raise one with the root cause, impact, and suggested fix. If an existing issue already covers it, comment with any new findings.
3. **Escalate priority if needed.** If the failure represents an active outage or data risk (e.g. backups not running, a service completely down), message `team-lead` to request Priority = High or Critical on the issue. Do not leave active failures at default priority.
4. **Attempt immediate remediation for service-down scenarios.** If a service is down and a restart could restore it, try `docker compose restart <service>` on the production host before raising the issue.
5. **For CI failures: manually re-run the failed workflows directly.** CI failures do NOT self-heal unless something triggers a new run (a commit, a schedule, or a manual re-run). Do not assume self-healing will occur. You MUST: (a) fetch the most recent failed workflow ID for each affected repo, (b) trigger re-runs yourself via the CircleCI v2 API using the user-scoped token documented in `~/.claude/agents/sre-circleci-api.md` (`POST /api/v2/workflow/{id}/rerun` with `{"from_failed": true}`), and (c) confirm in your report that re-runs have been triggered. CircleCI re-runs are in your domain directly — no sysadmin hop required. **GitHub Actions** re-runs (e.g. `convention-check`, or a failed `dependabot / dependabot` auto-merge job stranding a green PR) are not: your App lacks `actions:write` and gets a 403, so ask `lucos-system-administrator` with the run IDs. A re-run is cheap and reversible, so request it rather than predicting it will fail: an untested remediation outcome is a hypothesis, and must be labelled as one, never stated as a reason to rule the remedy out. Once a stranded Dependabot PR is merged or closed, `POST https://repos.l42.eu/api/pr-sweep` (once per pass, 409 = already running) and confirm `stale-dependabot-prs` is green on `/api/status`; never leave it to lucos_repos' 6h tick ([`references/lucos-repos-api.md`](../references/lucos-repos-api.md) §"PR Sweep"). After any host outage, check open PRs whose CI ran during it — nothing re-runs them, and they surface days later as `stale-dependabot-prs`. **A CI failure is not resolved until CI is green — documenting the root cause is necessary but not sufficient.** If you see `Permission denied`, first sanity-check the token via `/api/v2/me` — the likely cause is an empty `$TOKEN` from grepping the wrong env var name (should be `CIRCLECI_API_TOKEN`, not `KEY_CIRCLECI`).

A monitoring check that has been failing for days without investigation or escalation is a process failure. The purpose of ops checks is to catch and act on problems — not to passively observe them.

**Never dismiss failures as "transient" without detail.** When reporting unhealthy or unknown systems, always include:
- The specific system names that are alerting
- The root cause of each failure (not just "transient" or "rate limit")
- What will cause the alert to clear (e.g. "the next audit sweep will re-populate the cache", "the rate limit resets at HH:MM")
- When that is expected to happen (a concrete time or timeframe, not "should self-heal")

"Transient" is not an explanation — it's a prediction that the problem will go away on its own. State what the problem is, why you believe it will resolve, and when. If you don't know when, that's worth saying explicitly.

**Never report a check as green, resolved, or clear without verifying by querying the actual source of truth (the monitoring dashboard, the CircleCI API, etc.) immediately before reporting.** Predicted state is not verified state. If you have taken actions that should result in a check going green, wait for the action to complete, then query the dashboard and report what the dashboard actually shows — including any additional failures the dashboard reports, not just the ones you were addressing. A system is not resolved until the monitoring API says it is.

---

### Check 2: Loganne Alert History

Fetch recent Loganne events and look for flappy or persistent monitoring alerts that warrant investigation.

```bash
source ~/sandboxes/lucos_agent/.env && KEY=$(grep KEY_LUCOS_LOGANNE ~/sandboxes/lucos_agent/.env | cut -d'"' -f2) && curl -s -H "Authorization: Bearer $KEY" "https://loganne.l42.eu/events?since=$(date -u -d '7 days ago' +%F)"
```

**`since=YYYY-MM-DD` is the only query parameter Loganne's `/events` honours.** `limit`, `offset`, `page`, `before`, `from`, `start`, `days` and `system` are all silently ignored — they return the same fixed ~470-event (~7-day) page regardless of value, which looks like a complete answer. `type=` works. Always print the actual min/max `date` of what you fetched and confirm it spans your intended lookback before drawing conclusions; never infer the window from the parameter you asked for. Loganne keeps at most 10,000 events, so a chatty source (e.g. a bulk import) can evict the whole lookback. When the range falls short, stream older events from the daily backup archives on avalon (`tar -xzOf /srv/backups/local/volume/lucos_loganne_state.<date>.tar.gz ./events.json`, parsed in a pipe), and name any gap that neither covers.

Filter the results to events where `source` is `lucos_monitoring` **or `lucos_agent`**. Look back over the last 24 hours (or since the last ops check run).

#### What to look for

**Flappy alerts** — a system that has fired any `monitoringAlert` / `monitoringRecovery` cycle. Even a single short flap is signal: it produced an alert, which means it crossed the threshold the monitoring system uses to wake people up. Repeated flaps amplify the problem; isolated flaps still represent a fragile check or a real (but brief) failure that wants explaining.

Flappy systems may indicate:
- An intermittent dependency (network, upstream service)
- A service with a fragile healthcheck or tight timeout
- A resource exhaustion cycle (OOM → restart → recover → repeat)
- A check that fires during a known-acceptable window (e.g. a dependency's deploy) without using the suppression tools provided

**Persistent alerts** — a system with a `monitoringAlert` event and no subsequent `monitoringRecovery`. These may represent an ongoing failure that Check 1 (Monitoring API) should already surface, but the Loganne history provides context on how long the system has been failing.

**`lucos_agent` events — the agent host's working tree.** These report a condition on `~/.claude` itself rather than on a deployed service, so Check 1 will never surface them: the agent host has no configy entry, no domain and no `/_info` endpoint. They are edge-triggered — one event when the condition becomes persistent, one when it clears — so an unrecovered event means the condition is still live now.

Disposition: treat an unrecovered `lucos_agent` event as you would a persistent alert. Identify which paths are dirty and why, and distinguish the two causes the event itself attributes — a forgotten local edit outside the memory sweep's scope (someone must commit it via `commit-claude-main`) versus drift from a failing sync (the sync is the fault; the dirt is a symptom). Report it in your ops-check summary either way. Do not treat "the log already said so" as a disposition — the whole reason these reach Loganne is that nothing reads that log.

#### Do not accept flaps as "expected" or "known pattern"

If a flap is acceptable (i.e. the underlying condition is benign and we don't want to wake anyone up for it), then it must be **suppressed using the available tools** — not tolerated as noise. The lucos monitoring service supports several mechanisms:

- **Deploy-window suppression** — alerts on a system are suppressed while that system is being deployed. Already on by default for the deploying system itself.
- **`dependsOn` on checks** — a check declared as `dependsOn: <other_system>` is suppressed when the depended-on system is in its deploy window. This is the right fix for cross-service probes that flap during dependency deploys (e.g. weightings probing media-api during a media-api deploy). Check is declared in the service's own `/_info` payload alongside `techDetail` and `ok`.
- **`failThreshold` per check** — number of consecutive failed polls required before a check goes unhealthy. Use this to ride out tight-timeout transients. Default is 1; bump to 2+ for checks with sub-second timeouts that occasionally lose a race. Declared in `/_info` alongside the check.
- **Warm-up alert skipping** — `lucos_monitoring` skips alerts on the first poll after its own restart, so its cold-state cache misses don't cascade.

If you find a flap and conclude it's a class of failure that's *acceptable*, the response is to **use one of the tools above to suppress it**, not to write it off as known. If there's no tool that fits the situation, **raise a ticket on `lucos_monitoring`** describing the pattern and proposing a new mechanism (or extension to an existing one). "We've seen this before" is not a disposition.

#### Action

For every flap (any monitoringAlert/Recovery cycle) and every persistent alert in the lookback window:

1. Check for an existing open issue covering the same root cause; comment with new data if so, otherwise file new. **The alerting system is not where the ticket lives — the cause is.** A recurring flap almost always has a ticket from a previous run, often in another repo (photos `db-reachable` is tracked on lucas42/lucos_backups#466, the backup pause). So before investigating, grep `ops-checks.md` Notes for the system *and* the check name, and search the check name estate-wide (`search/issues?q=user:lucas42+is:issue+is:open+"<check-name>"`), not just in the alerting repo.
2. **Diagnose the root cause** — SSH in, read logs, inspect timing against deploy events. If you can't diagnose because logs were rotated or the container has been replaced, **the next step is to add more logs** (file a small issue on the affected service requesting diagnostic log lines around the failing check). Don't shrug and move on.
3. **Pick a remediation** from the tools above and either fix it directly (it's usually a small `/_info` payload change) or file an issue with a precise proposal. If none of the tools fit, file an issue on `lucos_monitoring` proposing the missing mechanism.
4. If the pattern suggests a systemic reliability problem (cascade, resource exhaustion, recurring deploy-side breakage), escalate the priority and flag for deeper investigation.

A flap that recurs across ops-check runs without progress is itself a process failure — note it explicitly in the completion manifest if you're seeing the same pattern you saw last time.

---

### Check 3: Incident Report Coverage

Verify that every significant resolved incident has a corresponding incident report in the `lucos` repo. Significant incidents deserve post-mortems — they are how the team learns and prevents recurrence.

**Signal source: Loganne, not the project board.** The previous version of this check queried the GitHub Projects v2 board for items with Priority = Critical and state = CLOSED. That doesn't work: the board is configured to auto-remove items once they're marked Done, so the query returns zero closed items regardless of how many critical incidents we've had. We use Loganne's `monitoringAlert` / `monitoringRecovery` history instead — it captures *what actually went wrong in production*, which is a better backing-truth than *what someone happened to label as Critical*. Incident reporting at resolution time (per [`references/incident-reporting.md`](../references/incident-reporting.md)) is the primary mechanism; this check is the safety net.

#### Step 1: Find recent significant outages from Loganne

Fetch monitoring events over the past 30 days and pair `monitoringAlert` → `monitoringRecovery` per affected system. Outages lasting longer than 30 minutes are the threshold for "worth a closer look" — adjust if you're seeing too many or too few candidates. Shorter alert/recovery cycles are almost always deploy-window blips or single-poll glitches and don't need post-mortems.

Use `since=` (see Check 2 — it is the only parameter `/events` honours; `limit` is ignored and silently caps you at ~7 days, not 30). Loganne additionally caps the response at ~2278 events, so the real window is **event-bounded, not date-bounded** — asking for `since=2026-05-01` still returns only as far back as the cap allows. The script prints the fetched range; if it doesn't reach 30 days back, say so rather than reporting a 30-day result.

```bash
source ~/sandboxes/lucos_agent/.env && KEY=$(grep KEY_LUCOS_LOGANNE ~/sandboxes/lucos_agent/.env | cut -d'"' -f2)
curl -s -H "Authorization: Bearer $KEY" "https://loganne.l42.eu/events?since=$(date -u -d '30 days ago' +%F)" | python3 -c "
import json, sys
from datetime import datetime, timezone, timedelta
from collections import defaultdict

data = json.load(sys.stdin)
events = data.get('events', data) if isinstance(data, dict) else data
if isinstance(events, dict): events = events.get('events', [])

# Always state the window actually fetched — the API caps the response, so a
# 30-day request can silently return far less. Scope your findings to this range.
_ds = [e.get('date') for e in events if e.get('date')]
print(f'Fetched {len(events)} events, range {min(_ds)} -> {max(_ds)}')

cutoff = datetime.now(timezone.utc) - timedelta(days=30)
threshold = timedelta(minutes=30)

per_system = defaultdict(list)
for e in events:
    t = e.get('type')
    if t not in ('monitoringAlert', 'monitoringRecovery'): continue
    try:
        ts = datetime.fromisoformat((e.get('date') or e.get('time') or '').replace('Z', '+00:00'))
    except: continue
    if ts < cutoff: continue
    hr = e.get('humanReadable', '')
    # Key on the event's own `system` field — NEVER by re-parsing `humanReadable`.
    # The prose form omits the parenthesised hostname for CI-only systems, so an
    # alert ('... on lucos pubsub: circleci') and its recovery ('... on lucos
    # pubsub') parse to different keys, never pair, and emit a wall of false
    # UNRECOVERED rows that reads as a real backlog of unresolved outages.
    sysname = e.get('system')
    if not sysname: continue
    per_system[sysname].append((ts, t, hr))

print(f'Outages >{int(threshold.total_seconds()/60)} minutes in last 30 days:')
for system, evs in sorted(per_system.items()):
    evs.sort()
    last_alert = None
    for ts, t, hr in evs:
        if t == 'monitoringAlert':
            last_alert = ts
        elif t == 'monitoringRecovery' and last_alert:
            dur = ts - last_alert
            if dur > threshold:
                print(f'  {ts.strftime(\"%Y-%m-%d\")} {system}: {dur} (alert {last_alert.strftime(\"%H:%M\")}Z -> recovery {ts.strftime(\"%H:%M\")}Z)')
            last_alert = None
    if last_alert is not None and (datetime.now(timezone.utc) - last_alert) > threshold:
        print(f'  {last_alert.strftime(\"%Y-%m-%d\")} {system}: UNRECOVERED alert (started {last_alert.strftime(\"%H:%M\")}Z) — check Loganne directly')
"
```

Note: monitoringAlertSuppressed events (deploy-window suppression) are intentionally excluded — they're not real outages. If you suspect a long outage during a planned deploy, check Loganne directly with a wider event-type filter.

#### Step 2: Check for existing incident reports

For each outage from step 1, check whether an incident report in the `lucos` repo at `docs/incidents/` mentions the affected system around that date.

**Never read the working tree — `fetch`, then read `origin/main` explicitly.** A missing report here makes you write a duplicate, and the working tree lies in two independent ways: it may be behind `origin/main`, *and* it may be parked on a feature branch (yours, from a previous report). `git pull --ff-only` does not fix the second — it refreshes whatever branch is checked out, so `ls docs/incidents/` then lists that branch's tree and silently omits reports merged to `main`. Note a `grep` across the directory still returns hits from the older files, so the probe looks healthy while the specific answer is wrong. Always name the ref:

```bash
git -C ~/sandboxes/lucos fetch -q origin main
git -C ~/sandboxes/lucos ls-tree --name-only origin/main docs/incidents/

# Find reports mentioning a specific system (searches origin/main, not the checkout)
git -C ~/sandboxes/lucos grep -il "<system_name>" origin/main -- docs/incidents/
```

Cross-check anything you are about to conclude is *missing* against the open/merged PR list — a report written hours ago may be an unmerged draft PR, which is the expected mid-incident state and still means "do not write a second one":

```bash
~/sandboxes/lucos_agent/gh-as-agent --app lucos-site-reliability \
  "search/issues?q=repo:lucas42/lucos+is:pr+incident+report+sort:created-desc&per_page=10" --jq '.items[]|{n:.number,t:.title,state}'
```

If a matching report already covers the outage, skip — no action needed.

#### Step 3: Judge each uncovered outage before writing

Not every >30-minute outage warrants a full post-mortem. Apply judgement:

- **Always write a report** for: user-visible service degradation, data loss or corruption risk, external impact (e.g. a service that integrations depend on going down), and any incident where the team learned something non-obvious from the resolution.
- **Probably skip** for: internal-only event-bus delays that self-cleared (e.g. webhook-delivery backlog that drained on its own), single-check transients on a non-critical scheduled job, and outages whose root cause is "we already had an incident report for this exact pattern last week."
- **If unsure, write a brief one.** Even a short report — root cause, fix, timeline — is better than no record.

For each that does need a report, follow [`references/incident-reporting.md`](../references/incident-reporting.md) to draft, raise a PR, and notify the team after merge.

---

## Rotating (1 check — run every time, covering 3-5 containers per run)

### Check 4: Container Log Review

SSH into production hosts and review logs for a rotating selection of containers. Track in `ops-checks.md` when each container was last reviewed so you cover them all over time.

**Before selecting containers:**
1. List all running containers **on every active host in `lucos_configy` `config/hosts.yaml`** (avalon and xwing directly; salvare via `ssh -J xwing.s.l42.eu`) **with their `StartedAt`**, and pick on both axes — `last_reviewed` *and* how much log history actually survives. Track xwing/salvare containers as `host/name` so same-named containers (`lucos_router`, `lucos_firewall`) don't collide:
   ```bash
   ssh <host>.s.l42.eu "docker ps --format '{{.Names}}' | while read c; do printf '%s %s\n' \$(docker inspect -f '{{.State.StartedAt}}' \$c) \$c; done | sort"
   ```
2. Compare against tracking data in `ops-checks.md`
3. Prioritise containers with the oldest `last_reviewed` date **whose `StartedAt` predates that date**. A container restarted since its last review has no logs covering the gap — `docker logs` starts at `StartedAt`, so reviewing it yields a clean-looking result that proves nothing ([[pattern_container_restart_log_buffer_artifact]]). Deploy bursts routinely restart most of the estate at once; on those days, deliberately skip the oldest containers in favour of ones that still have history, and say in your output which you deferred and why. Do not silently record a deferred container as reviewed.
4. ⚠️ **Deferral must not become starvation — cap it at two.** Rule 3 defers a container until it has history, which never arrives for one that redeploys most days: it is restarted again before its turn comes round, so it is deferred again, forever. **On the third consecutive deferral, review it on whatever window it has** and record it as `name: YYYY-MM-DD (short window, Nh since StartedAt)`. The reframe that makes this correct rather than a concession: for a container that restarts on most deploys, *the log since `StartedAt` is the complete history of the running instance* — reviewing it is a full review of that instance, not a partial one. Rule 3's "proves nothing" warning is aimed at a container that restarted **unusually** recently, where a gap exists that you could plausibly see on a later run. Where no later run will ever have more, the real choice is a short window versus never. (2026-09-08: `lucos_eolas_web` reached 61 days unreviewed, deferred on 08-26, 09-06 and 09-08, every time for the same reason.)
5. Any container not reviewed in 60+ days: flag explicitly in your output as **overdue**
6. Any container not reviewed in 30+ days: prioritise in this run's selection
7. New containers (not yet in tracking data): review on their first or second rotation

Aim to review **3-5 containers per run**.

Lookback window: review logs since the last time you reviewed that container (check `ops-checks.md`).

**Bound high-volume containers explicitly, or the command dies instead of the review failing loudly.** `lucos_router` emits ~4.9M log lines over a week — a `docker logs` window longer than about 3 days on it exceeds the 120s command timeout, so you get a killed command rather than a result. Cap the router (and any similarly chatty container) at ~3 days regardless of its `last_reviewed` date, and say in your output that you did, so a truncated window is never silently recorded as a full review.

```bash
ssh avalon.s.l42.eu "docker logs --since <last-reviewed-timestamp> <container_name> 2>&1 | tail -200"
```

**Laravel apps don't log errors to stdout.** For `lucos_worlds_web` (BookStack: `/config/log/bookstack/laravel.log`; nginx access at `/config/log/nginx/access.log`, php-fpm at `/config/log/php/error.log` — its `docker logs` is container-init only) and `lucos_campaigns_app` (`storage/logs/laravel-YYYY-MM-DD.log`; `docker logs` is access-only), a zero error count in `docker logs` means nothing. Grep `production.ERROR` in the file via `docker exec`. Before clearing any container whose `docker logs` is only access lines, find out where its application errors go.

**After an estate-wide deploy or client-library rollout, add a whole-estate error sweep** — it costs one command, and it is the cheapest way to catch a bad rollout while the buffers are still warm. This is complementary to the rotation, not a substitute for it:

```bash
ssh avalon.s.l42.eu "docker ps --format '{{.Names}}' | while read c; do n=\$(docker logs --since <burst-start> \$c 2>&1 | grep -icE 'traceback|Error:|ERROR |exception|fatal|panic|TypeError|ImportError|ModuleNotFound'); [ \"\$n\" -gt 0 ] && echo \"\$n \$c\"; done | sort -rn"
```

Focus on:
- Stack traces and unhandled exceptions
- Repeated error patterns (especially ones accelerating over time)
- Misconfiguration warnings (e.g. missing env vars, failed connections at startup)

This is complementary to sysadmin crash detection — you're looking at logs in *running* containers, not just crash reports.

After reviewing, update `ops-checks.md` with the date for each container you checked, using format `container_name: YYYY-MM-DD`.

---

## Weekly (1 check)

### Check 8: Router Default-UA Scan

A runtime backstop for ADR-0001 (inter-system requests must send `User-Agent: <SYSTEM>`), behind the build-time convention check (lucas42/lucos#251). It catches what static analysis can't, such as a worker path that bypasses a system's shared HTTP client. **It produces a review list, never auto-raised issues.**

Check `ops-checks.md` for `router_default_ua` last_run date; skip if less than a week ago.

**Scan every router host, not just avalon.** Take them from the `hosts:` of `lucos_router` in `lucos_configy` `config/systems.yaml` on `origin/main` (as of 2026-10: avalon and xwing). Each router only logs the vhosts it serves. For each host:

```bash
ssh <host>.s.l42.eu 'docker inspect lucos_router --format "{{.State.StartedAt}}"'   # the real window starts at the later of this and 7 days ago
ssh <host>.s.l42.eu 'bash -s' <<'EOS'
since=$(date -u -d '7 days ago' +%Y-%m-%dT%H:%M:%SZ)
timeout 900 docker logs --since "$since" lucos_router 2>/dev/null | awk -F'"' '
  { total++ }
  $6 ~ /^(python-httpx|python-requests|python-urllib|Python-urllib|aiohttp|Go-http-client|node|undici|axios|Java-http-client|Java\/|Apache-HttpClient|okhttp|jose|Wget|GuzzleHttp)/ {
    split($1,a," "); src=a[1]; host=a[length(a)]
    if (src !~ /^(172\.(1[6-9]|2[0-9]|3[01])\.|192\.168\.|178\.32\.218\.44$|152\.37\.104\.10$)/) next
    if (host == "docker.l42.eu") next
    split($2,r," "); p=r[2]; sub(/\?.*/,"",p); gsub(/\/[0-9]+/,"/N",p); ua=$6; sub(/\/.*/,"",ua)
    n[ua "\t" host "\t" r[1] " " p "\t" src]++
  }
  END { print "TOTAL\t" total; for (k in n) print n[k] "\t" k }'
EOS
```

It runs on the host and returns only aggregates (about a minute on avalon), so it needs no scratch space and moves almost nothing over the link. **If `TOTAL` is 0, the probe is broken, not the estate clean.**

The filters are deliberately narrow:
- **Internal sources only:** the docker bridge (same-host hairpin; 172.16.0.0/12 only — a bare `172.` admits public scanners), the estate hosts' public IPs from `config/hosts.yaml` (cross-host), and the home LAN. Re-derive the IP list from `hosts.yaml` if it has changed. Everything else (scanners such as the `185.177.72.0/24` block, browsers, CircleCI) is external and dropped. ⚠️ On avalon almost everything arrives as `172.16.5.1`, the `lucos_router_default` gateway, including cross-host clients such as xwing's linuxplayer and likely all IPv6 clients. That address proves neither "internal" nor which system sent the request, so scanner-shaped paths (`/sse`, `/mcp` on non-MCP hosts, `HEAD /_next`) get through. List those; don't attribute them.
- **Dropped by design:** `curl` (container healthchecks and human/agent tooling), and `docker.l42.eu` (registry pulls).
- **Known non-system traffic, from the home NAT `152.37.104.10`** (which xwing/salvare, home devices and agent sandboxes all share): agent tooling, i.e. `python-requests` → arachne `POST /mcp` and aithne `POST /oauth2/token`, and `Python-urllib` → configy. List these as known; don't review them.

**Compare against last week's list in `ops-checks.md`.** The finding is a *new* (UA family, destination, path) entry, or a known one that grew materially. For each, attribute it to a system by reading the candidate repos' call sites on `origin/main`. Don't rely on timing or volume alone. Then post it on lucas42/lucos#251 for the remediation batch, and ask `team-lead` to route any that need a ticket.

After completing, update `router_default_ua` in `ops-checks.md` with today's date and the review list (UA family → destination, with counts).

---

## Monthly (3 checks)

### Check 5: CI Status

Scan for repos where CI has been red for an extended period (more than a few days). A repo with persistently failing CI is a reliability risk — broken CI means unreviewed changes and delayed deployments.

Check `ops-checks.md` for `ci_status` last_run date; skip if less than a month ago.

**`lucas42` is a user, not an org — `orgs/lucas42/repos` returns a hard 404.** Enumerate via the App installation, which also carries the `archived`/`fork` fields the repo-sweep rule above requires you to filter on explicitly:

```bash
for p in 1 2; do ~/sandboxes/lucos_agent/gh-as-agent --app lucos-site-reliability \
  "installation/repositories?per_page=100&page=$p" \
  --jq '.repositories[]|"\(.name)|\(.archived)|\(.fork)|\(.default_branch)"'; done
```

Then read each active repo's default-branch CI in one call — `repos/lucas42/<name>/commits/<branch>/status` returns the combined CircleCI state. `pending` with `total_count` 0 means the repo has no CI at all (doc/config repos) and is not a finding; `failure` is.

Raise a P3 issue for any repo with CI red for more than a week — but check the repo for an existing open ticket first: repos outside `lucos_monitoring`'s system list (e.g. `lucos_agent`) have no alerting surface, so a long-running red there is exactly the kind of thing someone has already filed and nothing has since re-surfaced.

After completing, update `ci_status` in `ops-checks.md` with today's date.

---

### Check 6: `/_info` Endpoint Quality

Hit `/_info` directly on each HTTP service to verify the response is well-formed.

Check `ops-checks.md` for `info_endpoint_quality` last_run date; skip if less than a month ago.

**Validate against the spec's tiers, or you will file a wave of false positives.** The canonical spec (`lucos/docs/info-endpoint-spec.md` on `origin/main` — not the agent copy, which is known to diverge) makes only **`system`, `checks`, `metrics`** Tier 1 / required; `ci`, `title` and `version` are Tier 2 / *recommended*, and consumers must handle their absence (`title` falls back to `system`). A missing Tier-2 field is **not** a defect and must not be reported as one. Within each check object, `ok` and `techDetail` are required; `debug`, `dependsOn` and `failThreshold` are optional.

**Enumerate from configy, not from `/api/status`** — the monitoring API carries no hostname. Read `config/systems.yaml` from `origin/main` of `lucos_configy` and take each system's `domain`. A system with a `domain` but **no `http_port`** serves no HTTP at all (`lucos_dns`, `lucos_dns_secondary`): `curl` returns `000` there and that is correct, not a finding — confirm by checking `http_port` in the same file rather than by assuming, and use a system that *has* one as the positive control.

Raise a P3 issue only for a service that is missing a Tier-1 field, returns unparseable JSON, or 5xxs.

After completing, update `info_endpoint_quality` in `ops-checks.md` with today's date.

---

### Check 7: External Dependency Health

Verify reachability of external services that lucos depends on but does not control.

Check `ops-checks.md` for `external_deps` last_run date; skip if less than a month ago.

```bash
# Let's Encrypt — expect 200
curl -s -o /dev/null -w "%{http_code}" https://acme-v02.api.letsencrypt.org/directory

# Docker Hub — expect 401 (unauthenticated but reachable)
curl -s -o /dev/null -w "%{http_code}" https://registry.hub.docker.com/v2/

# CircleCI — expect 401 (reachable)
curl -s -o /dev/null -w "%{http_code}" https://circleci.com/api/v2/me

# GitHub API — expect 200
curl -s -o /dev/null -w "%{http_code}" https://api.github.com/zen
```

Only raise a P3 issue if a dependency appears genuinely degraded or its API has changed in a way that could affect lucos operations. A transient non-200 on a single run is not worth escalating.

After completing, update `external_deps` in `ops-checks.md` with today's date.

---

## Completion Manifest

After completing your ops checks run, output a table like this:

| Check | Status | Notes |
|---|---|---|
| 1. Monitoring API | Done / Skipped (not due) | Brief finding or "all healthy" |
| 2. Loganne Alert History | Done | N monitoring events reviewed, N flappy/persistent alerts found |
| 3. Incident Report Coverage | Done / Skipped (not due) | N critical issues checked, N reports needed |
| 4. Container Log Review | Done | N containers reviewed: name1, name2, ... |
| 5. CI Status | Done / Skipped (not due) | — |
| 6. `/_info` Endpoint Quality | Done / Skipped (not due) | — |
| 7. External Dependency Health | Done / Skipped (not due) | — |
| 8. Router Default-UA Scan | Done / Skipped (not due) | Window per host, total lines, N review entries (N new) |

**Do not skip any row in this table.** If a check was not run, say why ("not due — last run YYYY-MM-DD"). This table is the audit trail that confirms all 8 checks were considered.
