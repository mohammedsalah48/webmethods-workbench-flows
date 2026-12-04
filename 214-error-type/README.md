# Report what went wrong

Topic: Error handling | Difficulty: Hard | 40 points | webMethods Workbench flow challenge (`challenge.error_type:solve`)

## Task

Given a and b, divide a by b with whole-number division. When it works, return result and status = OK. When it fails, the service must not fail: return status = ERROR and errorType, the Java exception class of the failure.

Example: dividing by zero gives java.lang.ArithmeticException; a value that is not a number gives java.lang.NumberFormatException.

## Signature

```
INPUTS: a (String), b (String)
OUTPUTS: result (String), status (String), errorType (String)
```

## Solution

A TRY holds pub.math:divideInts (num1 = a, num2 = b) writing value to result, then a MAP sets status to OK. The CATCH calls pub.flow:getLastError, which returns the lastError document (mapped to err), then a MAP sets status to ERROR and links err/errorType to errorType. The simulator carries the Java exception class in that field, so a zero divisor reports ArithmeticException and bad text reports NumberFormatException.

## Package contents

error_type.zip is the Integration Server package exported from the Workbench Flow simulator (package WorkbenchFlows 1.0): manifest.v3 and the service files node.ndf and flow.xml under ns/challenge/error_type/solve/.

All sample tests and the hidden tests passed on the site.
