# Transform every item in a list

Topic: Loops | Difficulty: Medium | 20 points | webMethods Workbench flow challenge (`challenge.loop_upper:solve`)

## Task

Given `names` (String List), return `upperNames`: the same names in the same order, in upper case.

Example: `[mona, omar]` gives `[MONA, OMAR]`.

## Signature

```
INPUTS: names (String List)
OUTPUTS: upperNames (String List)
```

## Solution

A LOOP with input array `names` and output array `upperNames`. Inside the body, one INVOKE of `pub.string:toUpper` with `inString` = names (the current item) and `value` -> `upperNames`. The LOOP collects `upperNames` from each pass into the output list, in order.

## Package contents

`loop_upper.zip` is the Integration Server package exported from the Workbench Flow simulator (package `WorkbenchFlows` 1.0): `manifest.v3` and the service files `node.ndf` and `flow.xml` under `ns/challenge/loop_upper/solve/`.

All 2 sample tests and the 1 hidden test passed on the site.
