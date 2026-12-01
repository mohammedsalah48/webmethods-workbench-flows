# Collect one field from every document

Topic: Loops | Difficulty: Medium | 20 points | webMethods Workbench flow challenge (`challenge.order_ids:solve`)

## Task

Given `orders` (Document List), return `ids`: a String List with the `id` of each order.

Example: `[{A1, 5}, {A2, 7}]` gives `[A1, A2]`.

## Signature

```
INPUTS: orders (Document List: id String, total String)
OUTPUTS: ids (String List)
```

## Solution

A LOOP with input array `orders` and output array `ids`. Body: a MAP that links `orders/id` (the id of the current order) -> `ids`. The LOOP collects one value per pass, in order.

## Package contents

`order_ids.zip` is the Integration Server package exported from the Workbench Flow simulator (package `WorkbenchFlows` 1.0): `manifest.v3` and the service files `node.ndf` and `flow.xml` under `ns/challenge/order_ids/solve/`.

All 2 sample tests and the 1 hidden test passed on the site.
