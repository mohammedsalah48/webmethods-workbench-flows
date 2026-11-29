# A required field inside a document

Topic: Validation | Difficulty: Medium | 20 points | webMethods Workbench flow challenge (`challenge.need_customer_id:solve`)

## Task

Given the document `order`, return `customerId` from `order/customer/id`. If that field is missing, fail with a message that contains `customer id is required`.

## Signature

```
INPUTS: order (Document)
OUTPUTS: customerId (String)
```

## Solution

One BRANCH step switched on the path `order/customer/id`:

- label `$null` is an EXIT step (`from $flow`, signal FAILURE, message `customer id is required`)
- label `$default` sets `customerId` = `%order/customer/id%`

Switching on the nested path means a missing `customer` document and a missing `id` inside it both resolve to null and hit the same case.

## Package contents

`need_customer_id.zip` is the Integration Server package exported from the Workbench Flow simulator (package `WorkbenchFlows` 1.0): `manifest.v3` and the service files `node.ndf` and `flow.xml` under `ns/challenge/need_customer_id/solve/`.

All 2 sample tests and all 2 hidden tests passed on the site.
