# Always clean up

Topic: Error handling | Difficulty: Hard | 40 points | webMethods Workbench flow challenge (`challenge.finally_flag:solve`)

## Task

Given qty and price, return total = qty x price and status = OK. When the multiplication fails, return status = ERROR and no failure. In both cases done must be true when the service ends.

## Signature

```
INPUTS: qty (String), price (String)
OUTPUTS: total (String), status (String), done (String)
```

## Solution

A TRY holds pub.math:multiplyInts (num1 = qty, num2 = price) writing value to total, then a MAP sets status to OK. The CATCH sets status to ERROR, and the FINALLY after it sets done to true, so done is set on the success path and the failure path alike.

## Package contents

finally_flag.zip is the Integration Server package exported from the Workbench Flow simulator (package WorkbenchFlows 1.0): manifest.v3 and the service files node.ndf and flow.xml under ns/challenge/finally_flag/solve/.

All sample tests and the hidden tests passed on the site.
