# Spaces are not a name

Topic: Validation | Difficulty: Hard | 40 points | webMethods Workbench flow challenge (`challenge.blank_name:solve`)

## Task

Given `name`:

- if it is missing, or contains nothing but white space, fail with a message that contains `name is required`
- otherwise return `name` with the surrounding white space removed

## Signature

```
INPUTS: name (String)
OUTPUTS: name (String)
```

## Solution

Two steps:

1. BRANCH switched on `name`: `$null` is an EXIT step (`from $flow`, signal FAILURE, message `name is required`); `$default` is an INVOKE of `pub.string:trim` (`inString` = name, output `value` -> `t`). Checking for null first matters because `pub.string:trim` raises a Missing Parameter error when it is handed nothing.
2. BRANCH with *evaluate labels*: `%t% == ""` EXITs with `name is required` (this catches a value made only of spaces); `$default` sets `name` = `%t%`.

The returned `name` is the trimmed value, so a value with leading or trailing spaces comes back clean.

## Package contents

`blank_name.zip` is the Integration Server package exported from the Workbench Flow simulator (package `WorkbenchFlows` 1.0): `manifest.v3` and the service files `node.ndf` and `flow.xml` under `ns/challenge/blank_name/solve/`.

All 2 sample tests and all 4 hidden tests passed on the site.
