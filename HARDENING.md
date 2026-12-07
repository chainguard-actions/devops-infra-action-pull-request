<!-- markdownlint-disable -->

# Hardening Report: devops-infra--action-pull-request/v1.4.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **devops-infra--action-pull-request/v1.4.0** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

Docker action image uses a mutable tag instead of a SHA digest: `image: docker://devopsinfra/action-pull-request:v1.4.0`. Pin it to an immutable digest, e.g. `docker://devopsinfra/action-pull-request@sha256:<digest> # v1.4.0`.

Locations:

- `action.yml:98`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 6aad70b..6eadbbb 100644
--- a/action.yml
+++ b/action.yml
@@ -96,7 +96,7 @@ outputs:
     description: Pull request number
 runs:
   using: docker
-  image: docker://devopsinfra/action-pull-request:v1.4.0
+  image: docker://devopsinfra/action-pull-request@sha256:0b9b65d3ef022278175eb1036714abee203a3b22c33859f2f2dbdf866afcab34 # v1.4.0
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

Pinned runs.image in action.yml to docker://devopsinfra/action-pull-request:v1.4.0@sha256:0b9b65d3ef022278175eb1036714abee203a3b22c33859f2f2dbdf866afcab34. The docker:// scheme and the v1.4.0 tag stay inline. The digest came from a registry lookup and matches the previous harden's pin.

