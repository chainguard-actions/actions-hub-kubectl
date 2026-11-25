<!-- markdownlint-disable -->

# Hardening Report: actions-hub--kubectl/v1.37.3

> This file was generated automatically by the hardening agent.

**Policy SHA:** `d636be7e43ef829af6e853da6b3c7566db9f72fe`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **actions-hub--kubectl/v1.37.3** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

entrypoint.sh writes the workflow-controlled variable `dest` straight into $GITHUB_ENV without sanitizing it first. The value comes from `inputs.redirect-to` through runs.env in action.yml. The offending line is `echo "$dest<<$EOF" >> $GITHUB_ENV`. If the value contains a newline or carriage return, a caller can inject arbitrary environment variables (for example LD_PRELOAD or NODE_OPTIONS) into later steps. Fix: before the write, run `dest=$(printf '%s' "$dest" | tr -d '\n\r')` and quote "$GITHUB_ENV".

Locations:

- `entrypoint.sh:44`
- `action.yml:18`

## Iteration Notes

### Iteration 1

**Fixes applied:** github-env-injection

**Notes:**

In entrypoint.sh, `dest` (which comes from inputs.redirect-to) now has newline and carriage-return characters removed with `printf '%s' "$dest" | tr -d '\n\r'` before it is used as the variable name in the $GITHUB_ENV heredoc write. Every $GITHUB_ENV redirect is now quoted. The heredoc's random delimiter and the kubectl output are unchanged. action.yml needed no change: the Docker action passes the input in through runs.env, and that path is safe. Nothing was run or tested.

