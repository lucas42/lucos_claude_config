---
name: lesson-no-pr-alert-check-job-health
description: When an in-range patch has no Dependabot PR, read the update job's runs and log; a whole repo can be silently unable to update
metadata:
  type: feedback
---
If a patched version is within the parents' range but there is no Dependabot PR, read the repo's `npm_and_yarn` dynamic runs and the job log.

**Why:** 2026-12-11, lucos_loganne had no npm updates for 10 days (stale `.nvmrc` made Dependabot run npm 12 on Node 21). Failed runs elsewhere had unrelated per-package errors.

**How to apply:** classify each failing log before claiming a shared cause, and compare merged npm PR counts to tell "one package stuck" from "everything stuck". Tracked: lucas42/lucos_repos#561.
