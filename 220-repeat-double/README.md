# Repeat a step

Topic: Flow control | Difficulty: Hard | 40 points | webMethods Workbench flow challenge (`challenge.repeat_double:solve`)

## Task

Given a whole number amount, double it five times and return the result in amount.

Example: 1 gives 32. Use a REPEAT step so that the doubling is written only once.

## Signature

```
INPUTS: amount (String)
OUTPUTS: amount (String)
```

## Solution

One REPEAT step on SUCCESS whose only kid is pub.math:multiplyInts (num1 = amount, num2 = 2) writing value back to amount, so the doubling is written once and the REPEAT applies it.

Note on the count: the simulator runs a REPEAT body count + 1 times (it repeats after each pass until the counter passes the limit), so count = 4 gives the five doublings the task asks for. A first attempt with count = 5 doubled six times and returned 64.

## Package contents

repeat_double.zip is the Integration Server package exported from the Workbench Flow simulator (package WorkbenchFlows 1.0): manifest.v3 and the service files node.ndf and flow.xml under ns/challenge/repeat_double/solve/.

All sample tests and the hidden tests passed on the site.
