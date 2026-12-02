# Average of a field

Topic: Loops | Difficulty: Hard | 40 points | webMethods Workbench flow challenge (`challenge.avg_price:solve`)

## Task

Given `products` (Document List, each with a decimal `price`), return `average`: the average price with exactly two decimal places.

Example: prices 10 and 15 give `12.50`.

## Signature

```
INPUTS: products (Document List: name String, price String)
OUTPUTS: average (String)
```

## Solution

A LOOP over `products` with output array `prices`; the body is a MAP linking `products/price` -> `prices`. Then:

1. `pub.math:addFloatList` (`numList` = prices), `value` -> `sum`
2. `pub.list:sizeOfList` (`fromList` = prices), `size` -> `n`
3. `pub.math:divideFloats` (`num1` = sum, `num2` = n), `value` -> `avg`
4. `pub.math:roundNumber` (`num` = avg, `numberOfDigits` = `2`), `roundedNumber` -> `average`

roundNumber returns a fixed two-decimal string, so `12.5` becomes `12.50`.

## Package contents

`avg_price.zip` is the Integration Server package exported from the Workbench Flow simulator (package `WorkbenchFlows` 1.0): `manifest.v3` and the service files `node.ndf` and `flow.xml` under `ns/challenge/avg_price/solve/`.

All 2 sample tests and the hidden tests passed on the site.
