# Split on several separators

Topic: Lists | Difficulty: Medium | 20 points | webMethods Workbench flow challenge (`challenge.multi_delim:solve`)

## Task

Given `text`, values separated by commas, semicolons or spaces (possibly several in a row), return `parts` as a String List.

Example: `a,b; c d` gives [a, b, c, d].

## Signature

```
INPUTS: text (String)
OUTPUTS: parts (String List)
```

## Solution

One INVOKE of `pub.string:tokenize` with `inString` = text and `delim` = `,; ` (comma, semicolon, space); output `valueList` -> `parts`.

tokenize reads the delimiter as a character class and collapses runs of it, so `a,b; c d`, `a,,b` and `a ; b` all split cleanly with no empty entries.

## Package contents

`multi_delim.zip` is the Integration Server package exported from the Workbench Flow simulator (package `WorkbenchFlows` 1.0): `manifest.v3` and the service files `node.ndf` and `flow.xml` under `ns/challenge/multi_delim/solve/`.

All 2 sample tests and all 1 hidden test passed on the site.
