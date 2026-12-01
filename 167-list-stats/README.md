# Summarise a list

Topic: Lists | Difficulty: Medium | 20 points | webMethods Workbench flow challenge (`challenge.list_stats:solve`)

## Task

Given `numbers` (String List of whole numbers), return a document `stats` with four fields: `count`, `total`, `highest` and `lowest`.

Example: `[4, 9, 1]` gives count 3, total 14, highest 9, lowest 1.

## Signature

```
INPUTS: numbers (String List)
OUTPUTS: stats (Document: count, total, highest, lowest, all String)
```

## Solution

Four INVOKEs, each reading `numbers` and writing straight into a field of the `stats` document through a path mapping:

- `pub.list:sizeOfList` (`fromList`), `size` -> `stats/count`
- `pub.math:addIntList` (`numList`), `value` -> `stats/total`
- `pub.math:max` (`numList`), `maxValue` -> `stats/highest`
- `pub.math:min` (`numList`), `minValue` -> `stats/lowest`

## Package contents

`list_stats.zip` is the Integration Server package exported from the Workbench Flow simulator (package `WorkbenchFlows` 1.0): `manifest.v3` and the service files `node.ndf` and `flow.xml` under `ns/challenge/list_stats/solve/`.

All 2 sample tests and the 1 hidden test passed on the site.
