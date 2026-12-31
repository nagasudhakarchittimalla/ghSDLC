---
name: update-github-info
description: Refresh the GitHub Info page with practical, verified updates from official GitHub sources.
intent: Keep Mona's GitHub Info page accurate and useful to developers through reviewable updates.
on:
  schedule:
    - cron: "0 13 * * *"
  workflow_dispatch:
  skip-if-match: 'is:pr is:open in:title "[GitHub Info] "'
permissions:
  contents: read
  pull-requests: read
engine:
  id: copilot
  copilot-sdk: true
network:
  allowed:
    - defaults
    - copilot
    - github.com
    - github.blog
tools:
  github:
    mode: gh-proxy
    toolsets: [default]
  edit: true
  web-fetch: {}
safe-outputs:
  create-pull-request:
    title-prefix: "[GitHub Info] "
    reviewers: [mona]
    draft: false
    max: 1
    allowed-files:
      - "site/content/github-info.md"
---

# Update GitHub Info

Read `notes/mona-notes.md` and the current `site/content/github-info.md`. Then fetch:

- https://github.blog/latest/
- https://github.blog/changelog/

Find recent, verifiable updates that are practical for developers and relevant to Mona's editorial angle. Keep summaries short, preserve the page's existing structure and useful content, and cite each added or revised item with a direct link to its GitHub Blog or Changelog source. Do not invent details or make changes based on unsupported claims.

Update only `site/content/github-info.md`. Before proposing a change, check for an existing open `[GitHub Info]` pull request and avoid duplicating its work. If there is no meaningful new information, the evidence is insufficient, or the page needs no change, call `noop` with a brief reason.

When there is a meaningful change, open one pull request for Mona to review using the configured safe output. Include a concise summary and source links in the pull request description. Never write directly to the default branch, merge the pull request, or change any other file.
