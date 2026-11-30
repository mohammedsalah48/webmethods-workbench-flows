# Is the list empty?

Topic: Lists | Difficulty: Medium | 20 points | webMethods Workbench flow challenge (`challenge.empty_flag:solve`)

## Task

Given an optional `items` (String List), return `empty`: `true` when the list is missing or has no entries, otherwise `false`.

Example: `["a"]` gives `false`; no list at all gives `true`.

## Signature

```
INPUTS: items (String List, optional)
OUTPUTS: empty (String)
```

## Solution

One INVOKE of `pub.list:sizeOfList` with `fromList` = items. A missing list gives size 0, so the same check covers both cases.

Then a BRANCH on `%size% == 0` with label evaluation on:

- `%size% == 0` -> MAP that sets `empty` = `true`
- `$default` -> MAP that sets `empty` = `false`

## Package contents

`empty_flag.zip` is the Integration Server package exported from the Workbench Flow simulator (package `WorkbenchFlows` 1.0): `manifest.v3` and the service files `node.ndf` and `flow.xml` under `ns/challenge/empty_flag/solve/`.

All 2 sample tests and both hidden tests passed on the site.
