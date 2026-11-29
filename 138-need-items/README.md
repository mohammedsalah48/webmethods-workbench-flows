# An order needs items

Topic: Validation | Difficulty: Medium | 20 points | webMethods Workbench flow challenge (`challenge.need_items:solve`)

## Task

Given `items` (String List), return `count`: how many there are. If the list is empty or missing, fail with a message that contains `order has no items`.

## Signature

```
INPUTS: items (String List)
OUTPUTS: count (String)
```

## Solution

1. INVOKE `pub.list:sizeOfList` with `fromList` = items, output `size`. It returns 0 for a missing list, so no separate null check is needed.
2. BRANCH with *evaluate labels*:
   - `%size% > 0` sets `count` = `%size%`
   - `$default` is an EXIT step (`from $flow`, signal FAILURE, message `order has no items`)

## Package contents

`need_items.zip` is the Integration Server package exported from the Workbench Flow simulator (package `WorkbenchFlows` 1.0): `manifest.v3` and the service files `node.ndf` and `flow.xml` under `ns/challenge/need_items/solve/`.

All 2 sample tests and all 2 hidden tests passed on the site.
