# Add an entry at the start of a list

Topic: Lists | Difficulty: Medium | 20 points | webMethods Workbench flow challenge (`challenge.prepend_item:solve`)

## Task

Given `items` (String List) and `item`, return `result`: a list that starts with `item`, followed by all of `items`.

## Signature

```
INPUTS: items (String List), item (String)
OUTPUTS: result (String List)
```

## Solution

Two INVOKE steps of `pub.list:appendToStringList`, because the service always appends `fromList` before `fromItem` and cannot put an item in front on its own:

1. `fromItem` = item, no `toList` -> `toList` = result, which gives a one-element list [item].
2. `toList` = result, `fromList` = items -> `toList` = result, which appends the whole list behind it.

The second step drops `fromItem` in its input mapping first, otherwise the value left in the pipeline by step 1 would be appended a second time (that was the bug on the first submit: [a, b, c, a]).

## Package contents

`prepend_item.zip` is the Integration Server package exported from the Workbench Flow simulator (package `WorkbenchFlows` 1.0): `manifest.v3` and the service files `node.ndf` and `flow.xml` under `ns/challenge/prepend_item/solve/`.

All 2 sample tests and all 1 hidden test passed on the site.
