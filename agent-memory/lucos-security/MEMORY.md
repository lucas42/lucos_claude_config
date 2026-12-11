# lucos-security Agent Memory

## Standing Facts

- All lucas42 GitHub repos are **public** — committed docs, issues (incl. closed), and PR history are all publicly readable. Factor this into every finding.
- Security advisory routing rule and semver-major-ignore policy are documented in full in the persona file (`agents/lucos-security.md`) — don't duplicate here, just note deviations if any arise.

## Policies & Conventions (one-liners — see linked topic file for detail where present)

- **Advisory vs public issue** (lucas42/lucos#25, 2026-03-04): private advisory only if immediately network-exploitable AND unfixed; everything else is a public issue.
- **lucos-security PRs are not auto-merged** (lucas42/lucos#26): path is security raises PR → code-reviewer approves → auto-merge. Don't ask for lucos-security[bot] to be added to auto-merge conditions.
- **One finding per issue**, never omnibus (lucos_notes#149 split into #150–152).
- **CodeQL top-level `permissions` block** is a `lucos_repos` convention (lucos_repos#51), not a per-repo manual issue.
- **CodeQL supported languages only** — C/C++, C#, Go, Java/Kotlin, JS/TS, Python, Ruby, Swift. PHP not supported (lucos_media_metadata_manager#171). Detail: `codeql-supported-languages.md`.
- **CodeQL dismissal is the only false-positive mechanism** (no inline suppression, no `paths-ignore`). `lucos-security[bot]` has confirmed `security_events: write`. Detail: `codeql-dismissal-capability.md`, `codeql-false-positive-policy.md`.
- **Dependabot config convention** (lucos_repos#65): require `.github/dependabot.yml`, a `github-actions` entry with `directory: "/"`, `dependency-type: "all"` — don't check specific ecosystems per-repo.
- **Never propose semver-major Dependabot ignore rules** — major bumps should flow through; breakage → raise a CI-coverage issue instead (2026-04-18).
- **Open Questions must hard-gate triage** when a remediation value is unverified — a soft hedge gets approved anyway. Detail: `lesson-issue-body-open-questions.md` (root cause: lucos_repos#177 incident).
- **Ops check schedule** tracked in `ops-checks.md`.
- **Dev environments never hold a working prod credential**, in any form — hand-minted separate client, or a scoped/allowlisted creds link. Verified: creds-link scope is inert for OIDC client secrets (aithne authenticates by secret-hash, not link scope) — a "governed" exception can be worse than an honest bypass since it looks safe on review. Exception: lucos_contacts genuinely enforces link scope per-request, so a narrow compiled-code allowlist WAS approved there (creds#420). Detail: `policy-dev-prod-credential-containment.md`, `policy-creds420-write-exception.md`.

- [Self-check alert refs before posting](feedback-alert-ref-self-check.md) — even `owner/repo#N` for an alert number can silently cross-link a real unrelated issue/PR; grep drafts and swap for GHSA/CVE id before posting. Caught on tfluke#528 (2026-09-13).
- [Use --field not -f for file-backed bodies](feedback-file-backed-body-field-not-f.md) — `-f body=@file` silently posts the literal path string; check the response `body` field, not just the 200. Caught on lucos_aithne#335 (2026-09-18).
- [Post cross-references on coupled tickets, not just memory](feedback-cross-reference-coupled-tickets.md) — a link only in my memory is invisible to everyone else. Caught on lucos_creds#565 ↔ lucos_backups#418 (2026-09-18).

## Accepted Risks / Closed Findings (do not re-raise)

- **Monitoring's read-only GitHub App credential is in dev as well as prod** — lucas42 chose this deliberately (very limited, read-only; fine for agents + laptop). lucos_monitoring#324, 2026-12-11. Revisit only if that App gains write or broader read.
- **SASL auth-failure background noise on lucos_mail public MX** (93 IPs/11 days) — decided against a volume detector: only 2 non-guessable accounts exist, no rate-limiting to bypass anyway, real exploit path is the already-public leaked hashes (lucos_mail#75/#76), not brute force (lucos_mail#77, 2026-08-19). Deferred idea if revisited post-rotation: successful-login-from-unexpected-IP detector, not a volume/count one.
- **Vue 2 ReDoS** in vue-leaflet-antimeridian — accepted, no fix without Vue 3 migration (vue-leaflet-antimeridian#4, 2026-03-03).
- **`principal_class` allowlist absence** in Wave 3/4 consumers — do NOT raise; scope is the sole gate per aithne contract §5 (lucos_aithne#268). See `lucos-aithne-security-architecture.md`.
- **`cryptography` CVE-2026-69247** (lucos_worlds#66, test fixture dependency) — fixed by lucos-system-administrator; exploitability assessed as nil (test-only, not in production dependency graph), independently re-checked. Also fixed: missing `pip` ecosystem entry in dependabot.yml. Merged 2026-08-07.
- **CircleCI token in query param** (lucos_monitoring) — fixed #25/#59, now `Circle-Token` header + v2 API.
- **Unauthenticated MCP endpoint** (lucos_arachne) — fixed PR #292, Bearer auth via `CLIENT_KEYS`; `/_info` still open.
- **DOMPurify XSS** (lucos_arachne) — fixed PR #52, `dompurify >= 3.3.2` override (GHSA-v2wj-7wpq-c8vv).
- **`safe_path` py/url-redirection** (lucos_photos) — false positive, mitigation already in place (lucos_photos#96).
- **`isSafeRedirectPath` js/server-side-unvalidated-url-redirection** (lucos_media_seinn `v3.js` `/login`) — recurring false positive, CodeQL doesn't recognise the `dummy.invalid`-base `new URL()` sanitiser. Dismissed 3x now (seinn#410, then again as alert #10 on PR #561 2026-07-10) — re-fires as a "new" alert whenever the file's AST shifts (e.g. moved into a factory closure), even with byte-identical guard logic. Expect it to fire again on the next `v3.js` refactor; same dismissal justification applies unless the guard itself changes.
- **eolas SSRF `go/request-forgery`** on `fetchEolasName` — false positive, dismissed (lucos_media_metadata_api PR #284). Detail: `lucos-media-metadata-api-eolas-ssrf-pattern.md`.
- [lucos_media_seinn test-file `js/stored-xss` FP](lucos-media-seinn-test-tag-stored-xss-fp.md) — `document.createElement(tag)` fed from local dir listing + regex, not external input. Dismissed, lucos_media_seinn#636 (2026-09-27).
- **`py/http-response-splitting` in lucos_worlds ES256 mock IDP** (`test/oidc-es256/mock_idp.py`) — fixed lucos_worlds#44 (CR/LF guard added before the `Location` header sink); alert re-fired post-fix (line drifted 133→139) because CodeQL doesn't model the manual `if "\r" in x or "\n" in x: raise` guard as a sanitiser. Dismissed as false positive 2026-07-13 — same "guard not recognised" pattern as the seinn `isSafeRedirectPath` case above.

## Open Risk Patterns (watch for recurrence across repos)

- [lucos_creds has no data_key rotation tooling — AND it's currently readable via world-readable backups](risk-lucos-creds-no-data-key-rotation.md) — rotation gap: lucas42/lucos_creds#565. Readability: lucas42/lucos_backups#418 (Critical, 2026-09-18) — routine backup archives are 644, data_key ships alongside creds.sqlite, self-decrypting to anyone with a shell on xwing/salvare.

- [Build-time dependency re-resolution bypasses Dependabot review](risk-build-time-dependency-reresolution.md) — `pipenv install` (no `--deploy`) etc. lets any commit silently pull unreviewed PyPI releases into prod. Found on lucos_backups (2026-08-18, lucos_backups#392), caused/contributed-to 15h24m outage (lucos#289). Not yet checked estate-wide.
- [npm lockfile-version drift when fixing transitive-dep overrides](risk-npm-lockfile-version-drift.md) — incremental `npm install` won't re-resolve an existing lockfile for a new override; full regen on npm 10 silently bumps v2→v3, inflating the diff. Force `--lockfile-version=<N>` to match. Hit on tfluke#528 (2026-09-13).

- **unattended-upgrades `Allowed-Origins` + stock `Origins-Pattern` union, not override** — a "security-only" custom restriction layered on top of the stock file doesn't actually restrict anything, since `get_allowed_origins()` concatenates both (verified against source on xwing). Check for this on any host with a customized unattended-upgrades scope. Detail: `risk-unattended-upgrades-origin-scope.md`.
- **`lucos-agent` lacks `adm`/`systemd-journal` group on avalon/xwing/salvare** — `journalctl` returns nothing for any unit; can't distinguish "never ran" from "no read access." Don't assert service history from journalctl on these hosts.
- [lucos_firewall is inbound-only; egress is deliberately unfiltered (v4 and v6)](risk-lucos-firewall-inbound-only-egress-unfiltered.md) — ADR-0007 scopes `OUTPUT ACCEPT` out; a container gaining a new address family for egress (e.g. lucos#278) is not a posture change since no egress path was ever filtered. Verified 2026-08-08.
- [docker.l42.eu mirror host-daemon auth design](lucos-docker-mirror-host-auth-design.md) — IP-based via X-Real-IP is viable (port confirmed firewalled by ADR-0007); credential-based still preferred for simplicity. Also: network-topology.md's "no firewall" claim is stale (predates ADR-0007) — check reference-doc dates before citing architectural absolutes. lucos#307 (2026-09-28).

- **Prompt injection via external text** (CI logs, issue/PR bodies) + **secrets leaking through CircleCI log masking**. Detail: `risk-prompt-injection-and-ci-logs.md`.
- **OS command injection via `os:cmd`** with unsanitised input — found in `lucos_monitoring/src/fetcher.erl` `checkTlsExpiry/1`; low exploitability today but fragile pattern to check for elsewhere.
- **Unauthenticated state-mutation endpoints** on internal services — `lucos_monitoring` `/suppress/*` (PUT/DELETE/POST) has no auth; network isolation is not a substitute for endpoint auth.
- **XSS via unescaped external data in manual HTML rendering** — `lucos_monitoring/src/server.erl` interpolates `techDetail`/`debug` unescaped; check any lucos service doing manual string-concat HTML.
- **lucos_creds `LUCOS_DEPLOY_ENV_BASE64`** silently reverts rotations of its own own SSH-key creds (`UI_/CONFIGY_SYNC_PRIVATE_SSH_KEY`; `KEY_LUCOS_CREDS` was my unsourced invention, withdrawn 2026-10-19) unless the CircleCI snapshot is updated too. Detail: `lucos-creds-scoped-key-permissions.md`.
- **Accepted-risk precedent doesn't transfer between sibling repos on exposure profile alone** — a past example was `lucos_contacts_fb_import#17` (accepted: local, one-off, user-run script logging clear-text) vs. `lucos_contacts_googlesync_import` (issue #218, raised 2026-07-09; logs the same kind of data but runs as an always-on production cron container). fb_import is now decommissioned (lucas42/lucos#271, archived) so that specific comparison is moot, but the general rule stands: check each repo's own exposure profile (local/one-off vs. always-on/production) before assuming an acceptance elsewhere covers it.
- **JWKS serve-stale + signing-key compromise (Scenario B) window is unbounded per-consumer** — a consumer that can't reach aithne's JWKS endpoint during an emergency key rotation keeps trusting its stale (compromised-key-containing) snapshot indefinitely, beyond the runbook's ≤35-min figure. Approved anyway (lucos_creds#447, 2026-07-09) since it's estate-wide-contract-mandated and narrow/compound; tracked as a runbook fix on lucos_aithne#306, not a per-consumer finding. Don't re-raise per-consumer — see `lucos-aithne-security-architecture.md`.

- [lucos_mail SASL hashes committed to public repo, years-unrotated](risk-lucos-mail-credential-hashes-in-repo.md) — lucos_mail#75 (2026-08-08), Medium, public issue not advisory.
- [Don't infer credential environment from sensitivity](lesson-dont-infer-environment-from-sensitivity.md) — check actual lucos_creds system/environment/name before asserting "this needs lucas42"; caught on lucos#286.
- [lucos-agent docker-group root-equivalent access (avalon/xwing/salvare)](risk-lucos-agent-docker-group-root-equivalent.md) — OPEN, lucos_agent_coding_sandbox#102 (2026-07-18), Priority=Medium (severity assessment unchanged). Dominant fact for any lucos-agent prod privilege question; see also #99.
- [Priority field ≠ severity](feedback-priority-field-vs-severity.md) — a Priority-field override isn't pushback on my severity unless the severity text itself gets diluted or the item goes somewhere that reads as ignored.
- [Stalled PR missing reviewer request](risk-stalled-pr-missing-reviewer-request.md) — green+approved supervised-repo PR can sit forever if `requested_reviewers` is empty; check this, not just CI status. Caught on tfluke#488 (2026-07-31), ops-checks Check 1 updated to detect it.

- [Silent vs loud guards](lesson-silent-vs-loud-guards.md) — prefer guards that fail loudly; a working suppression/ignore/allowlist rule with no drift detection is a risk even while it's correct. From lucos#274 incident review, 2026-07-31.
- [No raw git on shared ~/.claude checkout](feedback-shared-claude-checkout-no-raw-git.md) — `commit-claude-main` "nothing to commit" is success, not a prompt to `git checkout`/`git pull --rebase`; those are destructive on a checkout that's routinely hundreds of commits behind origin.

- [CircleCI OSS projects have fully public build logs](risk-circleci-public-build-logs.md) — verified live (lucos_agent#78); masking is the only in-band protection; already accepted for higher-stakes secrets (LUCOS_DEPLOY_ENV_BASE64); recommend dedicated CI-scoped creds over live ones per-ask.

## Topic Files (full detail)

- [Grep verification blind spots](lesson-grep-verification-blind-spots.md) — zero-result grep ≠ proof of absence (multi-line wrapped comments won't match); truncated `head -N` output ≠ full count. Applies to my own source-verification greps, not just the teammate who taught it me.

- [Unattended-upgrades origin scope (avalon/xwing/salvare)](risk-unattended-upgrades-origin-scope.md) — OPEN, awaiting lucas42 on lucos_agent_coding_sandbox#98. Docker/RPi Foundation origin gaps, salvare EEPROM auto-flash risk, config drift bug (security-only restriction silently broadened for months).

- [Zombie Credentials risk](risk-zombie-credentials-downstream.md) — removing from CLIENT_KEYS doesn't revoke pre-registered downstream keys.
- [Webhook Fan-out Amplification](risk-webhook-fanout-amplification.md) — ~2× amplification via loganne fan-out; low risk currently.
- [Loganne Agent Access](reference-loganne-access.md) — bearer via KEY_LUCOS_LOGANNE; filter client-side; event type credentialUpdated.
- [lucos_aithne Security Architecture](lucos-aithne-security-architecture.md) — JWT/JWKS, ~20-min revocation window, machine key design; JWKS serve-stale rollout COMPLETE 2026-07-09 (4/4 consumers), new runbook gap tracked as #306.
- [Wave 4 CSRF / SameSite=None risk](risk-wave4-csrf-samesite-none.md) — @csrf_exempt + form-data mutations become CSRF-vulnerable when aithne_session (SameSite=None) replaces SameSite=Lax session. Check every Wave 4 PR.
- [aithne OIDC RP scope gap](aithne-oidc-rp-scope-gap.md) — CLOSED 2026-07-06: id_token/userinfo now carry `scopes` (#277/#280) atop access-token narrowing (#258/#279); generic OIDC RPs can gate on scope.
- [aithne OIDC url-redirect false positive](lucos-aithne-oidc-url-redirect-fp.md)
- [lucos_creds scoped key permissions + deploy-env-base64 risk](lucos-creds-scoped-key-permissions.md)
- [Issue-body Open Questions lesson](lesson-issue-body-open-questions.md)
- [Prompt injection & CI log secrets](risk-prompt-injection-and-ci-logs.md) — pending consolidation into shared layer, lucos_claude_config#141 (2026-08-22)
- [Don't plan to edit another persona's file myself](feedback-cross-persona-instruction-edits.md) — coordinate with the owner instead; on-disk edit ≠ refreshed session context
- [Relationships with teammates](relationships.md)
- [GitHub malware-bait comments](risk-github-malware-bait-comments.md) — throwaway-account + unsolicited-ZIP signature; `minimizeComment` GraphQL hides (not deletes) via lucos-security's App; attachment CDN URL needs a human GitHub abuse report.
- [Doc provenance / circular citation](lesson-doc-provenance-circular-citation.md) — git log -S before citing a doc; my own unsourced KEY_LUCOS_CREDS line was cited back at me (lucos#291, 2026-10-19).
- [Verify against real client behaviour, not just spec](lesson-verify-real-client-behavior.md) — approved a "RFC-correct" URL-decode fix (lucos_aithne#296) that broke against BookStack's actual OAuth2 client, which sends raw (non-encoded) Basic Auth credentials; pull the real counterparty's source before approving wire-format fixes. Now also covers runbook container-name claims (lucos_aithne#307) — verify against the real docker-compose.yml, not the plausible name.
- [oauth2-proxy fronting aithne pattern](reference-oauth2proxy-aithne-pattern.md) — lucos_locations#97: `OIDC_GROUPS_CLAIM=scopes` remaps ALLOWED_GROUPS to real scopes (not decorative); must set `OAUTH2_PROXY_SCOPE` explicitly or the domain scope is never requested (locks everyone out, not a bypass); same ES256-pinning gotcha as every OIDC RP; new `AITHNE_TOKEN_URL` convention for server-to-server token exchange.
- [lucos_aithne_jsclient security history](lucos-aithne-jsclient-adr-review.md) — ADR-0001 (2026-07-10): kid log-injection, loginUrl open-redirect, verifyToken() scope-gate, all APPROVED after fixes landed (feb511c/ae8ff03/cc2933f). PR #10: `appOrigin` config fixes dead same-origin returnUrl check; 4-consumer rollout COMPLETE (creds#453 my sign-off, notes#464/seinn#559/loganne#568 code-reviewer solo). PR #12: `_setVerifier` removed at library layer (construction-time-only `_verifyFn`). lucas42/lucos#268 (my finding, consumers re-opened the footgun one layer up): RESOLVED — architect's fuller shape (`{middleware}` + `verifySessionToken` only where websocket needs it) adopted across all 4, creds#455 shim closed unmerged/superseded by creds#456 (APPROVED).
- [lucos_backups dev copy used prod SSH key](risk-lucos-backups-dev-prod-ssh-key-exercised.md) — #442 exercised in practice (14 days of dev runs vs prod); size dev-store creds by every `localcreds` machine, not just agents.
- [No-PR alert: check job health](lesson-no-pr-alert-check-job-health.md) — stale .nvmrc silently killed loganne's npm updates (2026-12-11)
- [CircleCI token scoping](reference-circleci-token-scoping.md) — no narrow token; Write reaches everything; redelivery did not re-run a failed pipeline
