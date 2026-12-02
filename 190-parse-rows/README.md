# Turn rows of text into documents

Topic: Loops | Difficulty: Hard | 40 points | webMethods Workbench flow challenge (`challenge.parse_rows:solve`)

## Task

Given `rows` (String List), each row in the form `name;qty`, return `items`: a Document List with `name` and `qty` for each row.

Example: `Widget;4` becomes a document with name Widget and qty 4.

## Signature

```
INPUTS: rows (String List)
OUTPUTS: items (Document List: name String, qty String)
```

## Solution

A LOOP over `rows` with output array `items`. Body: two INVOKEs of `pub.string:replace` with `useRegex` = `true` on `inString` = rows:

- search `^(.*);.*$`, replace `$1`, `value` -> `items/name`
- search `^.*;(.*)$`, replace `$1`, `value` -> `items/qty`

Each pass builds a fresh `items` document and the LOOP collects it.

## Package contents

`parse_rows.zip` is the Integration Server package exported from the Workbench Flow simulator (package `WorkbenchFlows` 1.0): `manifest.v3` and the service files `node.ndf` and `flow.xml` under `ns/challenge/parse_rows/solve/`.

All 2 sample tests and the hidden tests passed on the site.
