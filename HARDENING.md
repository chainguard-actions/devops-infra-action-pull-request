<!-- markdownlint-disable -->

# Hardening Report: devops-infra--action-pull-request/v1.2.5

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **devops-infra--action-pull-request/v1.2.5** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

The Docker action's runs.image points to a mutable tag instead of a SHA digest: `image: docker://devopsinfra/action-pull-request:v1.2.5`. Whoever controls that tag can change the image this action runs. Pin it to a digest, e.g. `docker://devopsinfra/action-pull-request@sha256:<digest> # v1.2.5`.

Locations:

- `action.yml:93`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 94d2898..4c31f9b 100644
--- a/action.yml
+++ b/action.yml
@@ -88,7 +88,7 @@ outputs:
     description: Pull request number
 runs:
   using: docker
-  image: docker://devopsinfra/action-pull-request:v1.2.5
+  image: docker://devopsinfra/action-pull-request:v1.2.5@sha256:fa2ca207ac54ab739a1cc977625b15033032a2127c1e4b89b75b2c46c9d1688e
   env:
     GITHUB_TOKEN: ${{ inputs.github_token }}
 branding:

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, prior-fix

**Notes:**

Pinned runs.image in action.yml to docker://devopsinfra/action-pull-request:v1.2.5@sha256:fa2ca207ac54ab739a1cc977625b15033032a2127c1e4b89b75b2c46c9d1688e. I got the digest from the registry lookup, and it is the same one the previous harden used. The docker:// scheme and the v1.2.5 tag are kept on the same line. This single change covers both findings.

