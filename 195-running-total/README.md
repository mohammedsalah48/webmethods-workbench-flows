# Running total

Topic: Loops | Difficulty: Hard | 40 points | webMethods Workbench flow challenge (`challenge.running_total:solve`)

## Task

Given `numbers` (String List of whole numbers), return `running`: a list where each entry is the sum of all the numbers up to and including that position.

Example: `[1, 2, 3]` gives `[1, 3, 6]`.

## Signature

```
INPUTS: numbers (String List)
OUTPUTS: running (String List)
```

## Solution

A MAP sets `total` = `0`. A LOOP over `numbers` with output array `running`. Body: `pub.math:addInts` (`num1` = total, `num2` = numbers), `value` -> `total`, then a MAP linking `total` -> `running`. Each pass pushes the updated total into the output list.

## Package contents

`running_total.zip` is the Integration Server package exported from the Workbench Flow simulator (package `WorkbenchFlows` 1.0): `manifest.v3` and the service files `node.ndf` and `flow.xml` under `ns/challenge/running_total/solve/`.

All 2 sample tests and the hidden tests passed on the site.
