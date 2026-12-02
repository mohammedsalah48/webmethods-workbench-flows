# Keep the long names

Topic: Loops | Difficulty: Hard | 40 points | webMethods Workbench flow challenge (`challenge.long_names:solve`)

## Task

Given `names` (String List), return `long`: the names with more than 5 characters, in their original order, and `count`: how many there are. Every test has at least one long name.

Example: `[Mona, Mohamed, Li, Abdullah]` gives `[Mohamed, Abdullah]` and count `2`.

## Signature

```
INPUTS: names (String List)
OUTPUTS: long (String List), count (String)
```

## Solution

A LOOP over `names` with output array `long`. Body: `pub.string:length` (`inString` = names), `value` -> `len`, then a BRANCH with label evaluation on and one MAP labelled `%len% > 5` that links `names` -> `long`.

After the loop, `pub.list:sizeOfList` with `fromList` = long, `size` -> `count`.

## Package contents

`long_names.zip` is the Integration Server package exported from the Workbench Flow simulator (package `WorkbenchFlows` 1.0): `manifest.v3` and the service files `node.ndf` and `flow.xml` under `ns/challenge/long_names/solve/`.

All 2 sample tests and the hidden tests passed on the site.
