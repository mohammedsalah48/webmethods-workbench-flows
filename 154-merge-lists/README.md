# Join two lists

Topic: Lists | Difficulty: Easy | 10 points | webMethods Workbench flow challenge (`challenge.merge_lists:solve`)

## Task

Given `first` and `second` (String Lists), return `all`: the entries of `first` followed by the entries of `second`.

## Signature

```
INPUTS: first (String List), second (String List)
OUTPUTS: all (String List)
```

## Solution

One INVOKE of `pub.list:appendToStringList` with `toList` = first and `fromList` = second; output `toList` -> `all`.

`fromList` appends a whole list, so the order is first then second with no loop.

## Package contents

`merge_lists.zip` is the Integration Server package exported from the Workbench Flow simulator (package `WorkbenchFlows` 1.0): `manifest.v3` and the service files `node.ndf` and `flow.xml` under `ns/challenge/merge_lists/solve/`.

All 2 sample tests and all 1 hidden test passed on the site.
