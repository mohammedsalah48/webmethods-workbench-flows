# Add an entry to a list

Topic: Lists | Difficulty: Easy | 10 points | webMethods Workbench flow challenge (`challenge.append_item:solve`)

## Task

Given `items` (String List) and `item`, return `items` with the new entry added at the end.

## Signature

```
INPUTS: items (String List), item (String)
OUTPUTS: items (String List)
```

## Solution

One INVOKE of `pub.list:appendToStringList` with `toList` = items and `fromItem` = item; output `toList` -> `items`.

The service copies the list and appends, so the same variable can be both input and output.

## Package contents

`append_item.zip` is the Integration Server package exported from the Workbench Flow simulator (package `WorkbenchFlows` 1.0): `manifest.v3` and the service files `node.ndf` and `flow.xml` under `ns/challenge/append_item/solve/`.

All 2 sample tests and all 1 hidden test passed on the site.
