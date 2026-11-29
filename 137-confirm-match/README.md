# Confirm a password

Topic: Validation | Difficulty: Medium | 20 points | webMethods Workbench flow challenge (`challenge.confirm_match:solve`)

## Task

Given `password` and `confirm`, set `status` to OK when they are exactly the same. Otherwise fail with a message that contains `passwords do not match`.

## Signature

```
INPUTS: password (String), confirm (String)
OUTPUTS: status (String)
```

## Solution

One BRANCH step with *evaluate labels* on:

- `%password% == %confirm%` sets `status` = OK
- `$default` is an EXIT step (`from $flow`, signal FAILURE, message `passwords do not match`)

Using an evaluated label (rather than a switch on `password` with the other value as a case label) keeps the comparison a plain string equality, so values that look like regexes or blanks cannot be misread.

## Package contents

`confirm_match.zip` is the Integration Server package exported from the Workbench Flow simulator (package `WorkbenchFlows` 1.0): `manifest.v3` and the service files `node.ndf` and `flow.xml` under `ns/challenge/confirm_match/solve/`.

All 2 sample tests and all 2 hidden tests passed on the site.
