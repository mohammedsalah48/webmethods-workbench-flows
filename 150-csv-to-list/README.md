# Split and clean a comma-separated value

Topic: Validation | Difficulty: Medium | 20 points | webMethods Workbench flow challenge (`challenge.csv_to_list:solve`)

## Task

Given `csv`, text with values separated by commas, return `items`: a String List of the values with surrounding spaces removed, and `count`: how many there are.

Example: `red, green ,blue` gives [red, green, blue] and 3.

## Signature

```
INPUTS: csv (String)
OUTPUTS: items (String List), count (String)
```

## Solution

1. INVOKE `pub.string:tokenize` with `inString` = csv and `delim` = `,`, output `valueList` -> `valueList`. Tokenize drops empty pieces, so a trailing comma or two commas in a row do not create blank entries.
2. LOOP over `valueList` with `items` as the output array; the kid is an INVOKE of `pub.string:trim` (`inString` = valueList, output `value` -> `items`), so each element is trimmed and collected.
3. INVOKE `pub.list:sizeOfList` with `fromList` = items, output `size` -> `count`.

## Package contents

`csv_to_list.zip` is the Integration Server package exported from the Workbench Flow simulator (package `WorkbenchFlows` 1.0): `manifest.v3` and the service files `node.ndf` and `flow.xml` under `ns/challenge/csv_to_list/solve/`.

All 2 sample tests and all 1 hidden test passed on the site.
