<!-- markdownlint-disable -->

# Hardening Report: actions-hub--kubectl/v1.37.1

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **actions-hub--kubectl/v1.37.1** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

entrypoint.sh writes the `redirect-to` input (passed in as env `dest` via action.yml `env: dest: ${{ inputs.redirect-to }}`) to $GITHUB_ENV as the variable name in the heredoc header: `echo "$dest<<$EOF" >> $GITHUB_ENV`. The heredoc delimiter is random (/dev/urandom), but that only protects the value. The name itself is never sanitized. If `dest` contains a newline (for example `x\nLD_PRELOAD=/tmp/evil.so\nfoo`), extra arbitrary KEY=value lines get written to $GITHUB_ENV before the heredoc starts. Fix: strip newlines first with `dest=$(printf '%s' "$dest" | tr -d '\n\r')`, and also check that it is a valid variable name.

Locations:

- `entrypoint.sh:44`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed entrypoint.sh without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/entrypoint.sh b/entrypoint.sh
index 93b1983..81a20e9 100644
--- a/entrypoint.sh
+++ b/entrypoint.sh
@@ -41,7 +41,8 @@ if [ -z "$dest" ]; then
     kubectl $*
 else
     EOF=$(dd if=/dev/urandom bs=15 count=1 status=none | base64)
-    echo "$dest<<$EOF" >> $GITHUB_ENV
+    safe_dest=$(printf '%s' "$dest" | tr -d '\n\r')
+    echo "$safe_dest<<$EOF" >> $GITHUB_ENV
     kubectl $* >> $GITHUB_ENV
     if [[ "${GITHUB_ENV: -1}" != $'\n' ]]; then
         echo >> $GITHUB_ENV

```

Locations:

- `entrypoint.sh`

## Iteration Notes

### Iteration 1

**Fixes applied:** github-env-injection, prior-fix

**Notes:**

entrypoint.sh: before the redirect-to name (`dest`) goes into the $GITHUB_ENV heredoc header, it now has newlines and carriage returns stripped (as the previous harden did). It also has to be a valid environment variable name (`[A-Za-z_][A-Za-z0-9_]*`), or the script exits with an error. This check is stricter than upstream: a redirect-to value that is not a valid name now stops the step instead of being written. The check is a POSIX `case` statement, so it runs under /bin/sh. The random heredoc delimiter is unchanged. Nothing was run or tested.

