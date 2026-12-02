# Initials of a team

Topic: Loops | Difficulty: Hard | 40 points | webMethods Workbench flow challenge (`challenge.initials_list:solve`)

## Task

Given `names` (String List), return `initials`: the first letter of each name, joined with nothing between them.

Example: `[Mona, Omar, Li]` gives `MOL`.

## Signature

```
INPUTS: names (String List)
OUTPUTS: initials (String)
```

## Solution

A LOOP over `names` with output array `letters`. Body: `pub.string:substring` with `inString` = names, `beginIndex` = `0`, `endIndex` = `1`, `value` -> `letters`.

Then `pub.string:makeString` with `elementList` = letters and no separator, `value` -> `initials`.

## Package contents

`initials_list.zip` is the Integration Server package exported from the Workbench Flow simulator (package `WorkbenchFlows` 1.0): `manifest.v3` and the service files `node.ndf` and `flow.xml` under `ns/challenge/initials_list/solve/`.

All 2 sample tests and the hidden tests passed on the site.
