# Count the documents in a list

Topic: Lists | Difficulty: Easy | 10 points | webMethods Workbench flow challenge (`challenge.count_orders:solve`)

## Task

Given `orders` (Document List), return `count`: how many orders there are.

## Signature

```
INPUTS: orders (Document List of id)
OUTPUTS: count (String)
```

## Solution

One INVOKE of `pub.list:sizeOfList` with `fromList` = orders; output `size` -> `count`.

The same service counts a Document List as well as a String List, and returns 0 when the list is missing.

## Package contents

`count_orders.zip` is the Integration Server package exported from the Workbench Flow simulator (package `WorkbenchFlows` 1.0): `manifest.v3` and the service files `node.ndf` and `flow.xml` under `ns/challenge/count_orders/solve/`.

All 2 sample tests and all 1 hidden test passed on the site.
