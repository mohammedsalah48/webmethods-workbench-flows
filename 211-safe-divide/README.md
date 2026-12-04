# Divide without failing

Topic: Error handling | Difficulty: Hard | 40 points | webMethods Workbench flow challenge (`challenge.safe_divide:solve`)

## Task

Given a and b, return the whole-number result of a divided by b in result and set status to OK.

If the division cannot be done (for example b is not a number), the service must not fail: return status = ERROR and result = 0.

## Signature

```
INPUTS: a (String), b (String)
OUTPUTS: result (String), status (String)
```

## Solution

A TRY holds pub.math:divideInts (num1 = a, num2 = b) writing value to result, then a MAP sets status to OK. The CATCH sets result to 0 and status to ERROR, so a bad divisor is reported instead of failing the service.

## Package contents

safe_divide.zip is the Integration Server package exported from the Workbench Flow simulator (package WorkbenchFlows 1.0): manifest.v3 and the service files node.ndf and flow.xml under ns/challenge/safe_divide/solve/.

All sample tests and the hidden tests passed on the site.
