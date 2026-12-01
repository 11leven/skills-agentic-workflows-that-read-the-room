---
name: update-github-info
on:
  schedule: daily
  workflow_dispatch:
permissions:
  contents: read
  copilot-requests: write
safe-outputs:
  create-pull-request:
    title-prefix: "[mona] "
    reviewers:
      - mona
tools:
  edit:
  github:
    toolsets:
      - repos
  web-fetch:
network:
  allowed:
    - github.blog
    - github.com
    - awesome-copilot.github.com
    
engine:
  id: copilot
  copilot-sdk: true
---

Read `notes/mona-notes.md` and the current `site/content/github-info.md` using GitHub API tools, not terminal commands.

Fetch https://github.blog/latest/, https://github.blog/changelog/, and https://awesome-copilot.github.com/workflows/ using curl in the shell — the web_fetch tool is unavailable in this environment (offline mode), and those three domains are allowed by the firewall. Include Awesome Copilot workflows as a source.

Update `site/content/github-info.md` using the edit tool, then propose the change through the configured create-pull-request safe output for Mona to review. Never write changes directly to `main`.

Open a pull request for Mona to review. Use a pull request title that mentions Mona or GitHub Info.