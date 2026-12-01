# Find the last entry

Topic: Loops | Difficulty: Medium | 20 points | webMethods Workbench flow challenge (`challenge.last_item:solve`)

## Task

Given `items` (String List, never empty), return `last`: its last entry. The list can be any length.

Example: `[a, b, c]` gives `c`.

## Signature

```
INPUTS: items (String List)
OUTPUTS: last (String)
```

## Solution

A LOOP over `items` with no output array. Body: a MAP that links `items` (the current item) -> `last`. Each pass overwrites `last`, so after the final pass it holds the last entry, whatever the list length.

## Package contents

`last_item.zip` is the Integration Server package exported from the Workbench Flow simulator (package `WorkbenchFlows` 1.0): `manifest.v3` and the service files `node.ndf` and `flow.xml` under `ns/challenge/last_item/solve/`.

All 2 sample tests and the 1 hidden test passed on the site.
