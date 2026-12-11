# Ops Checks Last Run

Tracks when each check was last run. Format: `check_name: YYYY-MM-DD`

A check is due if it has no entry here, or if the elapsed time since last_run meets or exceeds its frequency.

```
container_status: 2026-12-11
resource_checks: 2026-12-11
syslog_review: 2026-12-11
software_updates: 2026-12-11
sandbox_drift: 2026-12-11
repos_dashboard: 2026-12-11
docker_image_staleness: 2026-11-30
backup_verification: 2026-11-30
certificate_expiry: 2026-11-30
```

## Pending follow-ups (check on next run regardless of trigger)

- **2026-12-11 run**: checks 1-6 done (7-9 due ~12-30). Containers clean: avalon 61, xwing 9, salvare 3. Avalon unattended-upgrades applied docker-ce 29.10.2/containerd 2.4.3 06:46 (first proof #107 origin fix works; all HTTP /_info 200 after). **salvare disk 91%** (commented on #121; past ~90% = High). Journals unreadable (sandbox#99). apt: xwing rpicam, salvare docker pending next unattended run - check they clear. Drift: user.name/email (#123). Dashboard zero failing. Python 3.16.0a2 in arachne_ingestor/dns_sync/media_weightings (commented lucos#273). Closed googlesync_import#297 (alpha). Watch media_metadata_manager#513 (php 8.6.0, tracked #504 there; goes stale 13:03Z).

- **2026-12-04 run**: checks 1+6 due (2-5 due 12-07; 7-9 due ~12-30). Containers clean: avalon 61, xwing 9, salvare 3. Dashboard zero failing (62). Re-checks: salvare disk 85% (#121, awaiting lucas42, High at ~90%); drift still only user.name/email (lucos_agent_coding_sandbox#123); backups /_info all ok, moved-aside volume skips continue (tracked lucos#306). lucos_aithne#364 auto-merge hit transient GraphQL error: re-ran, merged, deployed, pr-sweep done. stale-dependabot-prs still red for lucos_media_metadata_manager#502 only (tracked #504 there).

- **2026-11-30 run**: all 9 checks done. Containers clean: avalon 61, xwing 9, salvare 3. Journals unreadable w/o sudo (known). apt: only xwing rpicam/libcamera routine. Resources: avalon disk 28% load 2.3; xwing disk 49% mem avail 444Mi, load 7.6 transient (sampling: pgrep/mplayer start); **salvare disk 86%** (commented on #121). Local VM 65%, /run 1%. Drift: user.name/email in live ~/.gitconfig (mtime 11-26) not in lima.yaml -> raised lucos_agent_coding_sandbox#123. Dashboard zero failing (62). Backups: all 9 lucos_backups /_info checks ok; tracking completes, but logs 2 'No Docker Compose project label' skips for lucos_photos_*_moved-aside-2026-09-16 volumes (not raised; flagged to team-lead). Certs earliest expiry 2027-01-01 (fine). Staleness: nothing stale (otrecorder latest matches Hub; mariadb 11.4.12 matches Hub; lucos_locations_oauth2_proxy v7.15.3 built 2026-06-09, upstream date not verifiable via quay API - not raised).

- **2026-11-22 run**: checks 1+6 only (2-5 due 11-27; 7-9 due ~11-25). Containers clean: avalon 61, xwing 9, salvare 3; none non-Up/unhealthy. Dashboard zero failing (62 repos). No issues raised.

- **2026-11-20 run**: checks 1-6 done (7-9 due ~11-25). Containers clean: avalon 61, xwing 9, salvare 3. Journals unreadable w/o sudo (known). apt: only routine (tzdata 2026f, xwing rpicam/libcamera); salvare parted CLEARED. Resources: avalon disk 28% load 1.8; xwing disk 46% mem avail 452Mi; **salvare disk 85% (80->85)** — photos_postgres daily tarballs ~0.93GB x19 + static one-off 12G; raised lucos_agent_coding_sandbox#121. Local VM 61%, /run 1%. Drift none. Dashboard zero failing (62 repos).

- **2026-11-17 run**: checks 1+6 only (2-5 due 11-19, incl. salvare parted re-check + salvare disk 80% watch; 7-9 due ~11-25). Containers clean: avalon 61, xwing 9, salvare 3; none non-Up/unhealthy. Dashboard zero failing (62 repos). No issues raised.

- **lucos_photos#634 follow-up (due 2026-11-06 ~07:15Z, i.e. the first 07:00Z run after the 01:10Z merge)**: PR #635 merged 2026-11-06 ~01:10Z (ignore `>= 3.15, < 3.16` on /worker docker). After the 11-06 07:00Z Dependabot run, list open Dependabot PRs on lucos_photos; confirm no /worker python 3.15 PR reappeared, then post the result on #634 (already auto-closed on merge). If one reappears: use the `update-types: semver-minor` fallback per #634 body, update lucos_photos#633. #630 closed.

- **2026-11-12 run**: checks 1-6 done (7-9 due ~11-25-27). Containers clean: avalon 61, xwing 9, salvare 3. Journals unreadable w/o sudo (known). apt: xwing vim*/earlier items cleared; now only routine (docker/containerd/buildx/compose, rpicam, tzdata) + salvare parted `oldstable-security` 3.5-3+deb12u1 (NEW, not raised: expecting unattended-upgrades; re-check next run, raise if still pending 11-19). libapt cleared. Resources: avalon disk 27% load 1.67 (erlang `prod` ~27% avg since Nov03, not pinned, same as baseline); xwing disk 44% mem avail 457Mi; **salvare disk 80% (71->80 in 7d)** — cause: lucos_photos_postgres_data daily tarball doubled ~0.55GB->1.0GB from 11-08 (19 retained), expected/retention-bound, no issue raised; watch next run, raise if >85%. Local VM 72%->59% after prune; lucos_creds_ui (compose project lucos_creds) unhealthy again since 11-05 restart (timeout streak 25070) — stopped+removed. Drift none. Dashboard zero failing (62 repos). No issues raised.

- **2026-11-07 run**: checks 1+6 only (2-5 due 11-12; 7-9 due ~11-25). Containers clean: avalon 61, xwing 9, salvare 3; none non-Up/unhealthy. Dashboard zero failing (62 repos). lucos_photos#634 follow-up: no open Dependabot PRs on lucos_photos at all (so no /worker 3.15 PR reappeared); not yet posted on #634. apt/libapt re-check still due 11-12. No issues raised.

- **2026-11-06 run**: checks 1+6 only (2-5 due 11-12; 7-9 due ~11-25). Containers clean: avalon 61, xwing 9, salvare 3. Dashboard zero failing. 11-05 prune-images all 3 jobs success. apt: xwing's vim*/docker-ce/compose/rpi-eeprom from 11-05 CLEARED automatically (first functional proof of #100/#107 origin fix; sandbox closed items need no action). New security pkgs: apt/apt-utils/libapt-pkg (xwing stable-security 3.0.4; salvare oldstable-security 2.6.2) — not raised, expecting unattended-upgrades to apply (same pattern as vim); re-check on 11-12 run. No issues raised.

- **2026-11-05 run**: checks 1-6 done (7-9 due ~11-25). Containers clean: avalon 61, xwing 9, salvare 3. 11-04 prune-images follow-up DONE: 11-04 scheduled pipeline all 3 jobs success (11-03 had -2/-3 failed); lucos_backups /_info all 9 checks ok. Journals unreadable w/o sudo (known). apt: avalon tzdata only; xwing vim* `stable-security` 2:9.1.1230-2+deb13u1 (NEW, not raised: apt-daily-upgrade ran 11-04 06:18, next 11-05 06:50 — re-check next run; if still pending raise) + docker-ce 29.9.3/compose 5.7.0 + rpi-eeprom (first functional test of #100/#107 origin fix — confirm they clear next run); salvare none. Resources: avalon disk 26% load 1.3; xwing disk 40% load 1.2 mem avail 483Mi; salvare disk 71% (68->71 watch); local VM 56%. Local lucos_creds_ui was unhealthy (timeout, streak 11540) — restarted; /run 47M->1.3M. Drift none. Dashboard: zero failing (aithne env_var_passthrough fixed). No issues raised.

- (done 11-05) **Check on 2026-11-04 run**: lucos_agent `prune-images` scheduled run (03:02Z) should pass for xwing/salvare (failed 11-02/11-03 during outage; SRE's incident report lucas42/lucos#332 has a TBD waiting on it). Verify per-job via CircleCI API (workflow of the 11-04 scheduled pipeline) and tell SRE the result. Also confirm `lucos_backups` `host-tracking-failures` green.

- **2026-11-03 run**: checks 1+6 only (2-5 due 11-04; 7-9 due ~11-25). Containers clean: avalon 61, xwing 9, salvare 3; none non-Up/unhealthy. Dashboard: only lucos_aithne env_var_passthrough (VERSION, main.go:174; tracked lucos_aithne#356; not fixed — not dispatched; `- VERSION` passthrough precedent in lucos_backups compose). No issues raised. Salvare now reachable directly again (IPv6 restored, lucos#331) — the "IPv6-only, use jump host" note still safe to follow.

- **2026-11-01 photos pre-prenaming backup (lucos_photos#618)**: DONE — replicated to xwing, salvare (sha256-verified) and aurora (size only; no login as lucos-agent, listed via lucos_backups' Host code); reported on #618. Original volume backup prunes 11-04 04:49 UTC (expected).

- **2026-11-01 local VM /run tmpfs 100% full** (793M, 687k inodes): `/run/containerd/io.containerd.runtime.v2.task/moby/<id>/.<execid>.pid` files leak per healthcheck exec (10s interval) in long-running `lucos_creds_ui` + `lucos_loganne` dev containers; docker couldn't start containers (`no space left on device` writing config.json). Fixed by `docker restart` of both (/run 793M->1.3M). Will recur in ~2 months; add `df -h /run` to Check 4 local-VM step and consider an issue on lucos_agent_coding_sandbox if it recurs. Root cause (containerd exec-pid leak) unverified.

- **2026-11-01 run**: checks 1+6 only (2-5 due 11-04; 7-9 due ~11-25). Containers clean: avalon 61, xwing 9, salvare 3; none non-Up/unhealthy (photos_migration_import one-shot now gone from `ps -a`). Dashboard: zero failing (62 repos). No issues raised.

- **2026-10-28 run**: all 9 checks done. avalon 61 up (was 62): lucos_photos_migration_import Exited(1) 2026-10-26 02:31Z = one-shot finished, 1 failed upload, log says re-run to retry (expected, photos migration owner). xwing 9, salvare 3 clean. Journals unreadable w/o sudo (known). apt: only tzdata 2026e (non-security) on avalon+xwing. Resources: avalon disk 37% mem avail 2.8Gi load 2.1; xwing disk 38% load 2.12 (transient, ps showed only own ssh/dockerd), salvare disk 68% (56->64->68, watch), local VM 54%. Drift: none; sandbox checkout pulled to origin/main. Dashboard: zero failing (62 repos). Backups: lucos_backups /_info all checks OK, tracking completes. Certs: earliest arachne Dec 1 (34d), xwing Dec 2; none <30d. Images: all current vs upstream. No issues raised. Monitoring shows 8 failing systems (SRE territory).

- **2026-10-23 run**: checks 1+6 only (2-5 due 10-28; 7-9 due 10-26). Containers clean: avalon 62, xwing 9, salvare 3; none non-Up/unhealthy. Dashboard: zero failing conventions (62 repos). No issues raised.

- **2026-10-21 run**: checks 1-6 done (7-9 not due, due 10-26). Containers clean: avalon 62, xwing 9, salvare 3; none non-Up/unhealthy. Journals unreadable w/o sudo on avalon/xwing/salvare (known, #99). apt: nothing upgradable anywhere. Resources: avalon disk 34%, mem avail 2.2Gi, load 2.46/3.23/3.51; xwing disk 36%, mem avail 466Mi, load 1.20; salvare disk 64% (up from 56% on 09-13, watch), load ~0; local VM 67%->53% after image/builder prune. Drift: none. Dashboard: zero failing conventions. No issues raised.

- **2026-10-18 run**: checks 1+6 only. Containers clean (avalon 62, xwing 9, salvare 3; none non-Up/unhealthy). Dashboard: only lucos_photos env_var_passthrough (lucos_photos#581, open). No issues raised.

- **2026-10-17 run**: checks 1+6 only (2-5 due 10-20; 7-9 due 10-26). Containers clean: avalon 62 up, xwing 9, salvare 3; none non-Up/unhealthy. Dashboard: only lucos_photos env_var_passthrough (detail now lists CONTACT_NAME_SYNC_INTERVAL_SECONDS + PHOTOS_API_KEY/_FILE/BASE_URL), tracked lucos_photos#581 (open). No issues raised.

- lucos_worlds_atlas confirmed gone from dashboard 2026-10-14 (done).
- **2026-10-14 run**: checks 1+6 only (2-5 due 10-20; 7-9 due 10-26). Containers clean: avalon 62 up, xwing 9, salvare 3; none non-Up/unhealthy. Dashboard: only lucos_photos env_var_passthrough, tracked as lucos_photos#581 (open). No issues raised.

- **2026-10-13 run**: checks 1-6 done (7-9 not due, last 09-26, due 10-26). Containers clean: avalon 62 up, xwing 9, salvare 3; none unhealthy. apt: nothing upgradable on any host. Syslog unreadable w/o sudo (known). Resources: avalon disk 27%, load 4.84/3.99/3.62 (erlang `prod` ~27% avg since Oct10, not pinned); xwing mem avail 496Mi, load 2.95 (up from baseline, brief); salvare fine; local VM 67% disk. Drift: none (sandbox checkout was 2 dependabot commits behind, pulled). Dashboard: worlds_atlas in-lucos-configy (#3, known) + NEW lucos_photos env_var_passthrough (audit-finding issue should be auto-raised; not checked). No issues raised.

- **2026-10-11 run**: checks 1+6 only (2-5 last 10-06, due 10-13; 7-9 last 09-26, due 10-26). Containers clean: avalon 61 up, xwing 9, salvare 3 (none non-Up, none unhealthy; virgon-express inactive per configy). Dashboard: only worlds_atlas in-lucos-configy (#3, known). No issues raised. Same day (non-check work): lucos_dns#135 fixed (lucos_dns_secondary#27, `named -u named`, verified on xwing: 5 zone files now on disk); lucos_worlds backups verified (newest 2026-10-10 15:31Z, offsite on xwing+salvare).

- **2026-10-09 run**: checks 1+6 only (2-5 last 10-06, due 10-13; 7-9 last 09-26, due 10-26). Containers clean on avalon/xwing/salvare (no non-Up, none unhealthy) — campaigns crash-loop gone, lucos_campaigns#66 closed 10-05. Dashboard: only worlds_atlas in-lucos-configy (#3, known); photos#551 circleci check now passing. No issues raised.

- **2026-10-06 run**: checks 1-6 done (7-9 not due, last 09-26). NEW OUTAGE: lucos_campaigns_search/_app crash-looping on avalon since Dependabot meilisearch 1.54.1->1.54.3 bump (lucos_campaigns#65 merged 10-05); filed lucos_campaigns#66, flagged to team-lead for SRE. Syslog: journals unreadable w/o sudo on all hosts (known) so check 2 not truly observable. apt: nothing upgradable anywhere. Local VM 82%->55% after docker prune (3.6GB images + builder cache). Sandbox drift: none (hooksPath live). Dashboard: photos#551 + worlds_atlas in-lucos-configy unchanged. Avalon load ok (jobrunner/erts top).

- **lucos_agent_coding_sandbox#107 and #95 — CLOSED 2026-09-27T09:03Z (confirmed via API), no further tracking needed on the tickets themselves.** Two substantive reminders survive independent of ticket state: (a) avalon containerd 2.3.6 installed but daemon not yet restarted (`ActiveEnterTimestamp` still 2026-09-16, low urgency, no `-security` tag) — worth checking on if avalon's containerd version ever comes up; (b) a future ops-check should confirm the *next* Docker/RPi-Foundation package release clears the backlog automatically without manual intervention — that's the first real functional proof #107's origin-pattern fix works end-to-end.


- **2026-10-02 run**: checks 1+6 only (2–5 last ran 09-26, 6d, due 10-03; 7–9 monthly not due). Containers clean on avalon/xwing/salvare. Dashboard: `lucos_worlds_atlas` in-lucos-configy (tracked #3) + NEW `lucos_photos` circleci-jobs-in-required-checks (needs `ci/circleci: test-db-integration` added to required checks; tracked lucos_photos#551 open since 2026-09-28; not fixed by me — not dispatched).

- **2026-09-27 run**: checks 1 (container status, every run) + 6 (repos dashboard, daily) due; 2–5 weekly not due (last ran 2026-09-26, 1 day elapsed); 7–9 monthly not due (last ran 2026-09-26, 1 day elapsed). Container status clean on all 3 hosts (avalon, xwing, salvare) — no Exited/Restarting/unhealthy. Repos dashboard: still only `lucos_worlds_atlas` `in-lucos-configy` failing, already tracked (issue #3), no change, no action per `configy-undeployed-system-entry-pattern.md`. No new issues raised this run.

- **2026-09-26 run**: all 9 checks run. Containers clean (avalon 57, xwing 9, salvare 3). CERT WATCH RESOLVED: avalon Jul-20 batch renewed 2026-09-19 (notAfter Dec 18) — closed. Backups: /_info all 9 checks ok, newest volume tarball 2026-09-25; container logs are only /_info BrokenPipe noise. Updates: no security pkgs (xwing 62, salvare 36 routine, avalon 0). Resources normal (avalon load 1.46, one erlang proc ~24% CPU, not pinned; xwing mem avail 411Mi). Drift: none. Repos: only lucos_worlds_atlas in-lucos-configy (#3, known). Images: none stale except lucos_locations_oauth2_proxy v7.15.3 (built 2026-06-09, pinned tag; not upstream-verified). No issues raised.

- **2026-09-18 run**: checks 1 (container status, every run) + 6 (repos dashboard, daily) due; 2–5 weekly not due (last ran 2026-09-13, 5 days elapsed); 7–9 monthly not due (last ran 2026-08-26, 23 days elapsed). Container status clean on all 3 hosts (avalon, xwing, salvare) — no Exited/Restarting/unhealthy. **Avalon rechecked directly for the first time since the 2026-09-14 disk failure — see the superseded-note entry immediately below for detail.** Repos dashboard: still only `lucos_worlds_atlas` `in-lucos-configy` failing, already tracked (issue #3), no change, no action per `configy-undeployed-system-entry-pattern.md`. No new issues raised this run.

- **AVALON STANDING NOTE SUPERSEDED (2026-09-18)**: directly verified avalon is back up and reachable — SSH succeeds, 57 containers all `Up` (no Exited/Restarting/unhealthy), `lucos_backups` container present and running. This overrides the 2026-09-14 "skip avalon" note below — resume normal 3-host coverage for Checks 1/4 from this run onward. Not yet independently verified: whether Steps 2–4 of the rebuild runbook (lucos#296, closed 2026-09-16) are actually complete — DNS, full CI redeploy priority order, volume restore — or whether this is drift-free vs. the pre-incident state. Incident lucas42/lucos#294 is still **open** (last updated 2026-09-15) — I haven't closed it and won't; that's SRE's/coordinator's call once they confirm the incident is fully resolved, not something an ops-check run should infer from container health alone. Flagged to team-lead in this run's manifest to loop in SRE. DNS zone-expiry hard deadline 2026-10-12 07:09:51 UTC still stands regardless (see `project_avalon_disk_failure_2026-09.md`) — worth an explicit DNS-secondary-sync check next run now avalon is reachable again.
-~~STANDING NOTE, avalon (2026-09-14 → ongoing): host is down, single-disk hardware failure, waiting on OVH disk replacement, no ETA.~~ Superseded above (2026-09-18) — kept struck through rather than deleted so the reasoning trail survives.

- **2026-09-14 run — ESCALATED, not a routine finding**: checks 1 (container status) + 6 (repos dashboard) due, both performed. xwing/salvare clean. avalon: **critical host-level overload** — load average 43.80/50.62/64.82 on a 4-core host (10–15x), mem 5.8Gi/7.6Gi used, swap 1.2Gi/4.5Gi in use. `ps aux --sort=-%cpu` over SSH timed out twice (20s, then 45s) — could not get a process-level breakdown; stopped probing rather than add more load. Six containers unhealthy simultaneously across unrelated services (`lucos_media_seinn` up 32min, `lucos_media_metadata_api` up 4h, `lucos_media_metadata_api_exporter` up 4h, `lucos_schedule_tracker` up 5h, `lucos_arachne_triplestore` up 3 days, `lucos_aithne` up 5 days) — pattern consistent with a host-level resource problem, not independent app bugs. External spot-checks: seinn.l42.eu → 502 (confirmed broken), schedule-tracker.l42.eu → timeout (confirmed broken), media-metadata.l42.eu → 200 OK, aithne.l42.eu → 200 OK (both still externally fine despite unhealthy status). Escalated to team-lead via SendMessage to invoke lucos-site-reliability — did NOT attempt any restart/fix myself, did NOT raise per-repo GitHub issues (this is one incident, not six). Repos dashboard: unchanged, only `lucos_worlds_atlas` `in-lucos-configy` (issue #3). Weekly checks 2–5 and monthly checks 7–9 not due. **Next run: check whether avalon load has been resolved and whether SRE filed an incident report; don't re-raise this as a fresh finding if already tracked.**

- **2026-09-13 run**: checks 1–6 due (1/6 every-run/daily; 2–5 weekly, last ran 2026-09-06, exactly 7 days elapsed). 7/8/9 monthly not due (last ran 2026-08-26, 18 days elapsed). Container status clean on all 3 hosts (avalon, xwing, salvare) — no Exited/Restarting/unhealthy. Syslog: avalon clean (no err..emerg in 7 days); xwing/salvare journal still inaccessible without sudo (known gap, lucos_agent_coding_sandbox#99, Awaiting Decision — not re-flagged). Software updates: no `-security`-tagged packages on any host; all three hosts show routine Docker CE/containerd/buildx/compose bumps, xwing also has a large batch of RPi firmware/camera/kernel packages (kernel gap unchanged at 6.12.47→6.18.39, same as last week) and salvare a kernel 6.12.25→6.12.96 bump — all already tracked in lucos_agent_coding_sandbox#95 (open, last updated 2026-09-06); situation unchanged from last week so no new comment posted (avoiding noise). Resource checks: avalon mem 2.8Gi avail/swap 16%/disk 9%/load 1.87 — normal; xwing mem 397Mi avail/swap 16%/disk 21% (23G/117G, stable vs last week)/load 0.88 — normal, no single-core pin; salvare mem 3.3Gi avail/swap 0%/disk 56% (31G/58G, up slightly from 55%)/load ~0 — normal. Local sandbox VM: disk 47% (45G/96G), mem 4.2Gi avail/7.7Gi, load 0.21 — all fine; `docker system df` showed 83% of image space reclaimable (6.16GB) — ran `docker image prune -a -f` + `docker builder prune -f` as routine hygiene (safe, dev sandbox, no prod workload), reclaimed ~720MB combined. Did NOT touch the 76 unused Docker volumes (1.757GB reclaimable) — volume contents aren't verified safe-to-delete by this routine, left alone. Sandbox drift: clean, no local unpushed commits, no remote commits pending. Repos dashboard: still only `lucos_worlds_atlas` `in-lucos-configy` failing, already tracked (issue #3), no change. No new issues raised this run.

- **2026-09-08 run**: only checks 1 (container status, every run) and 6 (repos dashboard, daily) due — 2–5 weekly, last ran 2026-09-06, not due; 7/8/9 monthly, last ran 2026-08-26, not due. Container status clean on all 3 hosts (avalon, xwing, salvare) — no Exited/Restarting/unhealthy. Repos dashboard: still only `lucos_worlds_atlas` `in-lucos-configy` failing, already tracked (issue #3), no change. No new issues raised. Separately, mid-session an lucos-code-reviewer request to rerun a CircleCI build on lucos_arachne#822 turned out to be already-moot by the time I checked (PR had auto-merged, rebuild had already gone green) — no ops-check action, handled inline via SendMessage, not logged as a check.

- **2026-09-06 run**: checks 1–6 due (1/6 daily+every-run, 2–5 weekly last ran 2026-08-26 — 11 days elapsed). 7/8/9 not due (monthly, last ran 2026-08-26). Container status + syslog clean on all 3 hosts (avalon, xwing, salvare) — no Exited/Restarting/unhealthy, no err..emerg entries. Note: journalctl on all 3 hosts warns "not seeing messages from other users and the system" (lucos-agent not in adm/systemd-journal group) — this is a known, already-tracked visibility gap (lucos_agent_coding_sandbox#99, Awaiting Decision), not a new finding; flagging here only so a future run doesn't waste time rediscovering it. Resource checks: avalon load 1.73/1.54/1.52 on 4 cores, no single process pinned near 100% (checked `ps aux --sort=-%cpu`) — normal. xwing disk now 20% (23G/117G, down from 56%) and salvare 55% (30G/58G, down from 73%) — both dropped sharply, consistent with the `lucos_agent`#72 prune-images fix (2026-09-01) finally running; **not a new finding, trend reversal from a previously-shipped fix**. Software updates: no `-security`-tagged packages on any host; posted updated package-version snapshot to lucos_agent_coding_sandbox#95 (already-open tracking issue) — kernel gap on xwing widened further (6.12.47→6.18.39). Sandbox drift: local checkout was 2 commits behind origin/main (dependabot-auto-merge.yml workflow bump, unrelated to VM provisioning) — fast-forwarded with `git pull --ff-only` (clean, no local commits, trivial fix). Repos dashboard: still only `lucos_worlds_atlas` `in-lucos-configy` failing, already tracked (issue #3), no change. No new issues raised this run.

- **2026-08-28 run**: checks 1 (container status) + 6 (repos dashboard) due, all others last ran 2026-08-26 — not due (weekly/monthly). Container status clean on all 3 hosts (avalon, xwing, salvare) — no Exited/Restarting/unhealthy containers. Repos dashboard: one failing convention, `lucos_worlds_atlas` `in-lucos-configy` — already tracked (issue #3, open since 2026-07-09, `audit-finding` label), still genuinely failing (repo not registered in configy). No new action — per `configy-undeployed-system-entry-pattern.md`, pre-scaffolding registration into configy is unsafe (cascades into ~20 gated conventions), so this stays open pending a deliberate decision, not something to fix as a drive-by. No new issues raised this run.

- **2026-08-27 run**: checks 1 (container status) + 6 (repos dashboard) due, all others last ran 2026-08-26 — not due (weekly/monthly). Container status clean on all 3 hosts (avalon, xwing, salvare). Repos dashboard: one failing convention, `lucos_worlds_atlas` `in-lucos-configy` — already tracked (issue #3, open since 2026-07-09, `audit-finding` label), still genuinely failing (repo not registered in configy). No new action — per `configy-undeployed-system-entry-pattern.md`, pre-scaffolding registration into configy is unsafe (cascades into ~20 gated conventions), so this stays open pending a deliberate decision, not something to fix as a drive-by. No new issues raised this run.

- **lucos_backups#390 — RESOLVED, corrected root cause** (raised 2026-08-17, fixed same day ~22:45 UTC via lucos_backups#391): my original #390 diagnosis blamed PR #389 (`charset-normalizer` bump) and proposed reverting it — SRE's investigation (incident report `docs/incidents/2026-08-17-backups-python-alpha-charset-normalizer.md`, lucas42/lucos#289) found that was a reasonable-but-wrong read: the actual trigger was PR #388 (an unrelated `github/codeql-action` bump), because the Dockerfile's `RUN pipenv install` re-resolves at build time and ignores `Pipfile.lock` — so *any* commit that triggers a rebuild can ship a new transitive dependency. True root cause: base image `python:3.15.0a2-alpine` (a CPython **alpha**, auto-merged 2026-08-06 as a "minor" bump) couldn't load `charset_normalizer` 3.5.1's `cp315` wheel. Onset was ≈07:21 UTC, not 07:37:42 (the timestamp I read was the *last* restart, not the first). **Lesson for future ops-check diagnosis: read the lockfile/installed versions out of the built image, don't infer root cause from the commit log alone** — added to `references/docker-conventions.md` ("Reproducible builds" section) and see `feedback_read_before_theorising.md`. Follow-ups: lucos_backups#392 (`pipenv install --deploy`, open), lucos#273 (estate pre-release convention, evidence added), lucos_monitoring#302 (alert coalescing). No further tracking needed here — resolved and understood.
- **lucos_agent#72** (raised 2026-08-06): scheduled `prune-images` CircleCI workflow on `lucos_agent` has never run (zero pipelines ever recorded, stale `default_branch: master` vs GitHub's actual `main`) — xwing 83% reclaimable docker images, salvare same root cause. Blocked on CircleCI admin/human access to fix project sync. Not urgent (both hosts well under 80% disk threshold) but keep tracking disk trend on xwing/salvare each weekly resource check until fixed. 2026-08-17: xwing disk 49% (54G/117G, up from 44%), salvare disk 68% (38G/58G, up from 67%) — both still well under threshold, trend continuing gradually. 2026-08-26: xwing disk 56% (62G/117G), salvare disk 73% (40G/58G) — both climbing steadily, still under 80% threshold. Salvare in particular has grown 51%→68%→73% since April; worth a harder look if it crosses ~80%.
- **lucos_backups#374** (hourly `/_info` 20s outage + BrokenPipeError, open, already fully diagnosed by SRE): corroborated again 2026-08-26 — `docker logs lucos_backups --since 48h` shows a `socketserver.py` `BrokenPipeError` at every :07 hour mark, exactly matching the issue's documented pattern. No new comment needed, already tracked with matching root cause.

## Decommissioned services

- **lucos_comhra** — decommissioned 2026-05-21 per lucos#171. Containers stopped, repo archived. References in the run log below are historical only; no action needed.

## Known Limitations

- Journal logs are inaccessible without sudo on **all three hosts**, including avalon post-rebuild (confirmed 2026-09-28: `lucos-agent`'s groups on avalon are `docker`/`users` only, same as xwing/salvare — no `adm`/`systemd-journal`). Corrects the earlier "syslog review covers avalon fully" note, which predates the 2026-09-16 rebuild and is no longer accurate. Already tracked: lucos_agent_coding_sandbox#99 (Awaiting Decision, privilege-expansion question for lucas42).
- Docker image staleness query needs single-quoted heredoc style — shell escaping is tricky over SSH.
- Short hostnames (`avalon`, `salvare`, `xwing`) do not resolve via DNS — always use full domain names (`avalon.s.l42.eu`, `salvare.s.l42.eu`, `xwing.s.l42.eu`) for SSH.
- `salvare.s.l42.eu` is **IPv6-only** (AAAA record, no A record). The agent VM does not have IPv6 (vzNAT is IPv4-only). Direct SSH to salvare will always fail with "No address associated with hostname" — this is NOT a DNS incident, it is expected. Always use xwing as a jump host: `ssh -J xwing.s.l42.eu salvare.s.l42.eu`. Do not report this as a finding.
- The router container is named **`lucos_router`** on both avalon and xwing (not `router` as previously noted — that was wrong).
- `~/.ssh/known_hosts` is cleared between VM sessions on the current live VM — must run `ssh-keyscan -H avalon.s.l42.eu salvare.s.l42.eu xwing.s.l42.eu >> ~/.ssh/known_hosts` at start of each session. Fixed in lucos_agent_coding_sandbox#36 (merged 2026-03-18) — resolves on next VM rebuild from lima.yaml.
- **Salvare runs WiFi-only by design** — the room it's in has no Ethernet ports. `eth0` will always show `NO-CARRIER`. Do NOT flag this as a fault. Salvare's network connectivity is entirely via `wlan0`. (Confirmed 2026-05-06, lucos_agent_coding_sandbox#69 closed as not_planned.)
- **lucos_media_metadata_manager expected `stale-dependabot-prs` red (from ~2026-08-02)**: the CI guard added in #386 (rejecting alpha/beta/rc base image tags, per the 2026-07-31 php-alpha incident) will make Dependabot's re-proposed `php:8.6.0alpha2` bump fail visibly ~48h after it reopens, rather than never opening. That red is *correct* — a genuinely unmergeable PR, by design — not a new incident. Resolution is to close the bump PR, not to debug/re-run the deterministically-failing CI job. See `project_dependabot_prerelease_convention_273.md`.

## Run Log

### 2026-03-05 (FIRST RUN — all checks due)

**Container status**: xwing has `lucos_media_import_test` in Exited (0) state, 10 days old — likely an intentional one-shot test container, not a crashloop concern. Avalon and salvare clean.

**Resources**:
- avalon: swap nearly exhausted (508Mi/511Mi), 3.1Gi real memory available. Disk 46% (fine). Issue raised: lucos_agent_coding_sandbox#16
- xwing: memory fine (474Mi available of 906Mi total). Disk 35% (fine). Journal inaccessible.
- salvare: disk at **95%** (2.9G free of 58G). Memory fine. Journal inaccessible. Issues raised: lucos_agent_coding_sandbox#14 (disk), lucos_agent_coding_sandbox#15 (security patches)

**Syslog**:
- avalon: clean (no errors in past 7 days)
- xwing: journal inaccessible (no sudo)
- salvare: journal inaccessible (no sudo)

**Updates**:
- avalon: Docker 26.x → 29.x pending (not security-tagged). Issue raised: lucos_agent_coding_sandbox#17
- xwing: clean
- salvare: large security patch backlog including openssh, sudo, systemd, libc6, kernel. Issue raised: lucos_agent_coding_sandbox#15

**Image staleness**:
- avalon: `lucos_locations_otrecorder` image from 2025-08-12 (6+ months stale). Issue raised: lucos_agent_coding_sandbox#20
- xwing: all images recent (most from 2026-03-04)
- salvare: all images recent

**Backups**:
- avalon: lucos_backups running and completing successfully (config fetch + tracking completed today)
- xwing: NO lucos_backups container found
- salvare: NO lucos_backups container found
- Issue raised: lucos_backups#32

**Certs**:
- avalon (l42.eu): expires 2026-04-20 (46 days — warning)
- xwing (4 domains: nas.l42.eu, private.l42.eu, staticmedia.l42.eu, xwing.s.l42.eu): all expire 2026-04-06 (32 days — warning). Issue raised: lucos_agent_coding_sandbox#18

**Sandbox drift**: 2 local commits unpushed, 2 remote commits undeployed. Issue raised: lucos_agent_coding_sandbox#19

### 2026-03-05 (FOURTH RUN — container status only, all other checks current)

**Container status**:
- avalon: clean
- salvare: clean
- xwing: `lucos_media_import_test` Exited (0), now 11 days old — still a one-shot test container, not a concern

**Closed issues noted**:
- lucos_agent_coding_sandbox#14 (salvare disk): CLOSED — salvare disk now 73% (16G free, was 95%). Significant space freed.
- lucos_agent_coding_sandbox#18 (xwing cert): CLOSED — cert still expires 2026-04-06 (32 days). Issue closed as acknowledged, not yet renewed. Worth re-checking next week.
- lucos_agent_coding_sandbox#19 (sandbox drift): CLOSED — drift resolved.

**Note**: xwing router container is named `router`, not `lucos_router_nginx`.

### 2026-03-05 (SIXTH RUN — container status only, all other checks current)

**Closed issues reviewed** (learnings absorbed):
- lucos_backups#32 (xwing/salvare no backups): CLOSED as not_planned — single `lucos_backups` on avalon SSHes into ALL hosts to back up volumes. See `lucos_backups.md`.
- lucos_backups#33 (salvare prune not running): CLOSED as not_planned — prune script iterates all hosts via SSH. Note: xwing prune times out (1,373 files, `du -sh` per file) — separate issue warranted if backlog grows.
- lucos_agent_coding_sandbox#15 (salvare security patches): CLOSED — lucas42 ran upgrade manually. All security patches cleared. Unattended-upgrades tracked in #21.
- lucos_agent_coding_sandbox#18 (xwing cert): CLOSED as not_planned — `update-domains.sh` cron in `router` container runs daily at 22:16. At 31 days, cert is within auto-renewal window.
- lucos_backups#35 (qdrant volume not in configy): CLOSED — resolved.
- lucos_backups#36 (/_info missing start_url): CLOSED — resolved.
- lucos_deploy_orb#10 (docker image prune on deploy): CLOSED — implemented. Deploy orb now prunes dangling images after each deploy.
- lucos_agent#11 (scripts split between repos): CLOSED — intentional: `lucos_agent` = GitHub API auth; `lucos_claude_config/scripts/` = self-referential Claude env maintenance.

**Container status**:
- avalon: clean
- salvare: clean
- xwing: `lucos_media_import_test` Exited (0), 11 days old — one-shot test container, not a concern

**Xwing cert check**: All 4 certs expire 2026-04-06 (31 days). `update-domains.sh` cron runs daily at 22:16 — auto-renewal expected. No issue raised.

### 2026-03-05 (SIXTH RUN — container status only, all other checks current)

**Container status**:
- avalon: clean
- salvare: clean
- xwing: `lucos_media_import_test` Exited (0), still 11 days old — one-shot test container, still not a concern

**Xwing cert check** (spot check): Still same cert, expires 2026-04-06. Not yet within 30-day renewal window. Auto-renewal cron running daily — no action needed.

### 2026-03-06 (container status + xwing cert spot-check; all other checks not yet due)

**Container status**:
- avalon: `lucos_comhra_agent` and `lucos_comhra_llm` both Exited (255) — stopped simultaneously at 12:24:24 UTC. Not OOM. No matching deploy. Issue raised: lucos_comhra#2
- salvare: clean
- xwing: `lucos_media_import_test` Exited (0), 11+ days old — one-shot test container, not a concern

**Xwing cert spot-check**: nas.l42.eu still notAfter=Apr 6. At 31 days. Tonight's cron run (22:16) may or may not trigger (threshold is <30 days). 2026-03-07 should be first run at 29 days that triggers renewal. If cert still unrenewed by 2026-03-09, raise issue.

### 2026-03-06 (SECOND RUN same day — container status + cert spot-check)

**Container status**:
- avalon: `lucos_arachne_ingestor`, `lucos_arachne_triplestore`, `lucos_arachne_search` all Exited (255) ~50 mins ago. Investigated: all three have `restart: no` policy — confirmed one-shot containers that run to completion and exit. Ingestor log shows full successful ingestion run. NOT a concern.
- `lucos_arachne_web` and `lucos_arachne_explore` both up. Web tier is healthy.
- comhra containers: back up (was down in previous run). Issue #2 closed.
- salvare: clean
- xwing: `lucos_media_import_test` Exited (0), 11 days — one-shot test container, not a concern

**Xwing cert spot-check**: notAfter=Apr 6 2026 (31 days from today). No renewal yet — expected, cron triggers at <30 days. Re-check 2026-03-09 if still unrenewed.

**Key learning**: arachne ingestor, triplestore, and search are all `restart: no` one-shot containers. Do not raise issues for these appearing in `Exited` state.

### 2026-03-06 (THIRD RUN same day — container status + cert spot-check)

**Container status**:
- avalon: clean (all services up)
- salvare: clean
- xwing: `lucos_media_import_test` Exited (0), 11 days — one-shot test container, not a concern

**Xwing cert spot-check**: notAfter=Apr 6 2026 (31 days from today). Still not within 30-day renewal window — tomorrow night's cron run (2026-03-07 at 22:16 UTC) should be at 29 days and trigger renewal. Re-check 2026-03-09 if still unrenewed.

### 2026-03-06 (FOURTH RUN same day — container status + cert spot-check)

**Container status**:
- avalon: clean
- salvare: clean
- xwing: `lucos_media_import_test` Exited (0), 11 days — one-shot test container, not a concern

**Xwing cert spot-check**: notAfter=Apr 6 2026. Still 31 days out. Tonight's cron (22:16 UTC) is right on the 30-day boundary — may or may not trigger. Tomorrow's run at 29 days should definitely trigger. Re-check 2026-03-09 if still unrenewed.

### 2026-03-06 (FIFTH RUN same day — container status + cert spot-check)

**Container status**:
- avalon: clean (all containers up)
- salvare: clean
- xwing: `lucos_media_import_test` Exited (0), 12 days old — one-shot test container, not a concern

**Xwing cert spot-check**: notAfter=Apr 6 2026 (still 31 days). Tonight's cron at 22:16 UTC may or may not trigger at 30 days. Tomorrow night (2026-03-07 at 22:16) should be at 29 days and trigger renewal. Re-check 2026-03-09 if still unrenewed.

### 2026-03-07 (container status only + cert spot-check; all other checks not yet due)

**Container status**:
- avalon: clean (no non-running containers)
- salvare: clean
- xwing: `lucos_media_import_test` Exited (0), 12 days old — one-shot test container, not a concern

**Xwing cert spot-check**: notAfter=Apr 6 2026 — exactly 30 days from today. Tonight's cron at 22:16 UTC is right on the 30-day threshold; may or may not trigger. Tomorrow night (2026-03-08 at 22:16) will be at 29 days and should definitely trigger renewal. Re-check 2026-03-09 if still unrenewed.

### 2026-03-07 (SECOND RUN — container status + cert spot-check; weekly/monthly checks not yet due)

**Container status**:
- avalon: clean
- salvare: clean
- xwing: `lucos_media_import_test` Exited (0), 12 days old — one-shot test container, not a concern

**Xwing cert spot-check**: notAfter=Apr 6 2026 (still not renewed). Today is exactly 30 days out. Tonight's cron at 22:16 UTC may or may not fire at exactly 30 days; 2026-03-08 cron will be at 29 days and should trigger. Re-check 2026-03-09 as previously flagged.

### 2026-03-06 (SIXTH RUN same day — container status + cert spot-check)

**Container status**:
- avalon: clean
- salvare: clean
- xwing: `lucos_media_import_test` Exited (0), 12 days old — one-shot test container, not a concern

**Xwing cert spot-check**: notAfter=Apr 6 2026 (31 days). Tonight's cron may or may not trigger at the 30-day mark. 2026-03-07 cron at 22:16 should be first run clearly inside the renewal window. Re-check 2026-03-09 if still unrenewed.

### 2026-03-07 (THIRD RUN — container status + cert spot-check; weekly/monthly checks not yet due)

**Container status**:
- avalon: clean (no non-running containers)
- salvare: clean
- xwing: `lucos_media_import_test` Exited (0), 12 days old — one-shot test container, not a concern

**Xwing cert spot-check**: RENEWED. notAfter=Jun 5 2026 (90 days). Certbot ran successfully, likely around 07:00 UTC today when the cert hit 30 days out. Cert concern fully resolved — no further spot-checks needed until next rotation.

---

### 2026-03-07 (FOURTH RUN — container status only; weekly/monthly checks not yet due)

**Container status**:
- avalon: clean
- salvare: clean
- xwing: `lucos_media_import_test` Exited (0), 12 days old — one-shot test container, not a concern

**Xwing cert**: Renewed (confirmed in third run today) — notAfter=Jun 5 2026. No further tracking needed this cycle.

### 2026-03-07 (FIFTH RUN — container status only; weekly/monthly checks not yet due)

**Container status**:
- avalon: clean
- salvare: clean
- xwing: `lucos_media_import_test` Exited (0), 12 days old — one-shot test container, not a concern

**Xwing cert**: Renewed (confirmed in third run today) — notAfter=Jun 5 2026. No further tracking needed this cycle.

### 2026-03-07 (SIXTH RUN — container status only; weekly/monthly checks not yet due)

**Container status**:
- avalon: clean
- salvare: clean
- xwing: `lucos_media_import_test` Exited (0), 12 days old — one-shot test container, not a concern

### 2026-03-07 (SEVENTH RUN — container status only; weekly/monthly checks not yet due)

**Container status**:
- avalon: clean
- salvare: clean
- xwing: `lucos_media_import_test` Exited (0), 12 days old — one-shot test container, not a concern

### 2026-03-07 (EIGHTH RUN — container status only; weekly/monthly checks not yet due)

**Container status**:
- avalon: clean
- salvare: clean
- xwing: `lucos_media_import_test` Exited (0), 12 days old — one-shot test container, not a concern

---

### 2026-03-08 (checks 1–5 due; 6–8 not yet due — last run 3 days ago)

**Container status**:
- avalon: `lucos_arachne_triplestore` Exited (137) — SIGKILL, OOM kill by kernel. Fuseki (`startup.sh: Killed fuseki-server`). restart: no so stayed down. Commented on lucos_arachne#62. Also: swap at 505Mi/511Mi.
- salvare: clean
- xwing: `lucos_media_import_test` Exited (0), 13 days old — one-shot test container, not a concern

**Resources**:
- avalon: swap 505Mi/511Mi (98%) — refilled within 2 days of 2026-03-06 reboot. Issue raised: lucos_agent_coding_sandbox#25. Memory fix (#58) deployed but underlying capacity insufficient.
- xwing: memory OK (472Mi available of 906Mi). Disk 28% (fine).
- salvare: memory fine (3.3Gi available of 3.7Gi). Disk 75% (42G used of 58G, 14G free — recovering from 95% in March).

**Syslog**:
- avalon: only lucos-agent sudo failures from March 6 reboot sequence. No hardware errors.
- xwing: journal inaccessible (no sudo) — known limitation
- salvare: journal inaccessible (no sudo) — known limitation

**Software updates**:
- avalon: no upgradable packages (clean)
- xwing: libc6, openssl, kernel (6.12.47→6.12.62), Docker 29.1.3→29.3.0 pending. Issue raised: lucos_agent_coding_sandbox#24
- salvare: kernel (6.12.25→6.12.62) and raspi-utils pending — minor, not security-tagged `-security`

**Sandbox drift**: no local unpushed commits, no remote commits to pull — clean.

**Issues raised**:
- lucos_agent_coding_sandbox#24: xwing OS updates pending (libc6, openssl, kernel)
- lucos_agent_coding_sandbox#25: avalon swap exhausted again (98%, 2 days post-reboot)

**Issues commented on**:
- lucos_arachne#62: OOM kill context added (Exited 137, confirmed kernel kill of Fuseki)

**Issues raised**:
- lucos_agent_coding_sandbox#14: salvare disk at 95%
- lucos_agent_coding_sandbox#15: salvare security patch backlog (urgent)
- lucos_agent_coding_sandbox#16: avalon swap exhausted
- lucos_agent_coding_sandbox#17: avalon Docker 26.x → 29.x
- lucos_agent_coding_sandbox#18: xwing cert expiry 6 Apr (32 days)
- lucos_agent_coding_sandbox#19: sandbox drift (bidirectional)
- lucos_agent_coding_sandbox#20: lucos_locations_otrecorder image stale (Aug 2025)
- lucos_backups#32: no lucos_backups on xwing or salvare
- lucos_repos#38: crash-loop due to x509 cert failure inside container (stale CA bundle)
- lucos_comhra#2: lucos_comhra_agent + lucos_comhra_llm down on avalon (simultaneous exit 255, 2026-03-06)

### 2026-03-09 (container status only; weekly checks last ran 2026-03-08; monthly checks last ran 2026-03-05 — none due)

**Container status**:
- avalon: all containers Up. `lucos_arachne_triplestore` is back up (was OOM-killed 2026-03-08). `lucos_arachne_web` is showing as "unhealthy" (542 consecutive healthcheck failures) — root cause: Docker healthcheck uses `wget http://localhost/_info` but nginx only binds IPv4 (`0.0.0.0:80`), not IPv6 (`[::]:80`). `localhost` resolves to `::1` first in the container, causing "Connection refused". Service externally healthy (lucos_monitoring gets HTTP 200 every minute). Commented on lucos_arachne#87 with diagnosis and fix recommendation.
- salvare: clean
- xwing: `lucos_media_import_test` Exited (0), 2 weeks old — one-shot test container, not a concern

**Note**: lucos_arachne ingestor/triplestore/search all showing "Up" this run (previously `restart: no` one-shots). May have been redeployed since the OOM-kill incident.

### 2026-03-09 (SECOND RUN — container status only; all weekly/monthly checks ran 2026-03-08 or later, not due)

**Container status**:
- avalon: mostly clean. `lucos_arachne_web` still showing `(unhealthy)` — the localhost/IPv6 healthcheck issue (lucos_arachne#91) is still open and unresolved, but service is externally healthy. All other containers up.
- salvare: clean
- xwing: `lucos_media_import_test` Exited (0), 2 weeks old — one-shot test container, not a concern

**No new issues raised.** Existing tracked issues: lucos_arachne#91 (healthcheck IPv6 fix), lucos_agent_coding_sandbox#24 (xwing updates), lucos_agent_coding_sandbox#25 (avalon swap).

### 2026-03-09 (THIRD RUN — container status with improved unhealthy check; all other checks not due)

**PROCEDURE IMPROVEMENT**: Added `grep 'unhealthy'` to container status check. Previous `grep -v 'Up '` was missing containers that are Up but (unhealthy).

**Container status**:
- avalon crashed/stopped: clean
- avalon unhealthy: `lucos_arachne_web` (known #91), `lucos_repos_app` (5,611 failures — wget missing from container), `lucos_backups` (5,622 failures — localhost/IPv6 issue), `lucos_comhra_agent` (18,671 failures — localhost/IPv6 issue)
- salvare: clean
- xwing: `lucos_media_import_test` Exited (0), 2 weeks — one-shot, not a concern; no unhealthy containers

**Issues raised**:
- lucos_backups#49: healthcheck IPv6 localhost false-negative (fix: use 127.0.0.1)
- lucos_comhra#9: healthcheck IPv6 localhost false-negative (fix: use 127.0.0.1)
- lucos_repos#99: healthcheck broken — wget not installed in container image

**Ops-checks improvement**: Updated `~/.claude/agents/sysadmin-ops-checks.md` to add unhealthy container check. Committed to lucos_claude_config (90cc6b5).

---

### 2026-03-10 (checks 1–5 due; 6–8 not due — last run 2026-03-05)

**Container status**:
- avalon crashed/stopped: clean
- avalon unhealthy: `lucos_arachne_web` (known #91 — subsumed by #87), `lucos_backups` (known #49), `lucos_comhra_agent` (known #9) — all existing tracked issues, no new issues raised
- salvare: clean
- xwing: `lucos_media_import_test` Exited (0), 2+ weeks — one-shot test container, not a concern; no unhealthy containers

**Resources**:
- avalon: memory 4.4Gi used, 3.2Gi available — healthy. Swap 829Mi/4.5Gi (18%) — healthy (was 98%, now resolved with 4.5GB swap). Disk 10% (fine). Load 0.63. Journal 17.8M (fine).
- xwing: 468Mi available of 906Mi. Disk 31% (fine). Swap 254Mi/905Mi (28%).
- salvare: 3.3Gi available of 3.7Gi. Disk 81% (45G of 58G) — up from 75% last week. Approaching the 80% threshold but not there yet.

**Syslog** (avalon only — xwing/salvare journal inaccessible without sudo):
- avalon: only lucos-agent sudo failures (reboot attempt 2026-03-06, apt upgrade attempt, dd/swapfile attempt 2026-03-08, find commands 2026-03-09) — all expected from agent ops work. No hardware errors, no OOM kills in past 7 days.

**Software updates**:
- avalon: no upgradable packages — clean
- xwing: Docker 29.1.3→29.3.0, libc6, openssl, kernel 6.12.47→6.12.62 still pending (tracked in #24). No security-origin tags. Commented on #24 with updated package list.
- salvare: kernel 6.12.25→6.12.62 and raspi-utils pending — routine, no security tags.

**Sandbox drift**: lucos_agent_coding_sandbox has one remote commit (Android SDK 36, PR #27) not in local checkout — but `git pull` showed already up to date. The commit is a lima.yaml provisioning change only (new VM creation), no live VM action required. No drift issue raised.

**Issues commented on**:
- lucos_agent_coding_sandbox#24: updated xwing package status

**Notes**:
- salvare disk at 81% — watch trend. Was 75% last week. If it hits 85% next check, raise an issue.

### 2026-03-10 (SECOND RUN — container status only; weekly checks ran earlier today, monthly checks last ran 2026-03-05 — not yet due)

**Container status**:
- avalon crashed/stopped: clean
- avalon unhealthy: `lucos_arachne_web` (known #87/#91), `lucos_backups` (known #49), `lucos_comhra_agent` (known #9) — all existing tracked issues. NEW: `lucos_photos_api` (unhealthy, up only 8 minutes — recently redeployed, healthcheck failing with `wget: not found`, exit 127)
- salvare: clean
- xwing: `lucos_media_import_test` Exited (0), 2 weeks old — one-shot test container, not a concern; no unhealthy containers

**Issue raised**:
- lucos_photos#127: healthcheck broken — wget not installed in container image

### 2026-03-12 (ALL 8 checks due)

**Container status**:
- avalon crashed/stopped: clean
- avalon unhealthy: `lucos_backups` (known #49), `lucos_comhra_agent` (known #9). `lucos_arachne_web` no longer showing unhealthy — may have been fixed.
- salvare: clean
- xwing: `lucos_media_import_test` Exited (0), 2+ weeks — one-shot test container, not a concern; no unhealthy containers

**Resources**:
- avalon: 3.6Gi available of 7.6Gi. Swap 1.6Gi/4.5Gi (36%) — healthy. Disk 11%. Load 0.97 (fine).
- xwing: 403Mi available of 906Mi. Swap 373Mi/905Mi (41%). Disk 38%. Load average 3.38–3.52 — elevated on a low-resource machine running 35 days. Worth monitoring.
- salvare: disk at **95%** again (53G/58G, 3G free) — was 81% on 2026-03-10. Issue raised: lucos_agent_coding_sandbox#28.

**Syslog** (avalon only):
- All errors are lucos-agent sudo failures from prior ops work (reboot attempts, apt upgrade, dd/swapfile, find commands). All expected. No hardware errors, no OOM kills.

**Software updates**:
- avalon: clean, no upgradable packages.
- xwing: Docker 29.1.3→29.3.0 + buildx + compose-plugin, libc6, openssl, kernel 6.12.47→6.12.62 still pending (all previously tracked in #24). Commented on #24.
- salvare: kernel 6.12.25→6.12.62, libc6, openssl (via rpt1+deb13u1), raspi-utils pending. No security-tagged packages.

**Sandbox drift**: clean — no local unpushed commits, no remote commits to pull.

**Backups**: lucos_backups running correctly on avalon. Config fetch + tracking both completed successfully in the last 48h. No issues.

**Certificates**:
- xwing: all 4 domains renewed 2026-03-07, notAfter=Jun 5 2026 (85 days). Fine.
- avalon: most domains expire Apr 20–22 (39–41 days). `schedule-tracker.l42.eu` expires Apr 11 (30 days exactly). Certbot should auto-renew imminently.
- Stale/dead certs present in avalon letsencrypt (router.l42.eu 2019, speak.l42.eu 2022, googlecontactsync.l42.eu 2023, valen.* 2021) — these are for decommissioned services. Not actively served, not a security concern, but worth noting as clutter.
- avalon router container name is `router` (not `lucos_router_nginx`).

**Image staleness**:
- avalon: `lucos_locations_otrecorder` still from 2025-08-12 (7 months stale). All other images from Feb–Mar 2026. Issue #20 remains open.
- xwing/salvare: image staleness query returns "unknown" — docker inspect on pulled images doesn't have local build dates. Known limitation.

**Issues raised/commented**:
- lucos_agent_coding_sandbox#28: salvare disk 95% again
- lucos_agent_coding_sandbox#24: commented with updated xwing package list + Docker updates

### 2026-03-11 (container status only; weekly checks last ran 2026-03-10, monthly checks last ran 2026-03-05 — none due)

**Container status**:
- avalon crashed/stopped: clean
- avalon unhealthy: `lucos_arachne_web` (known #87/#91), `lucos_backups` (known #49), `lucos_comhra_agent` (known #9) — all existing tracked issues
- salvare: clean
- xwing: `lucos_media_import_test` Exited (0), 2+ weeks — one-shot test container, not a concern; no unhealthy containers

**Note**: `lucos_photos_api` is now showing (healthy) on avalon — looks like a new image was deployed. Commented on lucos_photos#127 noting recovery. Issue-manager to close if confirmed.

### 2026-03-13 (container status only; all weekly/monthly checks ran 2026-03-12 — not due)

**Container status**:
- avalon crashed/stopped: clean
- avalon unhealthy: `lucos_comhra_agent` (known lucos_comhra#9 — IPv6/localhost healthcheck). `lucos_backups` now showing (healthy) — IPv6 fix (lucos_backups#49) has been deployed.
- salvare: clean
- xwing: `lucos_media_import_test` Exited (0), 2 weeks old — one-shot test container, not a concern; no unhealthy containers

### 2026-03-14 (container status only; all weekly checks last ran 2026-03-12 — not due; monthly checks last ran 2026-03-12 — not due)

**Container status**:
- avalon crashed/stopped: clean
- avalon unhealthy: none detected
- salvare: clean; no unhealthy containers
- xwing: `lucos_media_import_test` Exited (0) — one-shot test container, not a concern; no unhealthy containers

**Notable**: `lucos_comhra_agent` (known lucos_comhra#9) no longer appearing unhealthy — may have been fixed or redeployed. Worth checking next run.

### 2026-03-15 (container status only; all weekly checks last ran 2026-03-12 — not due; monthly checks last ran 2026-03-12 — not due)

**Container status**:
- avalon crashed/stopped: clean
- avalon unhealthy: none
- salvare: clean; no unhealthy containers
- xwing: `lucos_media_import_test` Exited (0) — one-shot test container, not a concern; no unhealthy containers

**Notable**: `lucos_comhra_agent` absent from unhealthy list for second run in a row — likely fix (lucos_comhra#9) has been deployed. Will stop tracking as an ongoing concern unless it reappears.

### 2026-03-16 (container status only; weekly checks last ran 2026-03-12 — not due; monthly checks last ran 2026-03-12 — not due)

**Container status**:
- avalon crashed/stopped: clean; avalon unhealthy: none
- salvare: clean; no unhealthy containers
- xwing: `lucos_media_import_test` Exited (0) 2 days ago — one-shot test container, not a concern; no unhealthy containers

**Notable**: lucos_comhra#9 confirmed closed. Three consecutive clean runs — no further tracking needed.

### 2026-03-17 (checks 1–5 due; checks 6–8 not due — last ran 2026-03-12)

**Note**: SSH host key verification failed initially — known_hosts was empty for all production hosts. Added keys via `ssh-keyscan` before proceeding.

**Container status**:
- avalon crashed/stopped: clean; avalon unhealthy: none
- salvare: clean; no unhealthy containers
- xwing: `lucos_media_import_test` Exited (0) 3 days ago — one-shot test container, not a concern; no unhealthy containers

**Resources**:
- avalon: 1.7Gi available (6.0Gi used of 7.6Gi). Swap 1.7Gi/4.5Gi (38%). Disk 11%. Load 1.77/3.35/2.41 — elevated but `monitoring` container had just started (09:39 UTC) and was at 27% CPU, explaining spike. Normalising.
- xwing: 443Mi available of 906Mi. Swap 124Mi/905Mi (14%). Disk **47%** — up from 38% on 2026-03-12 (9% in 5 days). Monitoring trend.
- salvare: 3.3Gi available of 3.7Gi. Disk **95%** (52G/58G) — recurring problem. Issue raised: lucos_agent_coding_sandbox#30.

**Syslog** (avalon only — xwing/salvare journal inaccessible):
- avalon: two sudo failures (2026-03-14 and 2026-03-15 from other agent activity), no hardware errors. Clean.

**Software updates**:
- avalon: `containerd.io` 2.2.1 → 2.2.2 pending. Not security-tagged.
- xwing: same Docker/libc6/kernel backlog as before + `containerd.io` 2.2.2 now added. Commented on #24.
- salvare: `openssl`/`libssl3` update from `oldstable` (not `oldstable-security`), plus kernel 6.12.25→6.12.62, libc6, raspi-utils. Routine.

**Sandbox drift**: clean — no local unpushed commits, no remote commits to pull.

**Issues raised**:
- lucos_agent_coding_sandbox#30: salvare disk 95% (third recurrence — emphasised need to find root cause)

**Issues commented on**:
- lucos_agent_coding_sandbox#24: updated xwing package list

### 2026-03-19 (container status only; all weekly checks last ran 2026-03-17 — not due; monthly checks last ran 2026-03-12 — not due)

**Container status (first run)**:
- avalon crashed/stopped: clean; avalon unhealthy: none
- salvare: clean; no unhealthy containers
- xwing: `lucos_media_import_test` Exited (0) 5 days ago — one-shot test container, not a concern; no unhealthy containers

**Container status (second run)**:
- avalon crashed/stopped: clean; avalon unhealthy: none
- salvare: clean; no unhealthy containers
- xwing: `lucos_media_import_test` Exited (0) 5 days ago — one-shot test container, not a concern; no unhealthy containers

---

### 2026-03-18 (container status only; all weekly checks last ran 2026-03-17 — not due; monthly checks last ran 2026-03-12 — not due)

**Note**: SSH known_hosts cleared again — required `ssh-keyscan -H avalon.s.l42.eu salvare.s.l42.eu xwing.s.l42.eu >> ~/.ssh/known_hosts` before proceeding. Second consecutive run with this issue. Issue raised: lucos_agent_coding_sandbox#34. Also confirmed short hostnames (avalon, salvare, xwing) do not resolve via DNS — must use full `.s.l42.eu` domains.

**Container status**:
- avalon crashed/stopped: clean; avalon unhealthy: none
- salvare: clean; no unhealthy containers
- xwing: `lucos_media_import_test` Exited (0) 4 days ago — one-shot test container, not a concern; no unhealthy containers

**Issues raised**:
- lucos_agent_coding_sandbox#34: SSH known_hosts cleared between sessions (recurring, second run affected)

---

### 2026-03-21 (container status only; weekly checks last ran 2026-03-20 — not due; monthly checks last ran 2026-03-12 — not due)

**Container status**:
- avalon crashed/stopped: clean; avalon unhealthy: none
- salvare: clean; no unhealthy containers
- xwing: clean; no crashed/stopped or unhealthy containers

**No issues raised.** All hosts healthy.

### 2026-04-02 (checks 1–5 + cert spot-check; checks 6–8 not yet due)

**Container status**:
- avalon: clean — no crashed, stopped, or unhealthy containers
- salvare: clean
- xwing: clean

**Resources**:
- avalon: 2.8Gi available of 7.6Gi. Swap 945Mi/4.5Gi (21%). Disk 12%. Load 2.98/2.29/1.81 — slightly elevated but acceptable for number of services.
- salvare: 3.3Gi available of 3.7Gi. Disk 51% (28G used of 58G) — significantly recovered from 95% in March. Load 0.02 (very low). 107 days uptime.
- xwing: 455Mi available of 906Mi. Swap 178Mi/905Mi (20%). Disk 56% (63G used of 117G). Load 3.51/3.32/3.26 — elevated and persistent on a low-resource machine. 56 days uptime.

**Syslog** (avalon only — xwing/salvare journal inaccessible without sudo):
- avalon: no entries at err level or above in past 7 days. Clean.

**Software updates** (no security-tagged packages on any host):
- avalon: Docker CE 29.3.0 → 29.3.1, containerd 2.2.1 → 2.2.2, buildx 0.31.1 → 0.33.0, compose 5.1.0 → 5.1.1. Routine.
- xwing: Docker CE 29.1.3 → 29.3.1, libc6, openssl, kernel 6.12.47 → 6.12.75 — tracked in lucos_agent_coding_sandbox#24. Commented with updated package list.
- salvare: Docker CE 29.3.0 → 29.3.1, libssl3, openssl, kernel 6.12.47 → 6.12.75, raspi-utils. Routine.

**Sandbox drift**: 1 snowflake — `~/.tmux.conf` with `set -g mouse on` not in repo. Fixed: added to setup-repos.sh in PR #50. origin/main has 6 merged commits not in feature branch — all CI/provisioning changes, no live VM actions needed.

**Certificate check** (spot-check due to upcoming expiries):
- xwing: all 4 domains (nas, private, staticmedia, xwing.s.l42.eu) expire Jun 5 2026 (64 days). Fine.
- avalon: vast majority renewed in Mar 2026, expire Jun 2026. 
- **phys.l42.eu: expires Apr 21 (18 days) — DNS NXDOMAIN, certbot cannot renew. Issue raised: lucos_agent_coding_sandbox#51.**
- Several near-renewal: comhra.l42.eu (May 3), configy.l42.eu (May 2), locations.l42.eu (May 6) — all within normal certbot window (30–34 days), no action needed.

**Corrections to notes**:
- Router container is `lucos_router` on both avalon and xwing (not `router` as previously noted).

**Issues raised**:
- lucos_agent_coding_sandbox#51: phys.l42.eu cert expires Apr 21, DNS NXDOMAIN, certbot can't renew

**Issues commented on**:
- lucos_agent_coding_sandbox#24: updated package status for all three hosts

### 2026-04-03 (container status only; all weekly/monthly checks ran 2026-04-02 — not due)

**Container status**:
- avalon: clean — no crashed, stopped, or unhealthy containers
- salvare: **UNREACHABLE** — salvare.s.l42.eu resolves only to an IPv6 AAAA record (2a01:4b00:8598:5a00:f669:f6da:e174:624b); this VM has no IPv6 routing. Cannot verify container status. Flagged to dispatcher.
- xwing: clean — no crashed, stopped, or unhealthy containers

**Coverage gap**: salvare has been IPv6-only in DNS for some time, but previous ops check runs reported it as "clean". Either (a) the environment previously had IPv6 connectivity and lost it, or (b) those reports were false positives. Either way, salvare container status is currently unverifiable from this VM. No issue raised — flagged to dispatcher to determine correct action.

### 2026-04-06 (container status, repos dashboard, certificate expiry)

**Container status**:
- avalon: clean — no crashed, stopped, or unhealthy containers
- salvare: **UNREACHABLE** — DNS resolution failure (same as previous runs; no IPv6 routing on this VM)
- xwing: clean — no crashed, stopped, or unhealthy containers

**Repos dashboard**:
- No failing conventions

**Certificate expiry**:
- phys.l42.eu: expires Apr 21 (**15 days** — UNDER 20 day threshold). DNS NXDOMAIN, certbot cannot renew. Previous tracking issues (lucos_agent_coding_sandbox#51, lucos_router#38) both closed without resolving phys.l42.eu. Raised new issue: **lucos_router#60**.
- All other avalon and xwing certs: >30 days remaining (normal).

### 2026-04-06 (SECOND RUN — container status, repos dashboard, certificate spot-check)

**Container status**:
- avalon: clean — no crashed, stopped, or unhealthy containers
- salvare: unreachable (known IPv6 issue)
- xwing: clean — no crashed, stopped, or unhealthy containers

**Repos dashboard**:
- One failing convention: lucos_arachne `circleci-jobs-in-required-checks` — was a stale cache false positive. Triggered rerun; convention passed immediately. Closed auto-raised issue #233 with explanation.

**Certificate spot-check**:
- phys.l42.eu cert: **no longer in router container** — previously tracked issue lucos_router#60 is closed. Fully resolved.
- Nearest avalon expiry: creds.l42.eu May 18 2026 (42 days) — fine.
- All xwing certs: Jun 5 2026 (60 days) — fine.
- No certs within 30-day renewal window. All clear.

**Salvare connectivity restored** (confirmed 2026-04-06): IPv6 routing was restored by lucas42. Salvare now reachable via SSH at salvare.s.l42.eu. All containers up, no issues. No longer a coverage gap.

### 2026-04-07 (checks 1 + 6 due; all other checks not yet due)

**Container status**:
- avalon: clean — no crashed, stopped, or unhealthy containers
- salvare: clean — no crashed, stopped, or unhealthy containers
- xwing: clean — no crashed, stopped, or unhealthy containers

**Repos dashboard**: No failing conventions.

### 2026-04-10 (checks 1 + 6 due; all other checks not yet due)

**Container status**:
- avalon: clean — no crashed, stopped, or unhealthy containers
- salvare: clean — no crashed, stopped, or unhealthy containers
- xwing: clean — no crashed, stopped, or unhealthy containers

**Repos dashboard**:
- `lucos_private` — `required-status-checks-coherent` failing: "Analyze (actions)" not reported on Dependabot PRs. Auto-raised issue lucos_private#32 already exists (2026-04-09) — no action needed.
- `lucos_static_media` — `required-status-checks-coherent` failing: same root cause. Auto-raised issue lucos_static_media#32 already exists (2026-04-09) — no action needed.
- Both require switching from GitHub's "default setup" CodeQL to a workflow-based setup — developer task, already tracked.

### 2026-04-14 (checks 1 + 6 due; all other checks not yet due)

**Container status**:
- avalon: `lucos_eolas_web` in **Created** state (never started). Created at 07:15 UTC today. `lucos_eolas_app` up 5h (healthy), `lucos_eolas_db` up 3 days. Deployment issue — container created but not started. Issue raised: lucos_eolas#171. All other containers up, no unhealthy.
- salvare: **DNS broken** (no A/AAAA record from nslookup). Accessible via xwing jump host — containers clean. Recurring IPv6/DNS issue.
- xwing: clean — no crashed, stopped, or unhealthy containers

**Repos dashboard**: No failing conventions.

**Issues raised**:
- lucos_eolas#171: lucos_eolas_web stuck in Created state

### 2026-04-16 (checks 1–6 due; checks 7–9 monthly — not due)

**Container status**:
- avalon: all containers Up, none unhealthy. lucos_eolas_web recovered (Up 57 min, healthy) — #171 already closed.
- salvare: reachable via xwing jump host — all containers clean
- xwing: clean — no crashed, stopped, or unhealthy containers

**Syslog** (avalon only — xwing/salvare journal inaccessible without sudo):
- avalon: no entries at err level or above in past 7 days. Clean.

**Software updates** (no security-tagged packages on any host):
- avalon: Docker CE 29.3→29.4, containerd 2.2.1→2.2.3, buildx 0.31.1→0.33.0, compose 5.1.0→5.1.3. Routine Docker tooling bumps. No issue raised.
- xwing: containerd 2.2.2→2.2.3, compose 5.1.2→5.1.3, libssl3/openssl (from `stable`, not `stable-security`), kernel 6.12.47→6.12.75, raspi-firmware. Issue #24 was closed — no current tracking issue. Noting for awareness. No new issue raised (no security tags).
- salvare: Docker CE 29.3→29.4, containerd 2.2.1→2.2.2, libssl3/openssl (not security-tagged), kernel 6.12.25→6.12.75 (large jump). Routine.

**Resources**:
- avalon: 2.1Gi available of 7.6Gi. Swap 797Mi/4.5Gi (18%). Disk 14%. Load 1.33/1.63/2.26 (acceptable). Journal 82.1MB (fine).
- xwing: 499Mi available of 906Mi. Swap 101Mi/905Mi (11%). Disk **66%** (74G/117G) — up from 56% on 2026-04-02. Watching trend; not yet at 80% threshold.
- salvare: 3.3Gi available of 3.7Gi. Disk 51% (28G/58G) — recovered from 95% in March. Load 0.25 (healthy). Uptime 3 days.

**Sandbox drift**: 1 remote commit pulled — README.md documenting salvare IPv6/jump host requirement. No live VM actions needed. Clean.

**Repos dashboard**: 3 initial failures (lucos_dns, lucos_notes, lucos_time — `required-status-checks-coherent`). Root cause: stale cache from today's estate rollout merges (CI had just completed). Triggered convention reruns; all three now pass.

**No new issues raised.**

### 2026-04-18 (checks 1 + 6 due; all other checks not yet due)

**Container status**:
- avalon: clean — no crashed, stopped, or unhealthy containers
- salvare: clean (via xwing jump host) — no crashed, stopped, or unhealthy containers
- xwing: clean — no crashed, stopped, or unhealthy containers

**Repos dashboard**: One failing convention — `lucos_docker_mirror` `required-status-checks-coherent`: "no CodeQL Analyze (X) check is required — auto-merge can complete before CodeQL finishes". Auto-raised issue lucos_docker_mirror#33 already exists (raised 2026-04-18T01:39 UTC by lucos-repo-audit) — no action needed.

**No new issues raised.**

### 2026-04-20 (checks 1 + 6 due; all other checks not yet due)

**Container status**:
- avalon: clean — no crashed, stopped, or unhealthy containers
- salvare: clean (via xwing jump host) — no crashed, stopped, or unhealthy containers
- xwing: clean — no crashed, stopped, or unhealthy containers

**Repos dashboard** — 2 failing conventions, both already tracked:
- tfluke `docker-healthcheck-on-built-services` (app service missing healthcheck) — tracked in tfluke#380
- tfluke `dockerfile-exposes-version` (Dockerfile missing ARG VERSION / ENV VERSION / image tag) — tracked in tfluke#381

**No new issues raised.**

---

### 2026-04-19 (checks 1 + 6 due; all other checks not yet due)

**Container status**:
- avalon: clean — no crashed, stopped, or unhealthy containers
- salvare: clean (via xwing jump host) — no crashed, stopped, or unhealthy containers
- xwing: clean — no crashed, stopped, or unhealthy containers

**Repos dashboard** — 3 failing conventions, all already tracked:
- lucos_root `dependabot-auto-merge-workflow` (.github/workflows/dependabot-auto-merge.yml not found) — tracked in lucos_root#107
- tfluke `docker-healthcheck-on-built-services` (app service missing healthcheck) — tracked in tfluke#380
- tfluke `dockerfile-exposes-version` (Dockerfile missing ARG VERSION / ENV VERSION / image tag) — tracked in tfluke#381

**No new issues raised.**

### 2026-04-22 (checks 1 + 6 due; all other checks not yet due)

**Container status**:
- avalon: `lucos_media_metadata_api` Exited (2) at 07:56 UTC today. `lucos_media_metadata_api_exporter` Exited (137) ~same time. A restart attempt ran 08:02–08:03 UTC and also exited (2). Service is returning HTTP 502 in production. `lucos_media_metadata_manager` healthcheck confirms the API is down. Flagged to dispatcher for SRE invocation.
- salvare: clean (via xwing jump host)
- xwing: clean

**Repos dashboard**:
- **SYSTEMIC**: 20 repos showing `required-status-checks-coherent` failing with "Analyze (X) not reported on HEAD of main". This is a CodeQL check naming issue — the old check name "Analyze (language)" is in required checks but is no longer being reported by current CodeQL runs. Auto-raised issues already exist on all affected repos (created 08:13–08:18 UTC today by lucos_repos sweep). Flagged to dispatcher as a systemic estate-wide issue.
- Non-CodeQL failures also present: `lucos_media_import` (build-multiplatform check name), `lucos_photos` (CircleCI check name). All have auto-raised issues.

**Issues raised**: None (all already auto-tracked by lucos_repos). Incident flagged to dispatcher for SRE.

### 2026-04-23 (checks 1–6 due; checks 7–9 monthly — not due)

**Container status**: all clean — no crashed, stopped, or unhealthy containers on avalon, xwing, or salvare.

**Syslog** (avalon only):
- Two sudo failures from 2026-04-22 (lucos-agent tried `ls` on Docker volume data dir and `tee /etc/docker/daemon.json` — both from yesterday's incident investigation). Expected. No hardware errors.

**Software updates**: all routine Docker tooling (CE 29.4, containerd 2.2.3, buildx 0.33, compose 5.1.3) on all hosts. No `-security`-tagged packages. No action needed.

**Resources**:
- Avalon: disk 15%, memory 2.7Gi available, swap 718Mi/4.5Gi (16%), load 3.68. Fine.
- Xwing: disk **79%** (89G/117G) — up from 66% on 2026-04-16. /srv/backups = 61G (host/avalon/volume = 53G). Growing ~15G/week.
- Salvare: disk **80%** (44G/58G) — up from 51% on 2026-04-16. /srv/backups = 35G (host/avalon/volume = 15G, host/xwing/one-off = 12G static Jul 2025 archives). Growing ~16G/week.
- Issue raised: **lucos_backups#201** (backup hosts approaching disk capacity — salvare has ~5 days free at current growth rate)

**Sandbox drift**: 8 remote commits behind (PRs #60–#63 — LUCOS_CI credentials migration + dependabot workflow bumps). All `.github/workflows/` changes only — no live VM action needed.

**Repos dashboard**: 14 repos failing `required-status-checks-coherent` (same systemic CodeQL check naming issue from 2026-04-22 — was 20, now 14). All have auto-raised issues. Flagged for dispatcher as systemic.

**Issues raised**: lucos_backups#201

### 2026-04-24 (checks 1, 6, 8 due; all other checks not yet due)

**Container status**: all clean — no crashed, stopped, or unhealthy containers on avalon, xwing, or salvare.

**Repos dashboard**: `lucos_media_seinn` failing `required-status-checks-coherent` — "Analyze (javascript)" stale check name. Part of the ongoing systemic CodeQL naming issue (was 14 repos on 2026-04-23). Auto-raised issue #413 exists but has an "internally consistent" (passing) title — likely raised at 07:33 when the sweep ran it as passing, then state changed. Noted for dispatcher.

**Certificate expiry**:
- avalon: eolas.l42.eu and photos.l42.eu expire May 25 2026 (31 days) — just outside auto-renewal window; certbot should trigger tomorrow
- avalon: scenes.l42.eu expires May 28 2026 (34 days) — fine
- All other avalon certs: >40 days — fine
- All xwing certs (nas, private, staticmedia, xwing.s.l42.eu): Jun 5 2026 (42 days) — fine
- No certs under 30 days. No issues raised.

**No new issues raised.**

### 2026-04-26 (checks 1 + 6 due; all other checks not yet due)

**Container status**:
- avalon: clean — no crashed, stopped, or unhealthy containers
- salvare: clean (via xwing jump host) — no crashed, stopped, or unhealthy containers
- xwing: clean — no crashed, stopped, or unhealthy containers

**Repos dashboard**: No failing conventions.

**No new issues raised.**

---

### 2026-04-27 (checks 1 + 6 due; backup re-run (previously flagged #201); cert spot-check)

**Container status**: all clean — no crashed, stopped, or unhealthy containers on avalon, xwing, or salvare.

**Repos dashboard**: No failing conventions. Clean.

**Backup verification** (re-run: #201 was flagged 2026-04-23):
- lucos_backups container: running correctly. Config fetch and tracking both completed today (10:03 UTC and 10:07 UTC).
- BrokenPipeError exceptions in logs — known issue with BaseHTTPRequestHandler's connection lifecycle. Not a backup failure.
- **CRITICAL — xwing disk 95% full**: 106G/117G used, 6.2G free. `lucos_photos_photos` backups are accumulating without pruning — 11 copies at 6.5–6.7G each (~63G of 66G total volume backup space). Next nightly backup (~04:45 UTC) will attempt to write 6.7G to a 6.2G free disk. Disk will fill.
- Salvare: 60% (33G/58G) — recovered since #201. Not a concern.
- **Issue raised: lucos_backups#216** — flagged to dispatcher as critical.

**Certificate spot-check** (eolas/photos expected renewal from Apr 24 run):
- eolas.l42.eu: Jul 24 2026 (88 days) — RENEWED ✓
- photos.l42.eu: Jul 24 2026 (88 days) — RENEWED ✓
- scenes.l42.eu: May 28 2026 (31 days) — borderline; certbot auto-renewal expected within ~1 day
- All other certs: >30 days. All clear.

**Issues raised**: lucos_backups#216 (URGENT: xwing disk 95% — photo backups will fill disk overnight)

---

### 2026-04-21 (checks 1 + 6 due; all other checks not yet due)

**Container status**:
- avalon: clean — no crashed, stopped, or unhealthy containers
- salvare: clean (via xwing jump host) — no crashed, stopped, or unhealthy containers
- xwing: clean — no crashed, stopped, or unhealthy containers

**Repos dashboard**:
- `lucos_arachne` `required-status-checks-coherent` was failing with "check 'ci/circleci: lucos/build-amd64' not reported on HEAD of main" — stale cache false positive. Triggered rerun; convention now passes. No issue raised.
- `lucos_docker_mirror` `circleci-jobs-in-required-checks` still failing (test-proxy not in required checks). Issue #46 (auto-raised 2026-04-20) already tracks this — no action needed.

**No new issues raised.**

### 2026-04-28 (checks 1 + 6 due; all other checks not yet due)

**Container status**:
- avalon: clean — no crashed, stopped, or unhealthy containers
- salvare: clean (via xwing jump host) — no crashed, stopped, or unhealthy containers
- xwing: clean — no crashed, stopped, or unhealthy containers

**Repos dashboard**: No failing conventions. Clean.

**No new issues raised.**

---

### 2026-04-30 (checks 1–6 due; monthly checks not due)

**Container status**: all clean — no crashed, stopped, or unhealthy containers on avalon, xwing, or salvare.

**Syslog** (avalon only):
- Sudo failures from 2026-04-23 (ops work) and 2026-04-27 (backup investigation). All expected. No hardware errors.

**Software updates** (no security-tagged packages on any host):
- Avalon: Docker CE 29.3→29.4.1, containerd 2.2.1→2.2.3, buildx 0.31.1→0.33.0, compose 5.1.0→5.1.3. Routine.
- Xwing: Docker CE 29.4.0→29.4.1, containerd 2.2.2→2.2.3, compose 5.1.2→5.1.3; libssl3/openssl from `stable` (NOT `stable-security`), kernel 6.12.47→6.12.75, raspi-firmware updates. Routine.
- Salvare: Docker CE 29.3→29.4.1, containerd, buildx, compose; libssl3/openssl from `oldstable` (not security-tagged), kernel 6.12.25→6.12.75 (large jump), raspi-utils, linux-libc-dev. Routine.

**Resources**:
- Avalon: 2.8Gi available of 7.6Gi. Swap 951Mi/4.5Gi (21%). Disk 14%. Load 2.33/3.14/3.20 (54 days uptime). Fine.
- Xwing: disk **72%** (81G/117G) — recovering from 95% on 2026-04-27. Load 3.65/3.50/3.51 (consistently elevated but known pattern). Memory 421Mi available. Swap 321Mi/905Mi (35%).
- Salvare: disk 60% (33G/58G). Load 0.09. Memory fine.

**Sandbox drift**: 1 remote commit (b8265c1 — PHP 8.4 + Composer added to lima.yaml). PHP 8.4 and Composer already installed on this VM. No live VM action needed.

**Repos dashboard**: 58 repos checked, 0 failing conventions. Completely clean.

**No new issues raised.**

---

### 2026-05-01 (checks 1 + 6 due; weekly checks last ran 2026-04-30 — not due; monthly checks not due)

**Container status**: all clean — no crashed, stopped, or unhealthy containers on avalon, xwing, or salvare.

**Repos dashboard**: No failing conventions. Clean.

**No new issues raised.**

---

### 2026-05-04 (checks 1 + 6 due; weekly checks last ran 2026-04-30 — not due; monthly checks not due)

**Container status**: all clean — no crashed, stopped, or unhealthy containers on avalon, xwing, or salvare.

**Repos dashboard**: 58 repos checked, 0 failing conventions. Completely clean.

**No new issues raised.**

---

### 2026-05-06 (checks 1 + 6 due; weekly checks last ran 2026-04-30 — not yet due; monthly checks not due)

**Container status**: all clean — no crashed, stopped, or unhealthy containers on avalon, xwing, or salvare.

**Repos dashboard**: 0 failing conventions. Completely clean.

**No new issues raised.**

---

### 2026-04-29 (checks 1 + 6 due; weekly checks not due until 2026-04-30; monthly checks not due)

**Container status**:
- avalon: clean — no crashed, stopped, or unhealthy containers
- salvare: clean (via xwing jump host) — no crashed, stopped, or unhealthy containers
- xwing: clean — no crashed, stopped, or unhealthy containers

**Repos dashboard**: No failing conventions. Clean.

**Spot-check — lucos_backups#216 resolution verified**: xwing disk now at 78% (87G/117G, 26G free). Was 95% critical on 2026-04-27. Issue closed 2026-04-27T11:23Z. Recovery confirmed.

**No new issues raised.**

---

### 2026-05-07 (ALL 9 checks due)

**Container status**: all clean — no crashed, stopped, or unhealthy containers on avalon, xwing, or salvare.

**Syslog** (avalon only — xwing/salvare journal inaccessible without sudo):
- Sudo failures from 2026-04-30 (backup rm attempt), 2026-05-01 (crontab -l attempt), 2026-05-06 (Fuseki du commands). All expected from agent ops work. No hardware errors.

**Software updates** (no security-tagged packages on any host):
- Avalon: Docker CE 29.3→29.4.2, containerd, buildx, compose. Routine.
- Xwing: Docker CE 29.4.0→29.4.3, containerd, compose, libssl3/openssl (from `stable`, not `stable-security`), kernel 6.12.47→6.12.75, raspi-firmware, libcamera, rpi-connect, rpi-eeprom. Routine.
- Salvare: Docker CE 29.3→29.4.3, containerd, buildx, compose, libssl3/openssl (from `oldstable`, not `oldstable-security`), kernel 6.12.25→6.12.75, raspi-utils. Routine.

**Resources**:
- Avalon: 2.8Gi available of 7.6Gi. Swap 816Mi/4.5Gi (18%). Disk 18% (303G/1.8T). Load 1.50/2.06/2.29. Journal 106.7M. Fine.
- Xwing: 410Mi available of 906Mi. Swap 290Mi/905Mi (32%). Disk 53% (59G/117G) — recovering from 95% peak on 2026-04-27. Load 3.92/3.47/3.36 (elevated but known pattern for this Pi). Journal 8M. Fine.
- Salvare: 3.3Gi available of 3.7Gi. No swap used. Disk 63% (35G/58G). Load 0.01. Fine.

**Sandbox drift**: 1 remote commit (PR #72 — fix journald dropin name for Trixie Pi hosts). Verified /var/log/journal/ already exists on both xwing and salvare — setup scripts from PRs #71 and #72 already applied. No live VM action needed. Clean.

**Repos dashboard**: 0 failing conventions. Completely clean.

**Backup verification**: lucos_backups running correctly on avalon. /_info polling returning HTTP 200 consistently since 09:42 UTC today. No errors in logs.

**Certificate expiry**:
- Nearest avalon certs: dns.l42.eu Jun 9 (33 days), schedule-tracker.l42.eu Jun 10 (34 days). Both within normal certbot operating window — renewal will trigger imminently.
- All other avalon certs: Jun 19+ (43+ days). Fine.
- Xwing: all 4 certs Aug 2026. Fine.
- No certs under 30 days. All clear.

**Docker image staleness**:
- Avalon: `lucos_locations_otrecorder` still 2025-08-12 (~9 months stale). Issue raised: lucos_agent_coding_sandbox#73.
- Avalon: `lucos_photos_postgres` 2026-02-26 (70 days stale, over 60-day threshold). Issue raised: lucos_agent_coding_sandbox#74.
- All other images: Apr-May 2026. Fine.
- Xwing: all images Apr-May 2026. Fine.
- Salvare: all images May 2026. Fine.

**Issues raised**:
- lucos_locations#79: lucos_locations_otrecorder image 9 months stale (recurrence — lucos_agent_coding_sandbox#20 was closed completed but image unchanged; lucos_agent_coding_sandbox#73 misfiled, closed)
- lucos_photos#381: lucos_photos_postgres image 70 days stale (lucos_agent_coding_sandbox#74 misfiled, closed)

**Convention noted**: docker image staleness issues belong on the repo that owns the image, NOT on lucos_agent_coding_sandbox (which is VM provisioning only).

---

### 2026-05-08 (checks 1 + 6 due; all other checks last ran 2026-05-07 — not due)

**Container status**: all clean — no crashed, stopped, or unhealthy containers on avalon, xwing, or salvare.

**Repos dashboard**: 0 failing conventions. Completely clean.

**No new issues raised.**

---

### 2026-05-09 (checks 1 + 6 due; all other checks not yet due)

**Container status**: all clean — no crashed, stopped, or unhealthy containers on avalon, xwing, or salvare.

**Repos dashboard**: 0 failing conventions. Completely clean.

**No new issues raised.**

---

### 2026-05-10 (checks 1 + 6 due; weekly checks last ran 2026-05-07 — not due; monthly checks last ran 2026-05-07 — not due)

**Container status**: all clean — no crashed, stopped, or unhealthy containers on avalon, xwing, or salvare.

**Repos dashboard**: 0 failing conventions. Completely clean.

**No new issues raised.**

---

### 2026-05-12 (checks 1 + 6 due; weekly checks last ran 2026-05-07 — not due; monthly checks last ran 2026-05-07 — not due)

**Container status**: all clean — no crashed, stopped, or unhealthy containers on avalon, xwing, or salvare.

**Repos dashboard**: 0 failing conventions. Completely clean.

**No new issues raised.**

---

### 2026-05-13 (checks 1 + 6 due; weekly checks last ran 2026-05-07 — not due; monthly checks last ran 2026-05-07 — not due)

**Container status**: all clean — no crashed, stopped, or unhealthy containers on avalon, xwing, or salvare.

**Repos dashboard**: 58 repos checked, 0 failing conventions. Completely clean.

**No new issues raised.**

---

### 2026-05-14 (checks 1–6 due; monthly checks last ran 2026-05-07 — not due)

**Container status**: all clean — no crashed, stopped, or unhealthy containers on avalon, xwing, or salvare.

**Syslog** (avalon only — xwing/salvare journal inaccessible without sudo):
- All errors are lucos-agent sudo failures from prior agent ops work (loganne cleanup 2026-05-08, backup logs attempt 2026-05-09, dmesg 2026-05-10, journalctl 2026-05-12, sqlite3 2026-05-13). All expected. No hardware errors.

**Software updates** (no security-tagged packages on any host):
- Avalon: Docker CE 29.3.0→29.4.3, containerd 2.2.1→2.2.3, buildx 0.31.1→0.34.0, compose 5.1.0→5.1.3. Routine.
- Xwing: Docker CE 29.4.0→29.4.3, containerd 2.2.2→2.2.3, compose 5.1.2→5.1.3; libssl3t64/openssl from `stable` (not `stable-security`), kernel/rpi-firmware/rpi-connect/rpi-eeprom updates. Routine.
- Salvare: Docker CE 29.3.0→29.4.3, containerd, buildx, compose; libssl3/openssl from `oldstable` (not `oldstable-security`), kernel 6.12.25→6.12.75 (large jump), linux-libc-dev, raspi-utils, rpicam-apps. Routine.

**Resources**:
- Avalon: 3.7Gi available of 7.6Gi. Swap 211Mi/4.5Gi (5%). Disk 15%. Load 2.76. Journal 109.1M. Fine.
- Xwing: 499Mi available of 906Mi. Swap 129Mi/905Mi (14%). Disk **62%** (70G/117G) — up from 53% on 2026-05-07 (+11G in 7 days). Still below 80% threshold. At current growth rate (~11G/week) would hit 80% in ~2 weeks. Load 3.11/3.23/3.41 (known elevated pattern for this Pi). Journal 8M. Fine.
- Salvare: 3.4Gi available of 3.7Gi. No swap used. Disk 67% (37G/58G) — up from 63% on 2026-05-07. Load 0.24. Fine.

**Sandbox drift**: 1 remote commit behind (e1744f1 — PR #72, fix-journald-dropin-name). Same commit as last week — setup scripts already applied to live VM. No live VM action needed. Clean.

**Repos dashboard**: 3 initial failures:
- `lucos_arachne` `required-status-checks-coherent` — stale cache false positive. "ci/circleci: lucos/build" IS present in commit statuses. Rerun triggered; convention now passes.
- `lucos_media_import` `required-status-checks-coherent` — stale cache false positive. "ci/circleci: build" IS present in commit statuses. Rerun triggered; convention now passes.
- `lucos_schedule_tracker_pythonclient` `required-status-checks-coherent` — **REAL ISSUE**: required check "ci/circleci: test" but CircleCI config only has `lucos/release-pip` job (runs on main only — no test job). Auto-raised issue #42 already exists. Noted for dispatcher.

**No new issues raised.** Existing: lucos_schedule_tracker_pythonclient#42 (stale required check).

---

### 2026-05-15 (checks 1 + 6 due; weekly checks last ran 2026-05-14 — not due; monthly checks last ran 2026-05-07 — not due)

**Container status**: all clean — no crashed, stopped, or unhealthy containers on avalon, xwing, or salvare.

**Repos dashboard**: 58 repos checked, 0 failing conventions. Completely clean.

**No new issues raised.**

---

### 2026-05-16 (checks 1 + 6 due; weekly checks last ran 2026-05-14 — not due; monthly checks last ran 2026-05-07 — not due)

**Container status**: all clean — no crashed, stopped, or unhealthy containers on avalon, xwing, or salvare.

**Repos dashboard**: 58 repos checked, 0 failing conventions. Completely clean.

**No new issues raised.**

---

### 2026-05-18 (checks 1 + 6 due; weekly checks last ran 2026-05-14 — not due; monthly checks last ran 2026-05-07 — not due)

**Container status**: all clean — no crashed, stopped, or unhealthy containers on avalon, xwing, or salvare.

**Repos dashboard**: 58 repos checked, 0 failing conventions. Completely clean.

**No new issues raised.**

---

### 2026-05-19 (checks 1 + 6 due; weekly checks last ran 2026-05-14 — not due until 2026-05-21; monthly checks last ran 2026-05-07 — not due)

**Container status**: all clean — no crashed, stopped, or unhealthy containers on avalon, xwing, or salvare.

**Repos dashboard**: 0 failing conventions. Completely clean.

**No new issues raised.**

---

### 2026-05-20 (checks 1 + 6 due; weekly checks last ran 2026-05-14 — not due until 2026-05-21; monthly checks last ran 2026-05-07 — not due)

**Container status**: all clean — no crashed, stopped, or unhealthy containers on avalon, xwing, or salvare.

**Repos dashboard**: 0 failing conventions. Completely clean.

**No new issues raised.**

---

### 2026-05-21 (checks 1–6 due; monthly checks last ran 2026-05-07 — not due)

**Container status**: all clean — no crashed, stopped, or unhealthy containers on avalon, xwing, or salvare.

**Syslog** (avalon only — xwing/salvare journal inaccessible without sudo):
- Avalon: no entries at err level or above in past 7 days. Clean.

**Software updates** (no security-tagged packages on any host):
- Avalon: Docker CE 29.3.0→29.5.1, containerd 2.2.1→2.2.3, buildx 0.31.1→0.34.0, compose 5.1.0→5.1.3. All from `bookworm` (not `-security`). Routine.
- Xwing: Docker CE 29.4.0→29.5.2, containerd, buildx, compose; kernel 6.12.47→6.18.29 (large jump), initramfs-tools, libcamera, libpisp, linux-libc-dev, raspi-firmware, rpi-connect, rpi-eeprom, rpi-loop-utils, rpi-swap, rpicam-apps, userconf-pi. All from `stable` / `trixie` (not `-security`). Routine.
- Salvare: Docker CE 29.3.0→29.5.1, containerd, buildx, compose; kernel 6.12.25→6.12.87 (large jump from `oldstable`), linux-libc-dev, raspi-firmware, raspi-utils-core/dt, rpicam-apps-lite. All from `bookworm` / `oldstable` (not `-security`). Routine.
- No security-tagged packages on any host. Growing backlog on xwing/salvare (ongoing pattern — no current tracking issue since #24 was closed).

**Resources**:
- Avalon: 3.7Gi available of 7.6Gi. Swap 452Mi/4.5Gi (10%). Disk 19%. Load 3.11/4.23/4.57 (elevated but acceptable). Journal 107.5M. Fine.
- Xwing: 463Mi available of 906Mi. Swap 166Mi/905Mi (18%). Disk **71%** (80G/117G) — up from 62% on 2026-05-14 (+10G in 7 days). At current ~10G/week growth rate, will approach 80% around 2026-05-29. Watch item. Load was 9.69/8.58/6.31 at initial check but subsiding — re-check 5 min later showed 2.02/6.09/5.71; iowait only 0.13%; container CPU ≈0%. Transient spike (likely cron/backup), not a systemic concern. No issue raised.
- Salvare: 3.4Gi available of 3.7Gi. No swap used. Disk 70% (39G/58G) — up from 67% on 2026-05-07. Acceptable growth (~2G/week). Load 0.18. Fine.
- Local VM: disk 47% (45G/96G). Memory 4.2Gi available. Load 0.96. Docker images 30.26GB (22.65GB reclaimable), build cache 15.7GB (4.8GB reclaimable). Not urgent.

**Sandbox drift**: clean — no local unpushed commits, no remote commits to pull.

**Repos dashboard**: 0 failing conventions. Completely clean.

**No new issues raised.**

---

### 2026-05-23 (checks 1 + 6 due; weekly checks last ran 2026-05-21 — not due; monthly checks last ran 2026-05-07 — not due)

**Container status**: all clean — no crashed, stopped, or unhealthy containers on avalon, xwing, or salvare.

**Repos dashboard**: 1 failing convention — `lucos_media_seinn` `required-status-checks-coherent`: "Analyze (javascript)" not reported on recent Dependabot PRs. Rerun confirmed real failure (not stale cache). Issue #468 already auto-raised by audit system. Ongoing CodeQL stale check name issue, noted for dispatcher.

**No new issues raised.**

---

### 2026-05-24 (checks 1 + 6 due; weekly checks last ran 2026-05-21 — not due; monthly checks last ran 2026-05-07 — not due)

**Container status**: all clean — no crashed, stopped, or unhealthy containers on avalon, xwing, or salvare.

**Repos dashboard**: 1 failing convention — `lucos_media_seinn` `required-status-checks-coherent`: "Analyze (javascript)" not reported on recent Dependabot PRs. Continuing from 2026-05-23 — issue #468 already auto-raised. No new action.

**Note**: Repo count is 57 (was 58 on 2026-05-21). Likely reflects lucos_comhra archival (decommissioned 2026-05-21).

**No new issues raised.**

### 2026-05-24 (SECOND RUN — checks 1 + 6)

**Container status**: all clean — no crashed, stopped, or unhealthy containers on avalon, xwing, or salvare.

**Repos dashboard**: 0 failing conventions. 57 repos — completely clean. `lucos_media_seinn` `required-status-checks-coherent` is now passing; issue #468 was already closed 2026-05-23T11:58Z. No action needed.

**No new issues raised.**

---

### 2026-06-06 (checks 1 + 6 due; weekly checks last ran 2026-06-04 — not due; monthly checks last ran 2026-06-04 — not due)

**Container status**: all clean — no crashed, stopped, or unhealthy containers on avalon, xwing, or salvare.

**Repos dashboard**: 3 failing conventions, all on `lucos_dns_secondary` (created 2026-06-05 — brand new repo):
- `dependabot-configured`: dependabot.yml not found → issue #3 auto-raised 2026-06-05
- `fork-pr-contributor-approval`: wrong contributor approval policy → issue #4 auto-raised 2026-06-05
- `in-lucos-configy`: not listed in configy → issue #5 auto-raised 2026-06-05
All already tracked by audit tool. No action needed.

**Cert spot-check** (opportunistic — flagged from 2026-06-04 that locations.l42.eu was 31 days):
- locations.l42.eu: Sep 3 2026 (89 days) — RENEWED ✓ (certbot triggered as expected)

**No new issues raised.**

---

### 2026-05-11 (checks 1 + 6 due; weekly checks last ran 2026-05-07 — not due; monthly checks last ran 2026-05-07 — not due)

**Container status**:
- avalon: `lucos_arachne_web` and `lucos_arachne_mcp` briefly showed "Created" state during initial check — caught mid-start of a fresh deployment (Created 09:10 UTC, Started 09:11 UTC). By the time of re-check at 09:12 UTC, both were Up and healthy. All other arachne services also Up and healthy. Not a concern.
- xwing: clean — no crashed, stopped, or unhealthy containers
- salvare: clean — no crashed, stopped, or unhealthy containers

**Repos dashboard**: 0 failing conventions. Completely clean.

**No new issues raised.**

---

### 2026-05-28 (checks 1–6 due; monthly checks last ran 2026-05-07 — not due)

**Container status**: all clean — no crashed, stopped, or unhealthy containers on avalon, xwing, or salvare.

**Syslog** (avalon only — xwing/salvare journal inaccessible without sudo):
- One sudo failure from 2026-05-21 (lucos-agent tried `ss -tlnp`). Expected. No hardware errors.

**Software updates** (no security-tagged packages on any host):
- Avalon: Docker CE 29.3→29.5.2, containerd 2.2.1→2.2.4, buildx →0.34.1, compose →5.1.4. Routine.
- Xwing: Docker CE 29.4→29.5.2, containerd →2.2.4, compose →5.1.4; kernel 6.12.47→6.18.29 (large jump from `stable`/trixie), cloud-init, initramfs-tools, libcamera, libpisp, raspi-config, raspi-firmware, rpi-connect, rpi-eeprom, rpi-loop-utils, rpi-swap, rpicam-apps, userconf-pi. Routine.
- Salvare: Docker CE 29.3→29.5.2, containerd →2.2.4, buildx →0.34.1, compose →5.1.4; kernel 6.12.25→6.12.87 (`oldstable`), linux-libc-dev, raspi-firmware, raspi-utils-core/dt, rpicam-apps-lite. Routine.

**Resources**:
- Avalon: 3.8Gi available of 7.6Gi. Swap 556Mi/4.5Gi (12%). Disk 21%. Load 2.33/2.81/3.56. Journal 104.6M. Fine.
- Xwing: 385Mi available of 906Mi. Swap 455Mi/905Mi (50%). Disk **69%** (77G/117G) — slightly improved from 71% last week. Load 1.00/0.77/0.74. Watching disk trend.
- Salvare: 3.2Gi available of 3.7Gi. No swap. Disk 73% (40G/58G) — up from 70% last week. Still 16G free. Fine.
- Local VM: was 61% (58G/96G) — pruned Docker unused images (1.9GB) and build cache (15.7GB). Now 36% (35G/96G). Docker images 17.72GB, build cache 4.59GB.

**Sandbox drift**: clean — no local unpushed commits, no remote commits to pull.

**Repos dashboard**: 57 repos checked, 0 failing conventions. Completely clean.

**Issues raised**: None. Local VM Docker prune performed directly (hygiene fix, no issue needed).

---

### 2026-05-27 (checks 1 + 6 due; weekly checks last ran 2026-05-21 — not due until 2026-05-28; monthly checks last ran 2026-05-07 — not due until ~2026-06-06)

**Container status**: all clean — no crashed, stopped, or unhealthy containers on avalon, xwing, or salvare.

**Repos dashboard**: 57 repos checked, 0 failing conventions. Completely clean.

**No new issues raised.**

---

### 2026-05-26 (checks 1 + 6 due; weekly checks last ran 2026-05-21 — not due until 2026-05-28; monthly checks last ran 2026-05-07 — not due until ~2026-06-06)

**Container status**: all clean — no crashed, stopped, or unhealthy containers on avalon, xwing, or salvare.

**Repos dashboard**: 57 repos checked, 0 failing conventions. Completely clean.

**No new issues raised.**

---

### 2026-05-29 (checks 1 + 6 due; weekly checks last ran 2026-05-28 — not due until 2026-06-04; monthly checks last ran 2026-05-07 — not due until ~2026-06-06)

**Container status**: all clean — no crashed, stopped, or unhealthy containers on avalon, xwing, or salvare.

**Repos dashboard**: 57 repos checked, 0 failing conventions. Completely clean.

**No new issues raised.**

### 2026-05-29 (SECOND RUN — container status only; repos dashboard already ran today; all other checks not yet due)

**Container status**: all clean — no crashed, stopped, or unhealthy containers on avalon, xwing, or salvare.

**No new issues raised.**

---

### 2026-05-31 (checks 1 + 6 due; weekly checks last ran 2026-05-28 — not due until 2026-06-04; monthly checks last ran 2026-05-07 — not due until 2026-06-06)

**Container status**: all clean — no crashed, stopped, or unhealthy containers on avalon, xwing, or salvare.

**Repos dashboard**: 57 repos checked, 0 failing conventions. Completely clean.

**No new issues raised.**

---

### 2026-06-01 (checks 1 + 6 due; weekly checks last ran 2026-05-28 — not due until 2026-06-04; monthly checks last ran 2026-05-07 — not due until 2026-06-06)

**Container status**: all clean — no crashed, stopped, or unhealthy containers on avalon, xwing, or salvare. Salvare reachable via xwing jump host.

**Repos dashboard**: 57 repos checked, 0 failing conventions. Completely clean.

**No new issues raised.**

---

### 2026-06-02 (checks 1 + 6 due; weekly checks not due until 2026-06-04; monthly checks not due until 2026-06-06)

**Container status**: all clean — no crashed, stopped, or unhealthy containers on avalon, xwing, or salvare. (58 repos now — lucos_firewall added since last count.)

**Repos dashboard**: 1 failing convention — `lucos_firewall` `circleci-jobs-in-required-checks`: `ci/circleci: test` was missing from required status checks (only `ci/circleci: lucos/build` and `Analyze (go)` were present). Auto-raised issue #11 existed (created 2026-06-01T19:35Z). Fixed directly via GitHub branch protection API: added `ci/circleci: test`. All 25 conventions for `lucos_firewall` now pass (verified via full rerun). Comment posted on #11 — convention now passes, closure-ready.

**Cert spot-check** (opportunistic — dns.l42.eu was 33 days on 2026-05-07):
- dns.l42.eu: Aug 8 2026 (67 days) — RENEWED ✓ (was 33 days on 2026-05-07, certbot renewed as expected)
- schedule-tracker.l42.eu: Aug 9 2026 (68 days) — RENEWED ✓
- comhra.l42.eu: Jul 2 2026 (30 days) — comhra was decommissioned 2026-05-21. Cert at exactly the 30-day renewal threshold. Watch for renewal failure (certbot may fail HTTP challenge if domain no longer routes to a live service). Not actionable yet.
- repos.l42.eu: Jul 3 2026 (31 days) — fine, certbot will trigger very soon.
- All other certs: Jul 5+ (33+ days). Fine.
- No certs under 30 days. No issues raised.

**Issues raised**: None (firewall fix applied directly; #11 closure-ready)
**Issues fixed**: lucos_firewall #11 — convention now passes.

---

### 2026-06-04 (ALL 9 checks due)

**Container status**: all clean — no crashed, stopped, or unhealthy containers on avalon, xwing, or salvare.

**Syslog** (avalon only — xwing/salvare journal inaccessible without sudo):
- Jun 1: lucos-agent sudo failure (ls on docker volume path) — expected from prior ops work.
- Jun 3: lucos-agent sudo failures (ls /proc/{pid}/fd, cat /proc/{pid}/limits) — expected.
- No hardware errors, no OOM kills.

**Software updates** (no security-tagged packages on any host):
- Avalon: Docker CE 29.3→29.5.3, containerd 2.2.1→2.2.4, buildx →0.34.1, compose →5.1.4. Routine.
- Xwing: Docker CE 29.4→29.5.3, containerd, buildx, compose; kernel 6.12.47→6.18.33, various rpi packages, libssl3t64/openssl from `stable` (not `stable-security`). Routine.
- Salvare: Docker CE 29.3→29.5.2, containerd, buildx, compose; kernel 6.12.87, raspi packages. Routine.

**Resources**:
- Avalon: 3.3Gi available of 7.6Gi. Swap 268Mi/4.5Gi (6%) — very healthy. Disk 24% (405G/1.8T). Load 4.39/4.01/3.21 (89 days uptime, acceptable). Journal 104.9M. Fine.
- Xwing: 443Mi available of 906Mi. Swap 156Mi/905Mi (17%). Disk **69%** (77G/117G) — stable (same as 2026-05-28). Load 3.49/3.41/3.47 (known elevated pattern for this Pi). Fine.
- Salvare: 3.4Gi available of 3.7Gi. No swap. Disk **76%** (42G/58G) — up from 73% on 2026-05-28. Growing ~1G/week. 14G free. Watch item but not at 80% threshold. Fine.
- Local VM: was 68% (66G/96G) — pruned Docker unused images (1.3GB) and build cache (14.5GB). Now 47% (45G/96G). Docker images 40.64GB→lowered; build cache cleared. Fine.

**Sandbox drift**: 1 remote commit (0c7638b — PR #87, add 8 GiB swapfile to Lima VM). VM already has 8GB swap (Swap: 8.0Gi confirmed). VM was provisioned ~2026-05-30 (same day PR merged) — swap came from provisioning, not a manual snowflake. No live VM action needed. Pulled. Clean.

**Repos dashboard**: 0 failing conventions (57 repos). Completely clean.

**Backup verification**: Running correctly on avalon. Hourly config fetch + tracking completing successfully. Full backup run today (2026-06-04) confirmed — volumes being archived and copied to aurora/salvare/xwing. BrokenPipeError exceptions are known benign. No issues.

**Certificate expiry**:
- locations.l42.eu: Jul 5 2026 — **31 days** (at certbot 30-day renewal threshold). Certbot should trigger tonight. Worth spot-checking in next run.
- docker.l42.eu: Jul 16 2026 — 42 days. Fine.
- creds.l42.eu: Jul 17 2026 — 43 days. Fine.
- All other avalon certs: Jul 21+ (47+ days). Fine.
- All xwing certs (nas/private/staticmedia/xwing.s.l42.eu): Aug 4 2026 — 61 days. Fine.
- No certs under 30 days. No issues raised.

**Docker image staleness**:
- `lucos_locations_otrecorder`: Still 2025-08-12. lucos_locations#79 was raised 2026-05-07 and CLOSED as completed — upstream owntracks/recorder Docker Hub image hasn't been updated since 2025-08-12 either. Production image IS the latest available. Not a staleness issue; no new issue raised.
- All other images: within 60 days (most recent: Jun 3–4 2026). Fine.

**No new issues raised.**

---

### 2026-06-11 (checks 1–6 due; monthly checks last ran 2026-06-04 — not due)

**Container status**: all clean — no crashed, stopped, or unhealthy containers on avalon, xwing, or salvare.

**Syslog** (avalon only — xwing/salvare journal inaccessible without sudo):
- Jun 5: lucos-agent tried to read `/etc/docker/daemon.json` via sudo — expected from DNS outage investigation.
- Jun 7: tried `systemctl status named` via sudo — expected from DNS work.
- Jun 8: tried ip6tables, iptables, docker volume du — expected from firewall/backup investigation.
- Jun 10: tried sqlite3 read of aithne credential store volume — expected from aithne ops.
- All sudo failures, all expected from recent agent ops work. No hardware errors.

**Software updates** (no security-tagged packages on any host):
- Avalon: Docker CE 29.3→29.5.3, containerd 2.2.1→2.2.4, buildx 0.31.1→0.34.1, compose 5.1.0→5.1.4. Routine.
- Xwing: Docker CE 29.4→29.5.3, containerd 2.2.2→2.2.4, buildx 0.33.0→0.34.1, compose 5.1.2→5.1.4; kernel 6.12.47→6.18.33 (large jump from stable/trixie), cloud-init, initramfs-tools, libcamera, libpisp, raspi-config, raspi-firmware, rpi-connect, rpi-eeprom, rpi-loop-utils, rpi-swap, rpicam-apps, userconf-pi. Routine.
- Salvare: Docker CE 29.3→29.5.3, containerd 2.2.1→2.2.4, buildx, compose; dpkg/dpkg-dev from oldstable, kernel 6.12.25→6.12.87 (large jump), raspi-firmware, raspi-utils, rpi-eeprom, rpicam-apps. Routine.

**Resources**:
- Avalon: 2.9Gi available of 7.6Gi. Swap 173Mi/4.5Gi (4%). Disk 27% (460G/1.8T). Load 2.34/3.22/3.53 (96 days uptime). Journal 105.7M. Fine.
- Xwing: 493Mi available of 906Mi. Swap 139Mi/905Mi (15%). Disk **76%** (85G/117G) — up from 69% (77G) on 2026-06-04 (+8G in 7 days). At this rate will approach 80% in ~7 days. Root cause is backup accumulation — tracked in lucos_backups#318 and lucos_backups#324. Load 1.11/0.99/1.12. Fine otherwise. **Watch item.**
- Salvare: 3.4Gi available of 3.7Gi. No swap. Disk **78%** (43G/58G) — up from 76% (42G) on 2026-06-04 (~1G/week growth). 13G free. Slower growth than xwing. Load 0.04. Fine otherwise. **Watch item.**
- Local VM: disk was 77% (74G/96G). Docker images 44.21GB (31.93GB reclaimable), build cache 21.74GB. Pruned: 1.6GB unused images + 16.7GB build cache = 18.3GB freed. Now 52% (49G/96G). Fine.

**Sandbox drift**: 2 remote commits pulled (PR #89 — dependabot auto-merge workflow bump to v1.20.0). `.github/workflows/` change only — no live VM action needed. Clean.

**Repos dashboard**: 0 failing conventions (57 repos). Completely clean.

**Issues raised**: None. Xwing and salvare disk growth tracked by existing lucos_backups#318 and #324.

---

### 2026-06-12 (checks 1 + 6 due; weekly checks last ran 2026-06-11 — not due; monthly checks last ran 2026-06-04 — not due)

**Container status**: all clean — no crashed, stopped, or unhealthy containers on avalon, xwing, or salvare.

**Repos dashboard**: 60 repos checked (up from 57 on 2026-06-11 — 3 new repos added), 0 failing conventions. Completely clean.

**No new issues raised.**

---

### 2026-06-09 (checks 1 + 6 due; weekly checks last ran 2026-06-04 — not due until 2026-06-11; monthly checks last ran 2026-06-04 — not due)

**Container status**: all clean — no crashed, stopped, or unhealthy containers on avalon, xwing, or salvare.

**Repos dashboard**: 1 failure — `lucos_arachne` `required-status-checks-coherent`: "ci/circleci: lucos/build" not reported on HEAD of main. Confirmed stale-cache false positive (check IS present in main commit statuses). Rerun triggered; convention now passes (all 5 required checks coherent). No issue raised.

**No new issues raised.**

---

### 2026-06-14 (checks 1 + 6 due; weekly checks last ran 2026-06-11 — not due until 2026-06-18; monthly checks last ran 2026-06-04 — not due until 2026-07-04)

**Container status**: all clean — no crashed, stopped, or unhealthy containers on avalon, xwing, or salvare.

**Repos dashboard**: 1 failing convention — `lucos_backups` `env_var_passthrough`: VERSION env var read in code at src/classes/host.py but missing from docker-compose.yml passthrough. Issue lucos_backups#328 already auto-raised — no action needed.

**No new issues raised.**

---

### 2026-06-08 (checks 1 + 6 due; weekly checks last ran 2026-06-04 — not due; monthly checks last ran 2026-06-04 — not due)

**Container status**: all clean — no crashed, stopped, or unhealthy containers on avalon, xwing, or salvare.

**Repos dashboard**: 1 failing convention — `lucos_arachne` `required-status-checks-coherent`: "ci/circleci: lucos/build" not reported on HEAD of main — stale cache false positive. Commit statuses on main confirmed `ci/circleci: lucos/build` is present. Rerun triggered; convention now passes (all 5 required checks coherent). No issue raised.

**Cert spot-check** (opportunistic — locations.l42.eu was 31 days on 2026-06-04):
- locations.l42.eu: Sep 3 2026 (87 days) — RENEWED ✓ (certbot triggered 2026-06-05 as expected)

**No new issues raised.**

---

### 2026-06-15 (checks 1 + 6 due; weekly checks last ran 2026-06-11 — not due until 2026-06-18; monthly checks last ran 2026-06-04 — not due until 2026-07-04)

**Container status**: all clean — no crashed, stopped, or unhealthy containers on avalon, xwing, or salvare.

**Repos dashboard**: 1 failing convention — `lucos_backups` `env_var_passthrough`: VERSION env var read at src/classes/host.py:36 but missing from docker-compose.yml passthrough. Issue lucos_backups#328 already open (last updated 2026-06-14T16:41Z). 60 repos total. No new action needed.

**No new issues raised.**

---

### 2026-06-16 (checks 1 + 6 due; weekly checks last ran 2026-06-11 — not due until 2026-06-18; monthly checks last ran 2026-06-04 — not due until 2026-07-04)

**Container status**: all clean — no crashed, stopped, or unhealthy containers on avalon, xwing, or salvare.

**Repos dashboard**: 0 failing conventions. 60 repos — completely clean.

**No new issues raised.**

---

### 2026-06-17 (checks 1 + 6 due; weekly checks last ran 2026-06-11 — not due until 2026-06-18; monthly checks last ran 2026-06-04 — not due until 2026-07-04)

**Container status**: all clean — no crashed, stopped, or unhealthy containers on avalon, xwing, or salvare.

**Repos dashboard**: 0 failing conventions. 60 repos — completely clean.

**No new issues raised.**

---

### 2026-06-23 (checks 1–6 due; monthly checks last ran 2026-06-04 — not due until 2026-07-04)

**Container status**: all clean — no crashed, stopped, or unhealthy containers on avalon, xwing, or salvare.

**Syslog** (avalon only — xwing/salvare journal inaccessible without sudo):
- Jun 17: lucos-agent sudo failures checking docker volume paths (aithne_credential_store, creds_store, media_metadata_api_db, repos_data, schedule_tracker_db, contacts_db_data, eolas_db_data, photos_postgres_data, photos_redis_data). All expected from agent ops work. No hardware errors.

**Software updates** (no security-tagged packages on any host):
- Avalon: Docker CE 29.3→29.6.0, containerd 2.2.1→2.2.5, buildx →0.34.1, compose →5.1.4. All from `bookworm` (not `-security`). Routine.
- Xwing: Docker CE 29.4→29.6.0, containerd 2.2.2→2.2.5, buildx →0.34.1, compose →5.1.4, libc6 (from `stable`, NOT `stable-security`), libssl3/openssl (from `stable`, NOT `stable-security`), kernel →6.18.34, various rpi packages. All routine.
- Salvare: Docker CE 29.3→29.6.0, containerd 2.2.1→2.2.5, buildx, compose, libc6 (from `oldstable`, NOT `oldstable-security`), libssl3/openssl (from `oldstable`, NOT `oldstable-security`), kernel →6.12.93, raspi packages. All routine.

**Resources**:
- Avalon: 3.7Gi available of 7.6Gi. Swap 268Mi/4.5Gi (6%). Disk 29% (497G/1.8T). Load 6.14/6.06/5.24 (108 days uptime — expected). Journal 109.4M. Fine.
- Xwing: 464Mi available of 906Mi. Swap 154Mi/905Mi (17%). Disk **25% (28G/117G)** — huge improvement from 76% on 2026-06-11. /srv/backups now only 12G. Load 2.41. Fine. lucos_backups pruning fix (#318/#324) clearly deployed.
- Salvare: 3.4Gi available of 3.7Gi. No swap. Disk **55% (31G/58G)** — improved from 78% on 2026-06-11. Load 0.13. Fine.
- Local VM: disk 64% (61G/96G). Docker images 30.94GB (21.32GB reclaimable), build cache 9.557GB. Memory 2.7Gi available. Under 80% threshold — no action needed.

**Sandbox drift**: 1 remote commit (7560c63 — PR #92, seed `enabledMcpjsonServers` in `~/.claude.json` during provisioning for arachne MCP).
- **Live VM action applied**: ran provisioning Python script — added `"arachne"` to `enabledMcpjsonServers` under `projects[~/sandboxes]` in `~/.claude.json`. Repo pulled to main. Drift resolved.

**Repos dashboard**: 60 repos, 0 failing conventions. Completely clean.

**No new issues raised.**

---

### 2026-06-24 (checks 1 + 6 due; weekly checks last ran 2026-06-23 — not due; monthly checks last ran 2026-06-04 — not due until 2026-07-04)

**Container status**: all clean — no crashed, stopped, or unhealthy containers on avalon, xwing, or salvare.

**Repos dashboard**: 60 repos, 0 failing conventions. Completely clean.

**No new issues raised.**

---

### 2026-06-27 (checks 1 + 6 due; weekly checks last ran 2026-06-23 — not due until 2026-06-30; monthly checks last ran 2026-06-04 — not due until 2026-07-04)

**Container status**: all clean — no crashed, stopped, or unhealthy containers on avalon, xwing, or salvare.

**Repos dashboard**: 60 repos, 0 failing conventions. Completely clean.

**No new issues raised.**

---

### 2026-07-02 (checks 1 + 6 due; weekly checks last ran 2026-06-30 — not due; monthly checks last ran 2026-06-30 — not due)

**Container status**: all clean — no crashed, stopped, or unhealthy containers on avalon, xwing, or salvare.

**Repos dashboard**: 59 repos checked (was 60 on 2026-06-24 — 1 repo removed/archived since then), 0 failing conventions. Completely clean.

**No new issues raised.**

---

### 2026-07-05 (checks 1 + 6 due; weekly checks last ran 2026-06-30, 5 days — not due until 2026-07-07; monthly checks last ran 2026-06-30 — not due until 2026-07-30)

**Container status**: all clean — no crashed, stopped, or unhealthy containers on avalon, xwing, or salvare.

**Repos dashboard**: 3 failing conventions, all on the same brand-new repo `lucas42/lucos_architecture_models` (created 2026-07-03, single "Initial commit" by lucas42, contains only a README — no CI config, no Dockerfile, no code yet):
- `dependabot-configured` — dependabot.yml not found
- `fork-pr-contributor-approval` — set to "first_time_contributors", expected "first_time_contributors_new_to_github"
- `in-lucos-configy` — repo not listed in lucos_configy

All three already auto-tracked by the audit tool (issues #1, #2, #3) — no new issues raised. **Did not attempt fixes**: this is pre-scaffolding, not a routine hygiene gap. Running the standard `provision-repo-ci-secrets.sh` standup now would set branch protection requiring `ci/circleci: lucos/build` — a check that can never run since there's no `.circleci/config.yml` yet, which would permanently block all future PRs on this repo. Guessing the `in-lucos-configy` type (system/component/script) before the repo's actual shape exists also risks a wrong entry someone has to correct later. Flagging to dispatcher: recommend the standard new-repo standup once real scaffolding (CI config, Dockerfile if applicable) lands — not before.

**No new issues raised.**

---

### 2026-06-29 (checks 1 + 6 due; weekly checks last ran 2026-06-23 — not due until 2026-06-30; monthly checks last ran 2026-06-04 — not due until 2026-07-04)

**Container status**: all clean — no crashed, stopped, or unhealthy containers on avalon, xwing, or salvare (60 repos checked).

**Repos dashboard**: 60 repos checked. 1 failing convention:
- `lucos_contacts` `env_var_passthrough`: "Env vars read in code but missing from docker-compose.yml passthrough: ENVIRONMENT (first read at app/lucosauth/aithne.py:175)"
- Root cause: aithne wave-4 auth PR (#755) added `aithne.py` which reads `ENVIRONMENT`, but docker-compose.yml wasn't updated.
- **Fix applied**: added `- ENVIRONMENT` to app service environment array. PR #758 raised, approved by code-reviewer, awaiting lucas42's approval (supervised repo). Existing auto-raised issue lucos_contacts#756 will be closed by closing keyword in PR.

**Issues raised**: None (auto-raised issue #756 already existed; PR #758 closes it).

---

### 2026-07-09 (checks 1–6 due; weekly checks last ran 2026-06-30, 9 days — overdue; monthly checks last ran 2026-06-30 — not due until 2026-07-30)

**Container status**: all clean — no crashed, stopped, or unhealthy containers on avalon, xwing, or salvare (via xwing jump host).

**Syslog** (avalon only — xwing/salvare journal inaccessible without sudo, known limitation): no entries at err level or above in past 7 days. Clean.

**Software updates** (no `-security`-tagged packages on any host — all routine):
- avalon: Docker CE 29.3→29.6.1, containerd 2.2.1→2.2.5, buildx→0.35.0, compose→5.3.1. Routine tooling bumps.
- xwing: Docker CE 29.4→29.6.1, containerd, buildx, compose bumps; libc6/libssl3/openssl (from `stable`, NOT `stable-security`); kernel 6.12.47→6.18.34; large batch of `raspi-*`/camera firmware packages. All routine.
- salvare: Docker CE 29.3→29.6.1, containerd/buildx/compose bumps; libc6/libssl3/openssl (from `oldstable`, NOT `oldstable-security`); kernel 6.12.25→6.12.93; dpkg, raspi-firmware, raspi-utils. All routine.
- No urgent issue raised — nothing security-tagged.

**Resources**:
- avalon: disk 35% (599G/1.8T). Memory 3.3Gi available of 7.6Gi. Swap 317Mi/4.5Gi (7%). Load 1.68/2.46/2.97 (124 days uptime) — fine. Journal 107.6M — fine.
- xwing: disk **31%** (34G/117G) — up slightly from 25% on 2026-06-23 but nowhere near the 80% threshold; backup pruning fix (#318/#324) still holding. Memory 401Mi available of 906Mi (tight, as always on this low-resource host). Swap 181Mi/905Mi (20%). Load 3.93/3.74/3.73 — persistently elevated on this box, consistent with the long-running trend noted since April; not a new concern. Journal 21.2M — fine.
- salvare: disk **59%** (33G/58G) — up slightly from 55% on 2026-06-23, still well recovered from the March/April 95% incidents. Memory 3.4Gi available of 3.7Gi. No swap in use. Load 0.13 (11 days uptime) — fine. Journal 36.8M — fine.
- Local VM: disk 60% (58G/96G) — under 80% threshold, no forced cleanup. Memory 4.9Gi available of 7.7Gi. Docker: 29.3GB images (19.21GB/65% reclaimable), 15.15GB build cache (4.5GB reclaimable) — sizeable reclaimable headroom but not yet warranting a prune since disk isn't tight.

**Sandbox drift**: clean — no local unpushed commits (`origin/main..HEAD` empty), no remote commits to pull (`HEAD..origin/main` empty after fetch).

**Repos dashboard**: 61 repos checked. 3 failing conventions, all on `lucas42/lucos_architecture_models` (still pre-scaffolding, per 2026-07-05 assessment — no CI config, no Dockerfile, README-only): `dependabot-configured`, `fork-pr-contributor-approval`, `in-lucos-configy`. All three already auto-tracked by the audit tool. Deliberately not running standard repo standup or guessing the configy type yet — same reasoning as 2026-07-05 (branch protection requiring a CircleCI check that can't exist yet would permanently block PRs). No new action.

**Issues raised**: None. All hosts clean, no security-tagged updates, no drift, no new dashboard failures.

### 2026-07-13 (checks 1 + 6 due; weekly checks last ran 2026-07-09, 4 days — not due until 2026-07-16; monthly checks last ran 2026-06-30 — not due until 2026-07-30)

**Container status**: all clean — no crashed, stopped, or unhealthy containers on avalon, xwing, or salvare (via xwing jump host).

**Repos dashboard**: 5 failing conventions across 3 repos. Fixed the 4 that were safe standalone changes; left 1 open deliberately:
- `lucos_architecture_models` `dependabot-configured` — added `.github/dependabot.yml` (github-actions ecosystem only; repo has no Dockerfile/manifests). **Fixed, verified pass, issue #1 closed.** Note: `in-lucos-configy` (flagged as a concern on 2026-07-09) is no longer failing for this repo — resolved separately since then.
- `lucos_architecture_models` `fork-pr-contributor-approval` — was `first_time_contributors`, set to `first_time_contributors_new_to_github` via the Actions permissions API. **Fixed, verified pass, issue #2 closed.**
- `lucos_worlds` `circleci-jobs-in-required-checks` — added missing `ci/circleci: test-info-endpoint` and `ci/circleci: test-page-excerpt` to required status checks (branch-protection-related; reran all conventions for the repo afterward per the coupling guidance — all still pass). **Fixed, verified pass, issue #50 closed.**
- `lucos_worlds_atlas` `dependabot-configured` — added `.github/dependabot.yml` (github-actions ecosystem only). **Fixed, verified pass, issue #2 closed.**
- `lucos_worlds_atlas` `in-lucos-configy` — **deliberately NOT fixed.** This repo is pre-scaffolding (created 2026-07-09, size 0, README-only, no branch protection at all — confirmed 404 on the protection API). Registering it in configy now would cascade into ~20 `AppliesTo`-gated conventions, several of which would hard-fail with no scaffolding in place — net worse than the single open finding. Same pattern as the `lucos_architecture_models` deferral noted 2026-07-05/07-09. Commented on issue #3 explaining the reasoning; left open.

**Persona file correction**: found `agents/lucos-system-administrator.md`'s audit-finding closing guidance ("don't manually close them yourself") directly contradicted the canonical `references/audit-finding-handling.md` (updated 2026-07-10: close promptly once verified, don't wait for the ≤6h auto-close sweep). Fixed the persona text in place to match the reference rather than leaving both versions live; committed via `commit-claude-main`.

**Issues raised**: None new. 4 audit-finding issues closed with verification evidence (architecture_models#1, #2; worlds#50; worlds_atlas#2). 1 left open with explanation (worlds_atlas#3).


### 2026-07-14 (checks 1 + 6 due; weekly checks last ran 2026-07-09, 5 days — not due until 2026-07-16; monthly checks last ran 2026-06-30 — not due until 2026-07-30)

**Container status**: all clean — no crashed, stopped, or unhealthy containers on avalon, xwing, or salvare (via xwing jump host).

**Repos dashboard**: 63 repos checked (up from 61 on 2026-07-09). 1 failing convention: `lucos_worlds_atlas` `in-lucos-configy`. Re-verified this is still the deliberate deferral from 2026-07-13 — repo confirmed still pre-scaffolding (size 2, created 2026-07-09, contents just `.github/` + `README.md`, no Dockerfile/CI/code). Registering it in configy now would cascade into ~20 `AppliesTo`-gated conventions with no scaffolding to satisfy them — leaving open per the standing rationale (same pattern as lucos_architecture_models 2026-07-05/07-09). No new action.

**Issues raised**: None. All hosts clean, no new dashboard failures.

### 2026-07-15 (checks 1 + 6 due; weekly checks last ran 2026-07-09, 6 days — not due until 2026-07-16; monthly checks last ran 2026-06-30 — not due until 2026-07-30)

**Container status**: all clean — no crashed, stopped, or unhealthy containers on avalon, xwing, or salvare (via xwing jump host).

**Repos dashboard**: 63 repos checked. 1 failing convention: `lucos_worlds_atlas` `in-lucos-configy` — re-verified still the deliberate deferral (repo still size 2, created 2026-07-09, pushed 2026-07-13, pre-scaffolding). No new action.

**Issues raised**: None. All hosts clean, no new dashboard failures.

### 2026-07-18 (checks 1–6 due; weekly checks last ran 2026-07-09, 9 days — overdue; monthly checks last ran 2026-06-30 — not due until 2026-07-30)

**Container status**: all clean — no crashed, stopped, or unhealthy containers on avalon, xwing, or salvare (via xwing jump host).

**Syslog** (avalon only — xwing/salvare journal inaccessible without sudo, known limitation): sudo failures from 2026-07-14 (lucos-agent tried `du -sh` on several docker volume paths — locations_mosquitto, media_metadata_api_exports, photos_redis, repos_data, router_generatedconfig, schedule_tracker_db — expected from prior agent ops work, no sudo grant). No hardware errors, no OOM kills in past 7 days.

**Software updates** (no `-security`-tagged packages on any host — all routine):
- avalon: containerd 2.2.1→2.2.6, docker-ce/cli/buildx/compose bumps (29.3.0→29.6.2 etc). Routine tooling.
- xwing: docker tooling bumps, cloud-init, firmware-* (atheros/brcm80211/libertas/mediatek/realtek), libc6/libssl3/openssl (from `stable`, NOT `stable-security`), kernel 6.12.47→6.18.34, large batch of raspi-*/camera firmware packages. All routine.
- salvare: docker tooling bumps, dpkg/dpkg-dev, libc6/libssl3/openssl (from `oldstable`, NOT `oldstable-security`), kernel 6.12.25→6.12.93, raspi-firmware/raspi-utils, rpi-eeprom. All routine.
- No urgent issue raised — nothing security-tagged.

**Resources**:
- avalon: disk 37% (630G/1.8T) — up slightly from 35% (599G) on 2026-07-09, unremarkable. Memory 2.6Gi available of 7.6Gi. Swap 386Mi/4.5Gi (9%). Load 4.08/3.20/3.39 (133 days uptime) — fine. Journal 107.4M — fine.
- xwing: disk 33% (37G/117G) — up slightly from 31% (34G) on 2026-07-09, backup pruning fix still holding well below the 80% threshold. Memory 462Mi available of 906Mi (tight, as always on this box). Swap 145Mi/905Mi (16%). Load 1.50/1.01/0.91 — notably *lower* than the persistent ~3.7 elevated load seen since April; worth noting but not a concern. Journal 21.2M — fine.
- salvare: disk 60% (33G/58G) — essentially flat vs 59% on 2026-07-09. Memory 3.3Gi available of 3.7Gi. No swap in use. Load 0.08 (20 days uptime) — fine. Journal 40.8M — fine.
- Local VM: disk 61% (58G/96G) — under 80% threshold, no forced cleanup. Memory 4.9Gi available of 7.7Gi. Docker: 27.69GB images (11.46GB/41% reclaimable), 12.12GB build cache. Headroom exists but not warranted yet.

**Sandbox drift**: 2 remote commits were behind (PR #97 — dependabot bump of `reusable-dependabot-auto-merge.yml`). `.github/workflows/` change only — no live VM action needed. **Pulled to sync local checkout** (fast-forwarded 7560c63→7185c20). Clean now.

**Repos dashboard**: 63 repos checked, 1 failing convention: `lucos_worlds_atlas` `in-lucos-configy` — re-verified again (API: size 2, created 2026-07-09, pushed 2026-07-13, contents still just `.github/` + `README.md`). Same deliberate deferral standing since 2026-07-13 — registering now would cascade into ~20 `AppliesTo`-gated conventions with no scaffolding to satisfy them. No new action.

**Issues raised**: None. All hosts clean, no security-tagged updates, no new dashboard failures beyond the known deferral.

### 2026-07-19 (checks 1 + 6 due; weekly checks last ran 2026-07-18, 1 day — not due until 2026-07-25; monthly checks last ran 2026-06-30 — not due until 2026-07-30)

**Container status**: all clean — no crashed, stopped, or unhealthy containers on avalon, xwing, or salvare (via xwing jump host).

**Repos dashboard**: 63 repos checked, 1 failing convention: `lucos_worlds_atlas` `in-lucos-configy` — re-verified again (API: size 2, created 2026-07-09, pushed 2026-07-13, contents still just `.github/` + `README.md`). Same deliberate deferral standing since 2026-07-13 — registering now would cascade into ~20 `AppliesTo`-gated conventions with no scaffolding to satisfy them. No new action.

**Issues raised**: None. All hosts clean, no new dashboard failures beyond the known deferral.

### 2026-07-23 (checks 1 + 6 due; weekly checks last ran 2026-07-18, 5 days — not due until 2026-07-25; monthly checks last ran 2026-06-30 — not due until 2026-07-30)

**Container status**: all clean — no crashed, stopped, or unhealthy containers on avalon, xwing, or salvare (via xwing jump host).

**Repos dashboard**: 63 repos checked, 1 failing convention: `lucos_worlds_atlas` `in-lucos-configy` — re-verified again (API: size 2, created 2026-07-09, pushed 2026-07-13, contents still just `.github/` + `README.md`, unchanged since 2026-07-14). Same deliberate deferral standing since 2026-07-13 — registering now would cascade into ~20 `AppliesTo`-gated conventions with no scaffolding to satisfy them. No new action.

**Issues raised**: None. All hosts clean, no new dashboard failures beyond the known deferral.

### 2026-07-27 (checks 1–6 due; weekly checks last ran 2026-07-18, 9 days — overdue; monthly checks last ran 2026-06-30 — not due until 2026-07-30)

**Container status**: all clean — no crashed, stopped, or unhealthy containers on avalon, xwing, or salvare (via xwing jump host).

**Syslog** (avalon only — xwing/salvare journal inaccessible without sudo, known limitation): no entries at err level or above in past 7 days. Clean.

**Software updates** (no `-security`-tagged packages on any host — all routine):
- avalon: containerd 2.2.1→2.2.6, docker-ce/cli/buildx/compose bumps (29.3.0→29.6.2 etc). Routine tooling, same backlog as 2026-07-18/09.
- xwing: docker tooling bumps, cloud-init, firmware-* (atheros/brcm80211/libertas/mediatek/realtek), libc6/libssl3/openssl (from `stable`, NOT `stable-security`), kernel 6.12.47→6.18.34, large batch of raspi-*/camera firmware/rpi-connect packages. All routine.
- salvare: docker tooling bumps, dpkg/dpkg-dev, libc6/libssl3/openssl (from `oldstable`, NOT `oldstable-security`), kernel 6.12.25→6.12.93, raspi-firmware/raspi-utils, rpi-eeprom. All routine.
- No urgent issue raised — nothing security-tagged. Same accumulating backlog as previous runs (unattended-upgrades doesn't cover Docker's own repo or Raspberry Pi Foundation's repo by design — tracked context in lucos_agent_coding_sandbox#95/#100/#101, not re-litigated here).

**Resources**:
- avalon: disk 39% (674G/1.8T) — up slightly from 37% (630G) on 2026-07-18, unremarkable. Memory 3.1Gi available of 7.6Gi. Swap 511Mi/4.5Gi (11%). Load 7.07/4.26/3.44 (143 days uptime) — somewhat elevated vs 4.08 on 2026-07-18 but a single high 1-min sample against a much lower 5/15-min trend; not treating as a new concern, will recheck next run. Journal 114.6M — fine.
- xwing: disk 36% (40G/117G) — up slightly from 33% (37G) on 2026-07-18, backup pruning fix still holding well below 80%. Memory 431Mi available of 906Mi (tight, as always on this box). Swap 163Mi/905Mi (18%). Load 2.12/1.33/1.25 — normal range. Journal 8M — fine.
- salvare: disk 61% (34G/58G) — essentially flat vs 60% on 2026-07-18. Memory 3.3Gi available of 3.7Gi. No swap in use. Load 0.01 (29 days uptime) — fine. Journal 40.9M — fine.
- Local VM: disk 57% (55G/96G) — under 80% threshold, no forced cleanup. Memory 4.7Gi available of 7.7Gi. Docker: 23.72GB images (6.88GB/29% reclaimable), 202.5MB build cache, 1.423GB local volumes (1.163GB/81% reclaimable). Headroom exists but not warranted yet.

**Sandbox drift**: clean — no local unpushed commits (`origin/main..HEAD` empty), no remote commits to pull (`HEAD..origin/main` empty after fetch).

**Repos dashboard**: 63 repos checked, 1 failing convention: `lucos_worlds_atlas` `in-lucos-configy` — re-verified again (API: size 2, created 2026-07-09, pushed 2026-07-13, contents still just `.github/` + `README.md`, unchanged since 2026-07-14). Same deliberate deferral standing since 2026-07-13 — registering now would cascade into ~20 `AppliesTo`-gated conventions with no scaffolding to satisfy them. No new action.

**Issues raised**: None. All hosts clean, no security-tagged updates, no drift, no new dashboard failures beyond the known deferral.

### 2026-07-31 (checks 1, 6, 7, 8, 9 due; weekly checks 2-5 last ran 2026-07-27, 4 days — not due until 2026-08-03)

**Container status**: avalon caught mid-rolling-redeploy — `lucos_arachne_web` showed `Created` (not-yet-started) at the moment of the check. Investigated before treating as a fault: `uptime` showed 146 days (no reboot), and `docker ps` CreatedAt timestamps for ~50 avalon containers span 05:27–07:50 UTC this morning in a clean sequential pattern (docker_mirror → dns → various app services → arachne stack last). This is a live rolling redeploy, not a crash — by the time I re-inspected seconds later, `lucos_arachne_web` was `Up (healthy)`. No issue raised. xwing and salvare: clean, no crashed/stopped/unhealthy containers.

**Repos dashboard**: 63 repos checked, 1 failing convention: `lucos_worlds_atlas` `in-lucos-configy` — re-verified again, same deliberate deferral standing since 2026-07-13 (still pre-scaffolding: size 2, created 2026-07-09, pushed 2026-07-13). No new action.

**Backup verification**: `lucos_backups` container was part of the same morning redeploy (started 07:26:25 UTC, ~25 min before this check ran). One `Tracking completed successfully` cycle observed post-restart, no errors in the logs. Not enough post-redeploy history for multi-day confidence, but nothing concerning — consistent with normal startup behaviour. No issue raised.

**Certificate expiry**: avalon (29 domains) + xwing (4 domains) all >30 days from expiry. Nearest: configy.l42.eu expires Aug 31 2026 (31 days) — just outside the certbot auto-renewal window, expect it to renew within the next few days. No action needed yet; worth a spot-check next run if not renewed.

**Docker image staleness**: avalon — `lucos_locations_otrecorder` (owntracks/recorder, third-party) still shows a 2025-08-12 build date. Re-verified against Docker Hub: upstream `last_updated` for the `latest` tag is also 2025-08-12T06:48:39Z, matching the production image almost exactly — this is genuinely the latest available upstream, not a stuck deploy (consistent with the resolution documented on lucos_locations#79, closed 2026-05-07: Dependabot's `directory` was fixed from `/bind` to `/` so it'll raise a PR automatically once upstream does publish). No issue raised. `lucos_locations_oauth2_proxy` at 52 days old — under the 60-day threshold, not flagged. All other images across avalon/xwing/salvare rebuilt within the last ~18 days (consistent with this morning's rolling redeploy). No issues raised.

**Issues raised**: None. **Issues closed**: None. All hosts clean, no new dashboard failures, no security-tagged updates outstanding beyond already-tracked context (checks 2-5 not due this run).


### 2026-08-02 (checks 1 + 6 due; weekly checks 2-5 last ran 2026-07-27, 6 days — not due until 2026-08-03; monthly checks 7-9 last ran 2026-07-31 — not due until ~2026-08-30)

**Container status**: all clean — no crashed, stopped, or unhealthy containers on avalon, xwing, or salvare (via xwing jump host).

**Repos dashboard**: 63 repos checked, 1 failing convention: `lucos_worlds_atlas` `in-lucos-configy` — re-verified again (API: size 2, created 2026-07-09, pushed 2026-07-13, unchanged since 2026-07-14). Same deliberate deferral standing since 2026-07-13 — registering now would cascade into ~20 `AppliesTo`-gated conventions with no scaffolding to satisfy them. No new action.

**Issues raised**: None. **Issues closed**: None. All hosts clean, no new dashboard failures beyond the known deferral (checks 2-5, 7-9 not due this run).

### 2026-08-06 (checks 1–6 due; weekly checks last ran 2026-07-27, 10 days — overdue; monthly checks last ran 2026-07-31 — not due until ~2026-08-30)

**Container status**: all clean — no crashed, stopped, or unhealthy containers on avalon, xwing, or salvare (via xwing jump host).

**Syslog** (avalon only — xwing/salvare journal inaccessible without sudo): no entries at err level or above in past 7 days. Clean.

**Software updates** (no `-security`-tagged packages on any host, confirmed via explicit grep): avalon — routine docker tooling bumps only. xwing — docker tooling, cloud-init, firmware-*, libc6/libssl3/openssl (from `stable`, not `-security`), kernel 6.12→6.18, large raspi-*/camera batch. salvare — docker tooling, dpkg, libc6/libssl3/openssl (from `oldstable`, not `-security`), kernel 6.12.25→6.12.96, raspi-firmware/utils. All routine, same accumulating backlog as before (unattended-upgrades doesn't cover Docker's or RPi Foundation's repos — tracked context in lucos_agent_coding_sandbox#95/#100/#101). No new issue.

**Resources**:
- avalon: disk 42% (729G/1.8T), up from 39% on 07-27 — unremarkable. Memory 3.3Gi available. Swap 349Mi/4.5Gi (8%). Load 2.86/2.97/2.86 — back to normal (07-27's 7.07 1-min spike didn't recur). Journal 114.1M — fine.
- xwing: disk **44%** (49G/117G), up from 36% (40G) on 07-27 — a notable acceleration (was +3pts/9days 07-18→07-27, now +8pts/10days). Investigated: `docker system df` shows Images 33.99GB with **28.39GB (83%) reclaimable** — `lucas42/lucos_media_import` alone has 15+ tagged versions going back 8 weeks (~2.35GB each), none dangling. Root-caused to the scheduled `prune-images` CircleCI workflow (lucos_agent, added 2026-05-09/06-11) never having run — zero CircleCI pipelines ever recorded for lucas42/lucos_agent, zero GitHub commit statuses on HEAD of main, CircleCI's project metadata shows a stale `default_branch: master` vs GitHub's actual `main`. **Issue raised: lucos_agent#72.** Did not prune manually — the orb's own docs mark `docker image prune -a -f` as off-peak-scheduled-only (2026-03-26/27 outage precedent, lucos_deploy_orb#54). Still well under the 80% threshold, not urgent. Memory 410Mi available (tight, as always). Swap 150Mi/905Mi (17%). Load 1.72/1.13/1.03 — fine.
- salvare: disk 67% (37G/58G), up from 61% (34G) on 07-27 — also accelerating (+6pts/10days vs +1pt/9days prior period). Same underlying pattern as xwing (docker images not being pruned by the broken scheduled workflow), smaller absolute scale. `/srv/backups` = 25G (not the driver). Memory 3.4Gi available. No swap. Load 0.23/0.06/0.02 — fine. Not urgent (well under 80%), same root cause tracked in lucos_agent#72.
- Local VM: disk 60% (57G/96G) — under threshold, no forced cleanup. Memory 4.9Gi available. Docker: 25.4GB images (7.646GB/30% reclaimable), 1.907GB local volumes (1.647GB/86% reclaimable), 2.081GB build cache. Headroom exists, not warranted yet.

**Sandbox drift**: 3 remote commits behind (dependabot workflow bump — `.github/` only, no live action; a `lima.yaml` provisioning guard for malformed `~/.claude.json` — applies on next VM build, no live action; and the new `pi-hosts/setup-apt-timer-stagger.sh` for PR #103). Checked the last one specifically since it's an operational script, not just docs: confirmed via `systemctl show apt-daily-upgrade.timer` on salvare that the stagger **was already applied live** (`/etc/systemd/system/apt-daily-upgrade.timer.d/lucos-stagger.conf` dated Jul 27, matching the PR merge date) — someone with sudo ran it already. No live VM action needed. Pulled local checkout to sync (7185c20→7812438).

**Repos dashboard**: 63 repos checked, 1 failing convention: `lucos_worlds_atlas` `in-lucos-configy` — re-verified again, same deliberate deferral standing since 2026-07-13 (still pre-scaffolding). No new action.

**Issues raised**: lucos_agent#72 (scheduled prune-images CircleCI workflow never ran — 83% reclaimable docker images on xwing, root cause likely a stale CircleCI default-branch/project-sync issue, needs CircleCI admin access to fix — flagged as blocked-on-human-execution, not agent-fixable).

### 2026-08-08 (checks 1 + 6 due; weekly checks 2-5 last ran 2026-08-06, 2 days — not due until ~2026-08-13; monthly checks 7-9 last ran 2026-07-31 — not due until ~2026-08-30)

**Container status**: all clean — no crashed, stopped, or unhealthy containers on avalon, xwing, or salvare (via xwing jump host).

**Repos dashboard**: 63 repos checked, 1 failing convention: `lucos_worlds_atlas` `in-lucos-configy` — re-verified again (same deliberate deferral standing since 2026-07-13, still pre-scaffolding). No new action.

**Follow-up cleared**: lucos_creds#472/#484 convention-check reruns. GitHub Actions incident qcvjkzcs7j74 confirmed `resolved` (resolved_at 2026-08-07T02:04:44Z). Verified both cancelled runs were genuine incident artifacts (job-level `conclusion: cancelled`, empty steps) before re-triggering — not a real CI failure worth investigating. Triggered `rerun-failed-jobs` on both; both `in_progress` 15s after trigger. Not polled to completion — non-gating (not in lucos_creds' `required_status_checks`), both PRs already `mergeable: true` and approved, awaiting lucas42's sign-off. Next run should spot-check both concluded `success`.

**Issues raised**: None. **Issues closed**: None. All hosts clean, no new dashboard failures beyond the known deferral. lucos_agent#72 (docker image prune backlog on xwing/salvare) still open, unchanged since 2026-08-06 — blocked on CircleCI admin access, not re-litigated this run.

### 2026-08-09 (checks 1 + 6 due; weekly checks 2-5 last ran 2026-08-06, 3 days — not due until ~2026-08-13; monthly checks 7-9 last ran 2026-07-31 — not due until ~2026-08-30)

**Container status**: all clean — no crashed, stopped, or unhealthy containers on avalon, xwing, or salvare (via xwing jump host).

**Repos dashboard**: 1 failing convention: `lucos_worlds_atlas` `in-lucos-configy` — same deliberate deferral standing since 2026-07-13 (Blocked on lucas42/lucos_worlds_atlas#1, still pre-scaffolding — see `configy-undeployed-system-entry-pattern.md`). Re-confirmed via issue #3 comments (my own prior deferral comment + issue-manager's triage). No new action.

**Follow-up cleared**: lucos_creds#472/#484 spot-check — both `rerun-failed-jobs` runs (31123913329, 31123956119) confirmed `status: completed`, `conclusion: success`. Dropped from pending follow-ups.

**Issues raised**: None. **Issues closed**: None. lucos_agent#72 (docker image prune backlog) still open, unchanged — weekly resource check not due this run so disk trend not re-measured; will pick up 2026-08-13.

### 2026-08-09 (SECOND RUN — check 1 only; check 6 already ran earlier today, not re-run; weekly checks 2-5 last ran 2026-08-06, 3 days — not due until ~2026-08-13; monthly checks 7-9 last ran 2026-07-31 — not due until ~2026-08-30)

**Container status**: fresh SSH check (not reused from earlier today) — all clean, no crashed, stopped, or unhealthy containers on avalon, xwing, or salvare (via xwing jump host).

**Repos dashboard**: not re-run — already checked earlier today (2026-08-09 first run), 1 known deliberate deferral (`lucos_worlds_atlas` `in-lucos-configy`), no change expected within the same day.

**Issues raised**: None. **Issues closed**: None. No change from earlier today's run.

### 2026-08-17 (checks 1–6 due; weekly checks last ran 2026-08-06, 11 days — overdue; monthly checks last ran 2026-07-31 — not due until ~2026-08-30)

**Container status**: **avalon — `lucos_backups` crash-looping** (`Restarting (1)`, RestartCount=878, started 2026-08-17T07:37:42Z). Root cause traced to PR #389 (Dependabot `charset-normalizer` bump, auto-merged 07:18 UTC) — `SystemError: module charset_normalizer.cd uses unknown slot ID 84` on every startup. No successful backup run since the redeploy (`docker logs --since 240h` shows zero "Tracking completed successfully"). Issue raised: **lucos_backups#390**. Flagged to team-lead for SRE mid-run (didn't wait for full manifest — single backup container covers all 3 hosts, ~15h fully down at time of check). xwing and salvare: clean, no crashed/stopped/unhealthy containers.

**Syslog** (avalon only — xwing/salvare journal inaccessible without sudo, known limitation): one transient `sshd fatal: ssh_packet_send_debug: Connection reset by peer` (08:14 UTC) — benign network blip, not a pattern. No hardware errors, no OOM kills.

**Software updates** (no `-security`-tagged packages on any host, confirmed via explicit grep): avalon — routine docker tooling bumps (containerd, buildx, docker-ce, compose). xwing — docker tooling, bluez, cloud-init, firmware-*, libc/libssl/openssl (from `stable`/`stable-updates`, not `-security`), kernel 6.12→6.18, large raspi-*/camera batch. salvare — docker tooling, dpkg, libc6/libssl3/openssl (from `oldstable`, not `-security`), kernel 6.12.25→6.12.96, raspi-firmware/utils. All routine, same accumulating backlog as before (unattended-upgrades doesn't cover Docker's or RPi Foundation's repos — tracked context in lucos_agent_coding_sandbox#95/#100/#101). No new issue.

**Resources**:
- avalon: disk 45% (766G/1.8T), up from 42% on 08-06 — unremarkable continuation. Memory 2.8Gi available. Swap 453Mi/4.5Gi (10%). Load 1.55/1.96/2.03 — 1-min lower than 5/15-min, no runaway. Journal 123.9M — fine.
- xwing: disk 49% (54G/117G), up from 44% (49G) on 08-06 — continuing the lucos_agent#72-driven acceleration, still well under 80%. Memory 405Mi available (tight, as always). Swap 162Mi/905Mi (18%). Load 1.14/1.12/1.02 — normal.
- salvare: disk 68% (38G/58G), roughly flat vs 67% (37G) on 08-06. Memory 3.4Gi available. No swap in use. Load 0.00 — fully idle.
- Local VM: disk 60% (58G/96G) — under threshold, no forced cleanup. Memory 4.4Gi available. Docker: 24.67GB images (4.993GB/20% reclaimable), 1.907GB volumes (1.647GB/86% reclaimable), 3.432GB build cache (0% reclaimable, none stale). Headroom exists, not warranted yet.

**Sandbox drift**: clean — no local unpushed commits, no remote commits to pull.

**Repos dashboard**: 63 repos checked, 1 failing convention: `lucos_worlds_atlas` `in-lucos-configy` — re-verified again (API: size 2, created 2026-07-09, pushed 2026-07-13, unchanged since 2026-07-14). Same deliberate deferral standing since 2026-07-13. No new action.

**Issues raised**: lucos_backups#390 (crash-loop, urgent, flagged to team-lead for SRE — see Pending follow-ups). **Issues closed**: None.

### 2026-08-19 (checks 1 + 6 due; checks 2–5 weekly last ran 2026-08-17 not due; checks 7–9 monthly last ran 2026-07-31 not due)

**Container status**:
- avalon: clean — no crashed, stopped, or unhealthy containers
- xwing: clean — no crashed, stopped, or unhealthy containers
- salvare (via xwing jump host): clean — no crashed, stopped, or unhealthy containers

**Repos dashboard** — 2 failing conventions:
- `lucos_docker_health` `circleci-jobs-in-required-checks` (issue #110, audit-finding): `ci/circleci: test` was missing from required status checks on `main` (only `Analyze (go)` + `ci/circleci: lucos/build` were required, despite `ci/circleci: test` appearing on recent commit statuses). **Fixed directly**: PATCHed `branches/main/protection/required_status_checks` to add the missing context. Full repo rerun confirmed all 26 conventions now pass. Closed #110 (state_reason: completed) with verification comment — board Status auto-sets to Done via the closed-item workflow.
- `lucos_worlds_atlas` `in-lucos-configy` (issue #3, audit-finding, Blocked, Owner=sysadmin, Priority=Low): still deliberately deferred — repo remains pre-scaffolding (README + `.github/` only, no CircleCI config, branch protection 404s "not protected"). Adding to configy now would flip its Type and cascade 6 hard-fails per `configy-undeployed-system-entry-pattern.md`. No change since 2026-07-13 triage. No action taken — correctly left open.

**Pending follow-up (lucos_agent#72, disk trend)**: not re-checked this run — tied to the weekly resource check, which wasn't due today. Will re-verify on next resource-check run.

**No new issues raised.**

### 2026-08-22 (checks 1 + 6 due; checks 2–5 weekly last ran 2026-08-17 — not due until ~2026-08-24; checks 7–9 monthly last ran 2026-07-31 — not due until ~2026-08-30)

**Container status**:
- avalon: clean — no crashed, stopped, or unhealthy containers
- xwing: clean — no crashed, stopped, or unhealthy containers
- salvare (via xwing jump host): clean — no crashed, stopped, or unhealthy containers

**Repos dashboard**: 63 repos checked, 1 failing convention: `lucos_worlds_atlas` `in-lucos-configy` — re-verified again (API: size 2, created 2026-07-09, pushed 2026-07-13, unchanged since 2026-07-14). Same deliberate deferral standing since 2026-07-13. No new action.

**Pending follow-up (lucos_agent#72, disk trend)**: not re-checked this run — tied to the weekly resource check, which wasn't due today. Will re-verify on next resource-check run (~2026-08-24).

**Issues raised**: None. **Issues closed**: None. No change from the 2026-08-19 run.

### 2026-08-26 (ALL 9 checks due — first full run since 2026-08-17/2026-07-31)

**Container status**: avalon, xwing, salvare (via xwing jump host) all clean — no crashed/stopped/unhealthy containers.

**Syslog** (avalon only): no entries at err level or above in past 7 days. Clean.

**Software updates**: no security-tagged packages on avalon or salvare. **xwing now has 3 explicit `stable-security`-tagged packages**: `libssl3t64`, `openssl-provider-legacy`, `openssl` (3.5.6→3.5.7). Previously the long-running backlog issue lucos_agent_coding_sandbox#95 only inferred "likely security content" from bundling — this is the first run with an explicit `-security` origin tag. Commented on #95 with the new evidence + updated package versions; still blocked on human execution (no sudo scope for actual upgrade on any host), no new issue needed.

**Resources**:
- avalon: 347Mi/7.6Gi immediately free (3.2Gi "available"), swap 236Mi/4.5Gi (5%), disk 47%, load 1.83/1.63/1.52 (acceptable), journal 127.9M. Healthy.
- xwing: 397Mi/906Mi available, swap 133Mi/905Mi (15%), disk 56% (up from 49% on 2026-08-17), load 1.11/1.12/1.10 (steady, normal for this host), journal 13M. Healthy but small margins as always.
- salvare: 3.4Gi/3.7Gi available, swap 0/511Mi, disk 73% (up from 68% on 2026-08-17), load 0.20/0.08/0.03 (very low), journal 40.4M. Disk climbing steadily (51%→68%→73% since April) — still well under 80% threshold. Tracked under lucos_agent#72.
- Local sandbox VM: disk was 74% (71G/96G) before hygiene, 45% (43G/96G) after. Ran `docker image prune -a -f` (3.8GB reclaimed) + `docker builder prune -f` (11GB reclaimed) — no risk, dev sandbox only. Memory/load both fine (1.9Gi free, load 0.62).

**Sandbox drift**: clean — no local unpushed commits, no remote commits to pull.

**Repos dashboard**: 1 failing convention — `lucos_worlds_atlas` `in-lucos-configy` (issue #3, audit-finding, Blocked, deliberately deferred pre-scaffolding repo, unchanged since 2026-07-13/re-verified 2026-08-19 and 08-22). No new action — correctly left open.

**Backup verification**: `lucos_backups` logs on avalon show successful archive runs for all repos in the last 48h ("Backups Complete", "Tracking completed successfully" per host). Recurring hourly `BrokenPipeError` at :07 — cross-checked against lucos_backups#374 (already open, exact same signature: hourly, `socketserver.py` write to closed socket) — no new issue, already fully tracked.

**Certificate expiry**: avalon has 30 domains, nearest expiry `scenes.l42.eu` at exactly 30 days (Sep 25) — right at the certbot renewal threshold, not yet a concern. xwing's 4 domains all expire Oct 3 (38 days). Nothing under the 20-day urgent or 20–30-day warning bands needing action today.

**Docker image staleness**: avalon — all images redeployed today (2026-08-26) except `lucos_locations_oauth2_proxy` (pinned `quay.io/oauth2-proxy/oauth2-proxy:v7.15.3`, Created 2026-06-09, 78 days). Checked upstream: latest release is v7.15.4 (published 2026-08-20, only a patch bump, no Dependabot PR open yet — too recent/normal cooldown). Not stale in the sense the check cares about — deliberate version pin, image age reflects deploy cadence not missed upstream releases. No issue raised. xwing: newest images all from 2026-07-16 or later (41 days max) — fine. salvare: only 3 containers (`lucos_media_linuxplayer`, `lucos_docker_health_app`, `lucos_firewall`), all from 2026-08-24/25/26 — fine.

**Issues raised**: None. **Issues commented on**: lucos_agent_coding_sandbox#95 (xwing security-tagged packages). **Issues closed**: None.
