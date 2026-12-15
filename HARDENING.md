<!-- markdownlint-disable -->

# Hardening Report: devops-infra--action-pull-request/v1.4.1

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **devops-infra--action-pull-request/v1.4.1** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

action.yml is a Docker action, and its runs.image uses a version tag instead of a SHA digest: `image: docker://devopsinfra/action-pull-request:v1.4.1`. Whoever controls that registry tag can point it at a different image, so the code the action runs could change without notice. Pin it to a digest instead, e.g. `docker://devopsinfra/action-pull-request@sha256:<digest> # v1.4.1`.

Locations:

- `action.yml:94`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses

**Notes:**

Pinned runs.image to docker://devopsinfra/action-pull-request:v1.4.1@sha256:60d8d6ba4cd225898300d51860c6d8505ac7ac5c72afda89caef3e098e1a352f, keeping the docker:// scheme and tag inline.

