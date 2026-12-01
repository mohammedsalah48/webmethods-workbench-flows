# Total a field across documents

Topic: Loops | Difficulty: Medium | 20 points | webMethods Workbench flow challenge (`challenge.doc_total:solve`)

## Task

Given `payments` (Document List, each with a whole-number `amount`), return `total`: the sum of all amounts.

Example: amounts 10 and 15 give `25`.

## Signature

```
INPUTS: payments (Document List: ref String, amount String)
OUTPUTS: total (String)
```

## Solution

A MAP sets `total` = `0`. Then a LOOP over `payments` with one INVOKE of `pub.math:addInts` (`num1` = total, `num2` = payments/amount), `value` -> `total`. The running total is carried across passes.

## Package contents

`doc_total.zip` is the Integration Server package exported from the Workbench Flow simulator (package `WorkbenchFlows` 1.0): `manifest.v3` and the service files `node.ndf` and `flow.xml` under `ns/challenge/doc_total/solve/`.

All 2 sample tests and the 1 hidden test passed on the site.
