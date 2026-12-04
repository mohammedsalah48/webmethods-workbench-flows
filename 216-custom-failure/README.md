# Fail with a better message

Topic: Error handling | Difficulty: Hard | 40 points | webMethods Workbench flow challenge (`challenge.custom_failure:solve`)

## Task

Given orderId and payload, a JSON string, return customer from the JSON.

When the JSON cannot be read, the technical message is no use to the caller. Fail instead with the message order followed by the order id and could not be read. Example: order A1 could not be read.

## Signature

```
INPUTS: orderId (String), payload (String)
OUTPUTS: customer (String)
```

## Solution

A TRY holds pub.json:jsonStringToDocument (jsonString = payload) writing document to doc, then a MAP links doc/customer to customer. The CATCH holds an EXIT step with from = $flow, signal = FAILURE and message order %orderId% could not be read, so a payload that will not parse fails with the readable message instead of the parser's own text.

## Package contents

custom_failure.zip is the Integration Server package exported from the Workbench Flow simulator (package WorkbenchFlows 1.0): manifest.v3 and the service files node.ndf and flow.xml under ns/challenge/custom_failure/solve/.

All sample tests and the hidden tests passed on the site.
