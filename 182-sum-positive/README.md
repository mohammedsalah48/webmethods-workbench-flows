# Add only the positive numbers

Topic: Loops | Difficulty: Hard | 40 points | webMethods Workbench flow challenge (`challenge.sum_positive:solve`)

## Task

Given `numbers` (String List of whole numbers), return `total`: the sum of the numbers greater than 0. With no positive numbers the total is 0.

Example: `[5, -2, 10]` gives `15`.

## Signature

```
INPUTS: numbers (String List)
OUTPUTS: total (String)
```

## Solution

A LOOP over `numbers` with output array `pos`. Body: a BRANCH with label evaluation on and one MAP labelled `%numbers% > 0` that links `numbers` -> `pos`. Negative numbers and zero match nothing, so `pos` holds only the positive ones.

Then `pub.math:addIntList` with `numList` = pos, `value` -> `total`. An empty `pos` sums to `0`.

## Package contents

`sum_positive.zip` is the Integration Server package exported from the Workbench Flow simulator (package `WorkbenchFlows` 1.0): `manifest.v3` and the service files `node.ndf` and `flow.xml` under `ns/challenge/sum_positive/solve/`.

All 2 sample tests and the hidden tests passed on the site.
