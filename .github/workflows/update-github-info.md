---
name: update-github-info
description: Updates GitHub information in the site content based on latest blog posts and changelog
on:
  schedule:
    - cron: '0 9 * * *'
  workflow_dispatch:
permissions:
  contents: read
  pull-requests: read
  issues: read
strict: true
network:
  allowed:
    - github.blog
    - github.com
engine: copilot-sdk
tools:
  github:
    mode: gh-proxy
    toolsets:
      - default
safe-outputs:
  create-pull-request:
    allowed-files:
      - site/content/github-info.md
---

# Update GitHub Info

You are an AI agent tasked with updating GitHub information for the website.

## Instructions

1. Read the notes in `notes/mona-notes.md` to understand the context and any specific guidelines.

2. Fetch the latest information from GitHub's official sources:
   - Web fetch: https://github.blog/latest/
   - Web fetch: https://github.blog/changelog/

3. Update the file `site/content/github-info.md` with the latest GitHub information gleaned from the blog posts and changelog. Consider:
   - New features or announcements from the blog
   - Important updates from the changelog
   - Relevance to the site's content strategy

4. Create a pull request with your changes for Mona to review:
   - Title: "docs: Update GitHub info with latest blog posts and changelog"
   - Description: Summarize the key updates you found and explain what changes were made to the content file.

5. If there are no meaningful updates to make, respond with `noop`.
