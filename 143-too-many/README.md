# Limit the size of a batch

Topic: Validation | Difficulty: Medium | 20 points | webMethods Workbench flow challenge (`challenge.too_many:solve`)

## Task

Given `ids` (String List), return `count`. A batch may hold at most 5 entries: with more, fail with a message that contains `too many items`.

## Signature

```
INPUTS: ids (String List)
OUTPUTS: count (String)
```

## Solution

1. INVOKE `pub.list:sizeOfList` with `fromList` = ids, output `size`.
2. BRANCH with *evaluate labels*:
   - `%size% > 5` is an EXIT step (`from $flow`, signal FAILURE, message `too many items: %size%`)
   - `$default` sets `count` = `%size%`

A missing or empty list sizes to 0 and simply returns count 0.

## Package contents

`too_many.zip` is the Integration Server package exported from the Workbench Flow simulator (package `WorkbenchFlows` 1.0): `manifest.v3` and the service files `node.ndf` and `flow.xml` under `ns/challenge/too_many/solve/`.

All 2 sample tests and all 2 hidden tests passed on the site.
