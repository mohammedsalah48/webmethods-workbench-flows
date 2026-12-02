# Is any number negative?

Topic: Loops | Difficulty: Hard | 40 points | webMethods Workbench flow challenge (`challenge.any_negative:solve`)

## Task

Given `numbers` (String List of whole numbers), return `hasNegative`: `true` when at least one is below 0, otherwise `false`.

Example: `[5, -2, 10]` gives `true`.

## Signature

```
INPUTS: numbers (String List)
OUTPUTS: hasNegative (String)
```

## Solution

A LOOP over `numbers` with output array `neg`: a BRANCH with label evaluation on and one MAP labelled `%numbers% < 0` linking `numbers` -> `neg`. Then `pub.list:sizeOfList` on `neg` -> `negCount`, and a BRANCH: `%negCount% > 0` sets `hasNegative` = `true`, `$default` sets it to `false`.

## Package contents

`any_negative.zip` is the Integration Server package exported from the Workbench Flow simulator (package `WorkbenchFlows` 1.0): `manifest.v3` and the service files `node.ndf` and `flow.xml` under `ns/challenge/any_negative/solve/`.

All 2 sample tests and the hidden tests passed on the site.
