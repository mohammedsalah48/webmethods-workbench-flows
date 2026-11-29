# Find the first bad line

Topic: Validation | Difficulty: Hard | 40 points | webMethods Workbench flow challenge (`challenge.validate_lines:solve`)

## Task

Given `quantities` (String List of whole numbers), check each one in order. At the first value that is not greater than 0, fail with the message `line N is invalid`, where N is the position of that value counting from 1.

If every value is fine, set `status` to OK and return `checked`: how many values there are.

## Signature

```
INPUTS: quantities (String List)
OUTPUTS: status (String), checked (String)
```

## Solution

1. LOOP over `quantities`. Its only kid is a BRANCH with *evaluate labels*: `%quantities% > 0` is a no-op MAP, `$default` is an EXIT step (`from $flow`, signal FAILURE, message `line %$iteration% is invalid`). `$iteration` is the loop's 1-based counter, so the message names the offending position.
2. After the loop, INVOKE `pub.list:sizeOfList` on `quantities` (the LOOP restores the original list) -> `checked`.
3. A MAP sets `status` = OK.

The EXIT leaves the whole flow at the first bad value, so no later line is inspected.

## Package contents

`validate_lines.zip` is the Integration Server package exported from the Workbench Flow simulator (package `WorkbenchFlows` 1.0): `manifest.v3` and the service files `node.ndf` and `flow.xml` under `ns/challenge/validate_lines/solve/`.

All 2 sample tests and all 3 hidden tests passed on the site.
