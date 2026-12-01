# Prefix every entry

Topic: Loops | Difficulty: Medium | 20 points | webMethods Workbench flow challenge (`challenge.loop_prefix:solve`)

## Task

Given `ids` (String List), return `refs`: each id with `ID-` in front.

Example: `[7, 12]` gives `[ID-7, ID-12]`.

## Signature

```
INPUTS: ids (String List)
OUTPUTS: refs (String List)
```

## Solution

A LOOP with input array `ids` and output array `refs`. Body: `pub.string:concat` with `inString1` set to the constant `ID-` and `inString2` = ids (the current item), `value` -> `refs`.

## Package contents

`loop_prefix.zip` is the Integration Server package exported from the Workbench Flow simulator (package `WorkbenchFlows` 1.0): `manifest.v3` and the service files `node.ndf` and `flow.xml` under `ns/challenge/loop_prefix/solve/`.

All 2 sample tests and the 1 hidden test passed on the site.
