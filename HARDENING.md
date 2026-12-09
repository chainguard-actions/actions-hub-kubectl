<!-- markdownlint-disable -->

# Hardening Report: actions-hub--kubectl/v1.37.4

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **actions-hub--kubectl/v1.37.4** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

entrypoint.sh writes the variable name from `dest` straight into $GITHUB_ENV with no sanitizing: `echo "$dest<<$EOF" >> $GITHUB_ENV`. action.yml sets `dest` from `${{ inputs.redirect-to }}`, so it is untrusted input. The random /dev/urandom delimiter only protects the value written between the delimiters. It does not protect the name. If `dest` contains a newline, everything after it is written as extra lines in $GITHUB_ENV. A line like `NAME=value` sets an arbitrary environment variable, such as LD_PRELOAD or NODE_OPTIONS, and a line like `X<<Y` starts a heredoc whose delimiter the attacker controls. Fix: strip CR/LF from the name before writing it, e.g. `safe_dest=$(printf '%s' "$dest" | tr -d '\n\r')`, then use "$safe_dest" in the heredoc header and the add-mask line.

Locations:

- `entrypoint.sh:43`

## Iteration Notes

### Iteration 1

**Fixes applied:** github-env-injection

**Notes:**

In entrypoint.sh, the `dest` value (which comes from the `redirect-to` input) now has CR and LF stripped first: `safe_dest=$(printf '%s' "$dest" | tr -d '\n\r')`. The heredoc header written to $GITHUB_ENV and the add-mask line now use `safe_dest`. I didn't change anything else: the random delimiter from /dev/urandom and the kubectl output written between the delimiters are as before. Nothing was run or tested.

