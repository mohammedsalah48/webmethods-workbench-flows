# Multiply every number

Topic: Loops | Difficulty: Medium | 20 points | webMethods Workbench flow challenge (`challenge.scale_list:solve`)

## Task

Given `numbers` (String List of whole numbers) and `factor`, return `scaled`: every number multiplied by the factor.

Example: `[1, 2, 3]` with factor 10 gives `[10, 20, 30]`.

## Signature

```
INPUTS: numbers (String List), factor (String)
OUTPUTS: scaled (String List)
```

## Solution

A LOOP with input array `numbers` and output array `scaled`. Body: `pub.math:multiplyInts` with `num1` = numbers (the current item) and `num2` = factor, `value` -> `scaled`.

## Package contents

`scale_list.zip` is the Integration Server package exported from the Workbench Flow simulator (package `WorkbenchFlows` 1.0): `manifest.v3` and the service files `node.ndf` and `flow.xml` under `ns/challenge/scale_list/solve/`.

All 2 sample tests and the 1 hidden test passed on the site.
