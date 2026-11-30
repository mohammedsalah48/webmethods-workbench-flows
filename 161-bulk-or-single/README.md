# Classify a shipment by size

Topic: Lists | Difficulty: Medium | 20 points | webMethods Workbench flow challenge (`challenge.bulk_or_single:solve`)

## Task

Given `items` (String List), return `type`: `bulk` when there are more than 3 entries, otherwise `single`.

Example: `["a","b","c","d"]` gives `bulk`; `["a"]` gives `single`.

## Signature

```
INPUTS: items (String List)
OUTPUTS: type (String)
```

## Solution

One INVOKE of `pub.list:sizeOfList` with `fromList` = items, then a BRANCH on `%size% > 3`:

- `%size% > 3` -> MAP that sets `type` = `bulk`
- `$default` -> MAP that sets `type` = `single`

The BRANCH runs with label evaluation on, so the comparison is evaluated against the pipeline variable. `$default` catches exactly 3 or fewer entries, including an empty list.

## Package contents

`bulk_or_single.zip` is the Integration Server package exported from the Workbench Flow simulator (package `WorkbenchFlows` 1.0): `manifest.v3` and the service files `node.ndf` and `flow.xml` under `ns/challenge/bulk_or_single/solve/`.

All 2 sample tests and both hidden tests passed on the site.
