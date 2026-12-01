# Total the lines of an order

Topic: Loops | Difficulty: Hard | 40 points | webMethods Workbench flow challenge (`challenge.order_lines_total:solve`)

## Task

Given `order`, a document with a list `lines` where each line has whole numbers `qty` and `price`, return `total`: the sum of qty x price over all lines, and `lineCount`.

Example: lines (2 x 10) and (1 x 5) give total 25 and lineCount 2.

## Signature

```
INPUTS: order (Document: lines Document List of qty String, price String)
OUTPUTS: total (String), lineCount (String)
```

## Solution

1. `pub.list:sizeOfList` with `fromList` = order/lines, `size` -> `lineCount` (done before the loop).
2. MAP sets `total` = `0`.
3. LOOP over `order/lines`. Per line: `pub.math:multiplyInts` (`num1` = order/lines/qty, `num2` = order/lines/price), `value` -> `lineTotal`; then `pub.math:addInts` (`num1` = total, `num2` = lineTotal), `value` -> `total`.

## Package contents

`order_lines_total.zip` is the Integration Server package exported from the Workbench Flow simulator (package `WorkbenchFlows` 1.0): `manifest.v3` and the service files `node.ndf` and `flow.xml` under `ns/challenge/order_lines_total/solve/`.

All 2 sample tests and the 1 hidden test passed on the site.
