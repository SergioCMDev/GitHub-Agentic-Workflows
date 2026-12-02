---
name: update-github-info
description: Propose concise, source-backed updates to the GitHub Info page for Mona to review.
intent: Keep the GitHub Info page useful to developers with concise, practical, source-backed updates.
on:
  schedule: daily
  workflow_dispatch:
permissions:
  contents: read
strict: true
engine:
  id: copilot
  copilot-sdk: true
  fallback-models:
    - claude-fable-5
    - claude-opus-5
    - gpt-41-copilot
    - gpt-5.6-luna
tools:
  edit: true
  web-fetch:
network:
  allowed:
    - github.blog
    - github.com
    - awesome-copilot.github.com
safe-outputs:
  create-pull-request:
    title-prefix: "[Mona review] "
    draft: false
    fallback-as-issue: false
    max: 1
    base-branch: main
    allowed-files:
      - site/content/github-info.md
---

# Update GitHub Info

For each run:

1. Read `notes/mona-notes.md` and `site/content/github-info.md`.
2. Use web-fetch to read https://github.blog/latest/, https://github.blog/changelog/, and https://awesome-copilot.github.com/workflows/.
3. Select only useful, accurate updates that help developers learn GitHub faster. Keep the page concise, practical, and consistent with its existing structure. Do not repeat existing information or infer facts that the sources do not support.
4. Update only `site/content/github-info.md`. Include a link to the source for every update derived from it.
5. If there is a meaningful change, open one non-draft pull request against `main` for Mona to review. Summarize the changes and link their sources in the PR description. Use the configured `create-pull-request` safe output; never write directly to `main` or bypass review.

Use `noop` with a brief reason when neither source supports a useful update or the page would remain unchanged. If a required file or source cannot be read, do not guess or open a PR; report the missing input and why the update is incomplete.
