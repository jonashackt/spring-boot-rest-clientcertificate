---
name: renovate-repair
description: Repair red Renovate pull requests
on:
  bots: ["renovate[bot]", "renovate-repair[bot]"]
  workflow_run:
    workflows: ["github"]
    types: [completed]
    branches: ["renovate/**"]
if: ${{ github.event.workflow_run.conclusion == 'failure' }}
concurrency:
  group: "gh-aw-${{ github.workflow }}-${{ github.event.workflow_run.head_branch || github.run_id }}-${{ github.event.workflow_run.conclusion }}"
  cancel-in-progress: true
permissions:
  contents: read
  issues: read
  pull-requests: read
  actions: read
timeout-minutes: 30
network:
  allowed:
    - java
tools:
  bash:
    - "mvn:*"
skills:
  - jonashackt/renovate-repair/skills/dependency-upgrade-repair@v0.2
imports:
  - uses: jonashackt/renovate-repair/shared/renovate-repair.md@v0.2
    with:
      stack: maven
      migrations: majors
      build_cmd: mvn -B install --no-transfer-progress --file pom.xml
      app_description: a Spring Boot Maven application with client certificate authentication
      protected_excludes: ["/pom.xml"]
---

# Renovate repair

Repair the failing Renovate pull request as described in the imported instructions.