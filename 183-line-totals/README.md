# Add a total to every line

Topic: Loops | Difficulty: Hard | 40 points | webMethods Workbench flow challenge (`challenge.line_totals:solve`)

## Task

Given `lines` (Document List with whole numbers `qty` and `price`), return `lines` where every document also has `total` = qty x price.

Example: `{2, 10}` becomes `{2, 10, total 20}`.

## Signature

```
INPUTS: lines (Document List: qty String, price String)
OUTPUTS: lines (Document List: qty String, price String, total String)
```

## Solution

A LOOP over `lines` with output array `newLines`. Body: `pub.math:multiplyInts` (`num1` = lines/qty, `num2` = lines/price), `value` -> `lines/total`, then a MAP linking the whole current `lines` document -> `newLines`. After the loop a MAP links `newLines` -> `lines` and drops `newLines`.

## Package contents

`line_totals.zip` is the Integration Server package exported from the Workbench Flow simulator (package `WorkbenchFlows` 1.0): `manifest.v3` and the service files `node.ndf` and `flow.xml` under `ns/challenge/line_totals/solve/`.

All 2 sample tests and the hidden tests passed on the site.
