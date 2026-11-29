# Total a list of numbers

Topic: Validation | Difficulty: Medium | 20 points | webMethods Workbench flow challenge (`challenge.sum_list:solve`)

## Task

Given `numbers`, a String List of whole numbers, return their sum in `total` and how many there are in `count`.

## Signature

```
INPUTS: numbers (String List)
OUTPUTS: total (String), count (String)
```

## Solution

No LOOP needed:

1. INVOKE `pub.math:addIntList` with `numList` = numbers, output `value` -> `total`.
2. INVOKE `pub.list:sizeOfList` with `fromList` = numbers, output `size` -> `count`.

## Package contents

`sum_list.zip` is the Integration Server package exported from the Workbench Flow simulator (package `WorkbenchFlows` 1.0): `manifest.v3` and the service files `node.ndf` and `flow.xml` under `ns/challenge/sum_list/solve/`.

All 2 sample tests and all 1 hidden test passed on the site.
