# Split a path

Topic: Lists | Difficulty: Medium | 20 points | webMethods Workbench flow challenge (`challenge.path_segments:solve`)

## Task

Given `path`, such as `/orders/2024/open`, return `segments`: the parts between the slashes as a String List, and `depth`: how many parts there are.

Example: `/orders/2024/open` gives `[orders, 2024, open]` and depth `3`.

## Signature

```
INPUTS: path (String)
OUTPUTS: segments (String List), depth (String)
```

## Solution

`pub.string:tokenize` with `inString` = path and `delim` = `/`, output `valueList` -> `segments`. tokenize drops empty parts, so the leading slash gives no empty first entry.

Then `pub.list:sizeOfList` with `fromList` = segments, output `size` -> `depth`.

## Package contents

`path_segments.zip` is the Integration Server package exported from the Workbench Flow simulator (package `WorkbenchFlows` 1.0): `manifest.v3` and the service files `node.ndf` and `flow.xml` under `ns/challenge/path_segments/solve/`.

All 2 sample tests and the 1 hidden test passed on the site.
