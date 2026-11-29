# Age must be in range

Topic: Validation | Difficulty: Medium | 20 points | webMethods Workbench flow challenge (`challenge.age_range:solve`)

## Task

Given a whole number `age`, set `status` to OK when it is from 18 to 65 inclusive. Otherwise fail with a message that contains `age must be between 18 and 65`.

## Signature

```
INPUTS: age (String)
OUTPUTS: status (String)
```

## Solution

One BRANCH step with *evaluate labels* on:

- `%age% >= 18 && %age% <= 65` sets `status` = OK
- `$default` is an EXIT step (`from $flow`, signal FAILURE, message `age must be between 18 and 65`)

The label expressions compare numerically because both sides are numbers, so `age = 18` and `age = 65` pass and `17` / `66` fail with the required message.

## Package contents

`age_range.zip` is the Integration Server package exported from the Workbench Flow simulator (package `WorkbenchFlows` 1.0): `manifest.v3` and the service files `node.ndf` and `flow.xml` under `ns/challenge/age_range/solve/`.

All 2 sample tests and all 4 hidden tests passed on the site.
