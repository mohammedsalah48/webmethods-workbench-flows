# Pick out the open orders

Topic: Loops | Difficulty: Hard | 40 points | webMethods Workbench flow challenge (`challenge.open_orders:solve`)

## Task

Given `orders`, a Document List where each order has `id` and `status`, return `openIds`: a String List with the ids of the orders whose status is OPEN, in their original order, and `openCount`: how many there are.

Example: A1 OPEN, A2 CLOSED, A3 OPEN gives `[A1, A3]` and openCount 2.

## Signature

```
INPUTS: orders (Document List: id String, status String)
OUTPUTS: openIds (String List), openCount (String)
```

## Solution

A LOOP over `orders` with output array `openIds`. The body is a BRANCH on `orders/status` with one labelled MAP `OPEN` that links `orders/id` -> `openIds`. Closed orders match no label, so `openIds` stays unset for them and the LOOP only collects the open ones, in order.

After the loop, `pub.list:sizeOfList` with `fromList` = openIds, `size` -> `openCount`.

## Package contents

`open_orders.zip` is the Integration Server package exported from the Workbench Flow simulator (package `WorkbenchFlows` 1.0): `manifest.v3` and the service files `node.ndf` and `flow.xml` under `ns/challenge/open_orders/solve/`.

All 2 sample tests and the 1 hidden test passed on the site.
