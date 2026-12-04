# Keep going after a bad entry

Topic: Error handling | Difficulty: Hard | 40 points | webMethods Workbench flow challenge (`challenge.count_bad_numbers:solve`)

## Task

Given values (String List), some of which are not whole numbers, return total: the sum of the entries that are whole numbers, and bad: how many entries are not. The service must not fail.

Example: [5, x, 10] gives total 15 and bad 1.

## Signature

```
INPUTS: values (String List)
OUTPUTS: total (String), bad (String)
```

## Solution

A MAP sets total and bad to 0. A LOOP over values holds a TRY with pub.math:addInts (num1 = total, num2 = values) writing value to total, and a CATCH with pub.math:addInts (num1 = bad, num2 = 1) writing value to bad. Each bad entry is caught inside the loop, so the loop keeps going and only the counter moves.

## Package contents

count_bad_numbers.zip is the Integration Server package exported from the Workbench Flow simulator (package WorkbenchFlows 1.0): manifest.v3 and the service files node.ndf and flow.xml under ns/challenge/count_bad_numbers/solve/.

All sample tests and the hidden tests passed on the site.
