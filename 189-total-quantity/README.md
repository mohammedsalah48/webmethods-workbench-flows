# A loop inside a loop

Topic: Loops | Difficulty: Hard | 40 points | webMethods Workbench flow challenge (`challenge.total_quantity:solve`)

## Task

Given `orders` (Document List). Each order has `lines` (Document List), and each line has a whole-number `qty`. Return `total`: the sum of qty over every line of every order.

Example: lines 2, 3 and 5 give `10`.

## Signature

```
INPUTS: orders (Document List: id String, lines Document List of qty String)
OUTPUTS: total (String)
```

## Solution

A MAP sets `total` = `0`. An outer LOOP over `orders` holds an inner LOOP over `orders/lines`. The inner body is `pub.math:addInts` (`num1` = total, `num2` = orders/lines/qty), `value` -> `total`.

## Package contents

`total_quantity.zip` is the Integration Server package exported from the Workbench Flow simulator (package `WorkbenchFlows` 1.0): `manifest.v3` and the service files `node.ndf` and `flow.xml` under `ns/challenge/total_quantity/solve/`.

All 2 sample tests and the hidden tests passed on the site.
