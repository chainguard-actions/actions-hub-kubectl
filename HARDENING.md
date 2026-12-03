<!-- markdownlint-disable -->

# Hardening Report: actions-hub--kubectl/v1.37.3

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **actions-hub--kubectl/v1.37.3** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

entrypoint.sh writes the `dest` env var to $GITHUB_ENV as the heredoc key name without stripping newlines: `echo "$dest<<$EOF" >> $GITHUB_ENV`. action.yml sets `dest` from `${{ inputs.redirect-to }}`, so the caller controls it. The random /dev/urandom delimiter protects only the value (kubectl output), not the key. If `dest` contains a newline, everything after it is written as a separate `NAME=value` line (e.g. setting PATH or LD_PRELOAD for later steps). Fix: strip newlines before the write, e.g. `dest=$(printf '%s' "$dest" | tr -d '\n\r')`.

Locations:

- `entrypoint.sh:44`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed entrypoint.sh without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/entrypoint.sh b/entrypoint.sh
index 93b1983..2eac3d0 100644
--- a/entrypoint.sh
+++ b/entrypoint.sh
@@ -40,13 +40,14 @@ fi
 if [ -z "$dest" ]; then
     kubectl $*
 else
+    dest=$(printf '%s' "$dest" | tr -d '\n\r')
     EOF=$(dd if=/dev/urandom bs=15 count=1 status=none | base64)
-    echo "$dest<<$EOF" >> $GITHUB_ENV
-    kubectl $* >> $GITHUB_ENV
+    echo "$dest<<$EOF" >> "$GITHUB_ENV"
+    kubectl $* >> "$GITHUB_ENV"
     if [[ "${GITHUB_ENV: -1}" != $'\n' ]]; then
-        echo >> $GITHUB_ENV
+        echo >> "$GITHUB_ENV"
     fi
-    echo "$EOF" >> $GITHUB_ENV
+    echo "$EOF" >> "$GITHUB_ENV"
 
     echo "::add-mask::$dest"
 fi

```

Locations:

- `entrypoint.sh`

## Iteration Notes

### Iteration 1

**Fixes applied:** github-env-injection, prior-fix

**Notes:**

entrypoint.sh: dest (from inputs.redirect-to) is now stripped of newlines before it is used as the heredoc key in $GITHUB_ENV, and the $GITHUB_ENV writes are quoted. This is the same change the previous harden made. The upstream logic is otherwise unchanged.

