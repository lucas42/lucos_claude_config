---
name: circleci-webhook-redelivery
description: Redelivering a GitHub push webhook does not re-run an already-built CircleCI pipeline (one trial); how to test redelivery
metadata:
  type: reference
---

2026-12-11 (lucos_repos#564): redelivering a `push` to the CircleCI repo webhook returned 200 but created no pipeline for a commit CircleCI had already built. One trial; cause unknown; "never fired" case untested.

**How to apply:** don't propose redelivery to recover a failed pipeline. For hook deliveries, my App has `repository_hooks: write`; parse delivery IDs with Python (jq rounds them). CircleCI v2 pipeline listing for public repos works without a token.
