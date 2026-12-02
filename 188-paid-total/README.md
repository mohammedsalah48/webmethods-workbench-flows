# Total the paid invoices

Topic: Loops | Difficulty: Hard | 40 points | webMethods Workbench flow challenge (`challenge.paid_total:solve`)

## Task

Given `invoices` (Document List with `status` and a whole-number `amount`), return `total`: the sum of the amounts of the invoices whose status is `PAID`. With none, the total is 0.

Example: PAID 100, OPEN 50, PAID 25 gives `125`.

## Signature

```
INPUTS: invoices (Document List: status String, amount String)
OUTPUTS: total (String)
```

## Solution

A MAP sets `total` = `0`. A LOOP over `invoices` with a BRANCH on `invoices/status`. The branch has one SEQUENCE labelled `PAID` holding `pub.math:addInts` (`num1` = total, `num2` = invoices/amount), `value` -> `total`. Other statuses match nothing and are skipped.

## Package contents

`paid_total.zip` is the Integration Server package exported from the Workbench Flow simulator (package `WorkbenchFlows` 1.0): `manifest.v3` and the service files `node.ndf` and `flow.xml` under `ns/challenge/paid_total/solve/`.

All 2 sample tests and the hidden tests passed on the site.
