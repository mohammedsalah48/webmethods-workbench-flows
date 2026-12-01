# Number the lines

Topic: Loops | Difficulty: Medium | 20 points | webMethods Workbench flow challenge (`challenge.numbered_lines:solve`)

## Task

Given `items` (String List), return `lines`: each entry with its position in front, in the form `1. first`.

Example: `[pack, ship]` gives `[1. pack, 2. ship]`.

## Signature

```
INPUTS: items (String List)
OUTPUTS: lines (String List)
```

## Solution

A LOOP with input array `items` and output array `lines`. Body: a MAP sets `prefix` = `%$iteration%. ` (the 1-based loop counter, a dot and a space), then `pub.string:concat` with `inString1` = prefix and `inString2` = items (the current item), `value` -> `lines`.

## Package contents

`numbered_lines.zip` is the Integration Server package exported from the Workbench Flow simulator (package `WorkbenchFlows` 1.0): `manifest.v3` and the service files `node.ndf` and `flow.xml` under `ns/challenge/numbered_lines/solve/`.

All 2 sample tests and the 1 hidden test passed on the site.
