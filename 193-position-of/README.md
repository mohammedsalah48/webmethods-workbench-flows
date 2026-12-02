# Find the position of a value

Topic: Loops | Difficulty: Hard | 40 points | webMethods Workbench flow challenge (`challenge.position_of:solve`)

## Task

Given `items` (String List) and `target`, return `position`: where the target first appears in the list, counting from 1. If it is not in the list, return 0.

Example: `[a, b, c]` with target `b` gives `2`.

## Signature

```
INPUTS: items (String List), target (String)
OUTPUTS: position (String)
```

## Solution

A MAP sets `position` = `0`. A LOOP over `items` with a BRANCH (label evaluation on) holding one SEQUENCE labelled `%items% == %target%`. The SEQUENCE has a MAP setting `position` = `%$iteration%` (the 1-based loop counter) and an EXIT from `$loop`. The first match records its position and stops the loop; no match leaves `0`.

## Package contents

`position_of.zip` is the Integration Server package exported from the Workbench Flow simulator (package `WorkbenchFlows` 1.0): `manifest.v3` and the service files `node.ndf` and `flow.xml` under `ns/challenge/position_of/solve/`.

All 2 sample tests and the hidden tests passed on the site.
