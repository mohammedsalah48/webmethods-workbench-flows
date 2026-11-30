# Join a list into text

Topic: Lists | Difficulty: Easy | 10 points | webMethods Workbench flow challenge (`challenge.join_list:solve`)

## Task

Given `items` (String List), return `text`: the items joined with a comma and a space.

Example: [red, green, blue] gives `red, green, blue`. You do not need a LOOP.

## Signature

```
INPUTS: items (String List)
OUTPUTS: text (String)
```

## Solution

One INVOKE of `pub.string:makeString` with `elementList` = items and `separator` = `, ` (comma, space); output `value` -> `text`.

makeString puts the separator between elements only, so there is no trailing comma and a single-item list comes back unchanged.

## Package contents

`join_list.zip` is the Integration Server package exported from the Workbench Flow simulator (package `WorkbenchFlows` 1.0): `manifest.v3` and the service files `node.ndf` and `flow.xml` under `ns/challenge/join_list/solve/`.

All 2 sample tests and all 1 hidden test passed on the site.
