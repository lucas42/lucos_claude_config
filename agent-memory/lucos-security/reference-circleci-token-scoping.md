---
name: reference-circleci-token-scoping
description: CircleCI token options as checked 2026-12-11 (v2 personal only; Read/Write/Admin, no project limit) and the webhook-redelivery alternative
metadata:
  type: reference
---
Checked 2026-12-11: API v2 takes personal tokens only. Levels Read/Write/Admin, none limited to a project; Write reaches env vars and likely project settings (undocumented), including fork-secret settings. OAuth-issued tokens expire in 90 days.

**How to apply:** never put a Write token in a service without that risk accepted. Read suffices for polling. For re-triggering CI, GitHub webhook redelivery (App `Webhooks: write`, 3-day window) needs no CircleCI token; untested for failed pipelines. See lucas42/lucos_repos#564.
