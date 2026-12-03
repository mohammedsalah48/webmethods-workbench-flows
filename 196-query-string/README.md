# Build a query string

Topic: Loops | Difficulty: Hard | 40 points | webMethods Workbench flow challenge (`challenge.query_string:solve`)

## Task

Given `params` (Document List with `key` and `value`), return `query`: each pair written as `key=value`, joined with `&`.

Example: two parameters page/2 and size/50 give `page=2&size=50`.

## Signature

```
INPUTS: params (Document List: key String, value String)
OUTPUTS: query (String)
```

## Solution

A LOOP over `params` with output array `parts`. Body: `pub.string:concat` (`inString1` = `params/key`, `inString2` = `=`) -> `pair`, then `pub.string:concat` (`inString1` = pair, `inString2` = `params/value`) -> `parts`. Each pass appends one `key=value` pair.

Then `pub.string:makeString` (`elementList` = parts, `separator` = `&`) -> `query`. The separator goes between pairs only, so a single parameter has no trailing `&`.

## Package contents

`query_string.zip` is the Integration Server package exported from the Workbench Flow simulator (package `WorkbenchFlows` 1.0): `manifest.v3` and the service files `node.ndf` and `flow.xml` under `ns/challenge/query_string/solve/`.

All sample tests and the hidden test passed on the site.
