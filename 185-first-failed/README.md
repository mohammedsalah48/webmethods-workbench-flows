# Stop at the first failure

Topic: Loops | Difficulty: Hard | 40 points | webMethods Workbench flow challenge (`challenge.first_failed:solve`)

## Task

Given `orders` (Document List with `id` and `status`), return `failedId`: the id of the first order whose status is `FAILED`. If there is none, return `none`.

Example: A1 OK, A2 FAILED, A3 FAILED gives `A2`.

## Signature

```
INPUTS: orders (Document List: id String, status String)
OUTPUTS: failedId (String)
```

## Solution

A MAP sets `failedId` = `none`. Then a LOOP over `orders` with a BRANCH on `orders/status`. The branch has one SEQUENCE labelled `FAILED` with two steps: a MAP linking `orders/id` -> `failedId`, then an EXIT from `$loop` (signal SUCCESS). The first failed order sets the id and leaves the loop, so later failed orders cannot overwrite it. With no failed order the default `none` stays.

## Package contents

`first_failed.zip` is the Integration Server package exported from the Workbench Flow simulator (package `WorkbenchFlows` 1.0): `manifest.v3` and the service files `node.ndf` and `flow.xml` under `ns/challenge/first_failed/solve/`.

All 2 sample tests and the hidden tests passed on the site.
