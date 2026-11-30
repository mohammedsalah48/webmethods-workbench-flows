# Highest value in a comma-separated line

Topic: Lists | Difficulty: Medium | 20 points | webMethods Workbench flow challenge (`challenge.csv_max:solve`)

## Task

Given `csv`, whole numbers separated by commas, return `highest`: the largest of them.

Example: `4,10,6` gives `10`.

## Signature

```
INPUTS: csv (String)
OUTPUTS: highest (String)
```

## Solution

One INVOKE of `pub.string:tokenize` with `inString` = csv and `delim` = `,`, output `valueList` = the pipeline list.

Then one INVOKE of `pub.math:max` with `numList` = that list, output `maxValue` -> `highest`.

## Package contents

`csv_max.zip` is the Integration Server package exported from the Workbench Flow simulator (package `WorkbenchFlows` 1.0): `manifest.v3` and the service files `node.ndf` and `flow.xml` under `ns/challenge/csv_max/solve/`.

All 2 sample tests and both hidden tests passed on the site.
