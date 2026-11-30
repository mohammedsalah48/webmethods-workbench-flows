# Add up a comma-separated line

Topic: Lists | Difficulty: Medium | 20 points | webMethods Workbench flow challenge (`challenge.csv_sum:solve`)

## Task

Given `csv`, whole numbers separated by commas, return `sum`.

Example: `4,10,6` gives `20`.

## Signature

```
INPUTS: csv (String)
OUTPUTS: sum (String)
```

## Solution

One INVOKE of `pub.string:tokenize` with `inString` = csv and `delim` = `,`, output `valueList` = the pipeline list.

Then one INVOKE of `pub.math:addIntList` with `numList` = that list, output `value` -> `sum`. tokenize drops empty segments, so trailing or doubled commas do not break the sum.

## Package contents

`csv_sum.zip` is the Integration Server package exported from the Workbench Flow simulator (package `WorkbenchFlows` 1.0): `manifest.v3` and the service files `node.ndf` and `flow.xml` under `ns/challenge/csv_sum/solve/`.

All 2 sample tests and the 1 hidden test passed on the site.
