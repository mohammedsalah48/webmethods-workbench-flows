# Check a money format

Topic: Validation | Difficulty: Medium | 20 points | webMethods Workbench flow challenge (`challenge.amount_format:solve`)

## Task

Given `amount`, return `valid`: true when it is one or more digits, a dot, and exactly two digits (for example 12.50), otherwise false. The service must not fail.

## Signature

```
INPUTS: amount (String)
OUTPUTS: valid (String)
```

## Solution

One BRANCH step switched on `amount`:

- regex label `/^[0-9]+\.[0-9]{2}$/` sets `valid` = true
- label `$default` sets `valid` = false

Both cases set an output, so the service never signals FAILURE. `12.5`, `12.500`, `12,50`, `.50` and a blank all return false.

## Package contents

`amount_format.zip` is the Integration Server package exported from the Workbench Flow simulator (package `WorkbenchFlows` 1.0): `manifest.v3` and the service files `node.ndf` and `flow.xml` under `ns/challenge/amount_format/solve/`.

All 2 sample tests and all 5 hidden tests passed on the site.
