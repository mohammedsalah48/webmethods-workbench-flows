# Check a product code format

Topic: Validation | Difficulty: Medium | 20 points | webMethods Workbench flow challenge (`challenge.sku_format:solve`)

## Task

A valid sku is three upper-case letters, a dash, then four digits, for example ABC-1234. Set `status` to OK for a valid value; otherwise fail with a message that contains `invalid sku`.

## Signature

```
INPUTS: sku (String)
OUTPUTS: status (String)
```

## Solution

One BRANCH step switched on `sku`:

- regex label `/^[A-Z]{3}-[0-9]{4}$/` sets `status` = OK
- label `$default` is an EXIT step (`from $flow`, signal FAILURE, message `invalid sku: %sku%`)

The pattern is anchored and case-sensitive, so lower-case letters, two letters, three digits or a missing dash all fail.

## Package contents

`sku_format.zip` is the Integration Server package exported from the Workbench Flow simulator (package `WorkbenchFlows` 1.0): `manifest.v3` and the service files `node.ndf` and `flow.xml` under `ns/challenge/sku_format/solve/`.

All 2 sample tests and all 4 hidden tests passed on the site.
