# Count a list

Topic: Lists | Difficulty: Easy | 10 points | webMethods Workbench flow challenge (`challenge.list_size:solve`)

## Task

Given `items` (String List), return `count`: how many entries it has.

## Signature

```
INPUTS: items (String List)
OUTPUTS: count (String)
```

## Solution

One INVOKE of `pub.list:sizeOfList` with `fromList` = items; output `size` -> `count`.

sizeOfList returns 0 for a missing list, so no separate null check is needed.

## Package contents

`list_size.zip` is the Integration Server package exported from the Workbench Flow simulator (package `WorkbenchFlows` 1.0): `manifest.v3` and the service files `node.ndf` and `flow.xml` under `ns/challenge/list_size/solve/`.

All 2 sample tests and all 1 hidden test passed on the site.
