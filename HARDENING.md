<!-- markdownlint-disable -->

# Hardening Report: fabasoad--nsfw-detection-action/v3.2.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **fabasoad--nsfw-detection-action/v3.2.0** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (b): the input-derived env var INPUT_PROVIDER (from inputs.provider) is expanded without quotes where the script path is built, in each of the four 'Classify ... files' steps: `${GITHUB_ACTION_PATH}/src/providers/${INPUT_PROVIDER}.sh \`. The shell splits the unquoted value on whitespace and expands glob characters, so an attacker-supplied provider value can change which file runs. validate-inputs.sh runs first, but the run: block still has to quote the value. Fix: `"${GITHUB_ACTION_PATH}/src/providers/${INPUT_PROVIDER}.sh" \`.

Locations:

- `action.yml:91`
- `action.yml:108`
- `action.yml:125`
- `action.yml:142`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection

**Notes:**

Put double quotes around the provider script path ("${GITHUB_ACTION_PATH}/src/providers/${INPUT_PROVIDER}.sh") in all four 'Classify ... files' steps of action.yml, so the shell can no longer split the provider value on spaces or expand glob characters in it. Nothing else changed. I haven't run the action or the tests after the edit.

