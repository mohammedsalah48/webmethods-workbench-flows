# Count the errors in a log

Topic: Loops | Difficulty: Hard | 40 points | webMethods Workbench flow challenge (`challenge.count_errors:solve`)

## Task

Given `levels` (String List of log levels such as INFO, WARN, ERROR), return `count`: how many entries are exactly `ERROR`.

Example: `[INFO, ERROR, WARN, ERROR]` gives `2`.

## Signature

```
INPUTS: levels (String List)
OUTPUTS: count (String)
```

## Solution

A LOOP over `levels` with output array `errs`. Body: a BRANCH on `levels` with one labelled MAP `ERROR` that links `levels` -> `errs`. Only entries equal to `ERROR` match the label, so `errs` collects exactly the errors.

Then `pub.list:sizeOfList` with `fromList` = errs, `size` -> `count`. With no errors the list is empty and the count is `0`.

## Package contents

`count_errors.zip` is the Integration Server package exported from the Workbench Flow simulator (package `WorkbenchFlows` 1.0): `manifest.v3` and the service files `node.ndf` and `flow.xml` under `ns/challenge/count_errors/solve/`.

All 2 sample tests and the hidden tests passed on the site.
