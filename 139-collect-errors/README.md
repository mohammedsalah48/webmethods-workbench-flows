# Report every problem at once

Topic: Validation | Difficulty: Hard | 40 points | webMethods Workbench flow challenge (`challenge.collect_errors:solve`)

## Task

Check two rules and report all the problems instead of stopping at the first. The service must not fail.

- If `name` is missing, add `name is required` to the String List `errors`.
- If `quantity` is missing or not greater than 0, add `quantity must be positive`.

Return `errorCount` and `valid` (true when there are no errors, otherwise false). Keep the messages in the order above.

## Signature

```
INPUTS: name (String), quantity (String)
OUTPUTS: valid (String), errorCount (String), errors (String List)
```

## Solution

Four steps, in this order:

1. BRANCH (evaluate labels) with a single INVOKE kid labelled `%name% == $null` that runs `pub.list:appendToStringList` (`toList` = errors, `fromItem` = `name is required`, output `toList` → errors). The `$default` kid is a no-op MAP, so nothing happens when the name is present.
2. The same shape for `%quantity% == $null || %quantity% <= 0`, appending `quantity must be positive`.
3. INVOKE `pub.list:sizeOfList` with `fromList` = errors, output `size` → `errorCount`.
4. BRANCH (evaluate labels): `%errorCount% > 0` sets `valid` = false, `$default` sets `valid` = true.

Because each rule has its own BRANCH the flow never stops at the first problem, the messages keep the required order, and nothing signals FAILURE. A missing input never reaches the pipeline as an empty string in the simulator, so the `$null` test is the right check for "missing".

## Package contents

`collect_errors.zip` is the Integration Server package exported from the Workbench Flow simulator (package `WorkbenchFlows` 1.0): `manifest.v3` and the service files `node.ndf` and `flow.xml` under `ns/challenge/collect_errors/solve/`.

All 2 sample tests and all 3 hidden tests passed on the site.
