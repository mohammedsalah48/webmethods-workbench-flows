# Total the items in a JSON order

Topic: JSON | Difficulty: Hard | 40 points | webMethods Workbench flow challenge (`challenge.json_total:solve`)

## Task

Given `payload`, a JSON string such as `{"items":[{"price":"5","qty":"2"},{"price":"3","qty":"1"}]}`, return `total`: the sum of price x qty over all items, as a whole number.

## Signature

```
INPUTS: payload (String)
OUTPUTS: total (String)
```

## Solution

`pub.json:jsonStringToDocument` (`jsonString` = payload) -> `doc`.

A MAP sets `total` = `0`. A LOOP over `doc/items` (the parsed item list): `pub.math:multiplyInts` (`num1` = `doc/items/price`, `num2` = `doc/items/qty`) -> `lineTotal`, then `pub.math:addInts` (`num1` = total, `num2` = lineTotal) -> `total`. The running total is returned as `total`.

## Package contents

`json_total.zip` is the Integration Server package exported from the Workbench Flow simulator (package `WorkbenchFlows` 1.0): `manifest.v3` and the service files `node.ndf` and `flow.xml` under `ns/challenge/json_total/solve/`.

All sample tests and the hidden test passed on the site.
