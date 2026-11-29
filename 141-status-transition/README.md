# Allow only valid status changes

Topic: Validation | Difficulty: Hard | 40 points | webMethods Workbench flow challenge (`challenge.status_transition:solve`)

## Task

An order moves from status `from` to status `to`. Only these changes are allowed:

- NEW to PAID
- PAID to SHIPPED
- SHIPPED to DELIVERED
- NEW to CANCELLED
- PAID to CANCELLED

For an allowed change set `allowed` to true. For any other, fail with a message that contains `invalid transition`.

## Signature

```
INPUTS: from (String), to (String)
OUTPUTS: allowed (String)
```

## Solution

A BRANCH on `from` whose cases are themselves BRANCH steps on `to`:

- case `NEW` -> BRANCH on `to`: `PAID` sets allowed = true, `CANCELLED` sets allowed = true, `$default` EXITs $flow FAILURE
- case `PAID` -> BRANCH on `to`: `SHIPPED` / `CANCELLED` set allowed = true, `$default` EXITs
- case `SHIPPED` -> BRANCH on `to`: `DELIVERED` sets allowed = true, `$default` EXITs
- `$default` (any other starting status, including a missing one) EXITs

Every failing case uses an EXIT step with `from $flow`, signal FAILURE and the message `invalid transition from %from% to %to%`, so the message always names the pair that was rejected and contains the required phrase.

## Package contents

`status_transition.zip` is the Integration Server package exported from the Workbench Flow simulator (package `WorkbenchFlows` 1.0): `manifest.v3` and the service files `node.ndf` and `flow.xml` under `ns/challenge/status_transition/solve/`.

All 2 sample tests and all 6 hidden tests passed on the site.
