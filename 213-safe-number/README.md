# Fall back to zero

Topic: Error handling | Difficulty: Medium | 20 points | webMethods Workbench flow challenge (`challenge.safe_number:solve`)

## Task

Given quantity as text, return number: the quantity when it is a whole number, otherwise 0. The service must not fail, even when the value is missing.

## Signature

```
INPUTS: quantity (String)
OUTPUTS: number (String)
```

## Solution

A TRY holds pub.math:addInts (num1 = quantity, num2 = 0) writing value to number; adding zero validates the text without changing it. The CATCH sets number to 0, which covers text that is not a whole number and an input that was never sent.

## Package contents

safe_number.zip is the Integration Server package exported from the Workbench Flow simulator (package WorkbenchFlows 1.0): manifest.v3 and the service files node.ndf and flow.xml under ns/challenge/safe_number/solve/.

All sample tests and the hidden tests passed on the site.
