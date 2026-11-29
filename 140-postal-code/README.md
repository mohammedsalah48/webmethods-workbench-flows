# Check a postal code

Topic: Validation | Difficulty: Easy | 10 points | webMethods Workbench flow challenge (`challenge.postal_code:solve`)

## Task

Given `postalCode`, return `result`: valid when it is exactly five digits, otherwise invalid.

## Signature

```
INPUTS: postalCode (String)
OUTPUTS: result (String)
```

## Solution

One BRANCH step switched on `postalCode`:

- regex label `/^[0-9]{5}$/` sets `result` = valid
- label `$default` sets `result` = invalid

The anchors make the pattern match the whole value, so six digits, four digits, letters or a blank all fall to `$default`.

## Package contents

`postal_code.zip` is the Integration Server package exported from the Workbench Flow simulator (package `WorkbenchFlows` 1.0): `manifest.v3` and the service files `node.ndf` and `flow.xml` under `ns/challenge/postal_code/solve/`.

All 2 sample tests and all 3 hidden tests passed on the site.
