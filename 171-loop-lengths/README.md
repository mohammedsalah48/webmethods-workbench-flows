# Measure every word

Topic: Loops | Difficulty: Medium | 20 points | webMethods Workbench flow challenge (`challenge.loop_lengths:solve`)

## Task

Given `words` (String List), return `lengths`: a String List with the length of each word, in the same order.

Example: `[flow, service]` gives `[4, 7]`.

## Signature

```
INPUTS: words (String List)
OUTPUTS: lengths (String List)
```

## Solution

A LOOP with input array `words` and output array `lengths`. Body: one INVOKE of `pub.string:length` with `inString` = words (the current item), `value` -> `lengths`. The LOOP collects one value per pass, in order.

## Package contents

`loop_lengths.zip` is the Integration Server package exported from the Workbench Flow simulator (package `WorkbenchFlows` 1.0): `manifest.v3` and the service files `node.ndf` and `flow.xml` under `ns/challenge/loop_lengths/solve/`.

All 2 sample tests and the 1 hidden test passed on the site.
