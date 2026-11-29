# Shares must add up

Topic: Validation | Difficulty: Hard | 40 points | webMethods Workbench flow challenge (`challenge.percent_total:solve`)

## Task

Given `shares` (String List of whole-number percentages), set `status` to OK when they add up to exactly 100. Otherwise fail with the message `shares must total 100, got` followed by the actual total.

## Signature

```
INPUTS: shares (String List)
OUTPUTS: status (String)
```

## Solution

1. INVOKE `pub.math:addIntList` with `numList` = shares, output `value` -> `total`.
2. BRANCH with *evaluate labels*: `%total% == 100` sets `status` = OK; `$default` is an EXIT step (`from $flow`, signal FAILURE, message `shares must total 100, got %total%`).

The failure message carries the real total, so 80 produces `shares must total 100, got 80`.

## Package contents

`percent_total.zip` is the Integration Server package exported from the Workbench Flow simulator (package `WorkbenchFlows` 1.0): `manifest.v3` and the service files `node.ndf` and `flow.xml` under `ns/challenge/percent_total/solve/`.

All 2 sample tests and all 3 hidden tests passed on the site.
