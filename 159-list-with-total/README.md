# Add a total row

Topic: Lists | Difficulty: Medium | 20 points | webMethods Workbench flow challenge (`challenge.list_with_total:solve`)

## Task

Given `numbers` (String List of whole numbers), return `numbers` with one more entry at the end: their sum.

Example: [1, 2, 3] gives [1, 2, 3, 6].

## Signature

```
INPUTS: numbers (String List)
OUTPUTS: numbers (String List)
```

## Solution

1. INVOKE `pub.math:addIntList` with `numList` = numbers; output `value` -> `total`.
2. INVOKE `pub.list:appendToStringList` with `toList` = numbers and `fromItem` = total; output `toList` -> `numbers`.

No LOOP is needed: addIntList totals the whole list in one call.

## Package contents

`list_with_total.zip` is the Integration Server package exported from the Workbench Flow simulator (package `WorkbenchFlows` 1.0): `manifest.v3` and the service files `node.ndf` and `flow.xml` under `ns/challenge/list_with_total/solve/`.

All 2 sample tests and all 1 hidden test passed on the site.
