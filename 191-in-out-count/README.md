# Count two kinds of entry

Topic: Loops | Difficulty: Hard | 40 points | webMethods Workbench flow challenge (`challenge.in_out_count:solve`)

## Task

Given `moves` (String List of IN and OUT), return `inCount` and `outCount`. Ignore any other value.

Example: `[IN, OUT, IN]` gives inCount 2 and outCount 1.

## Signature

```
INPUTS: moves (String List)
OUTPUTS: inCount (String), outCount (String)
```

## Solution

Two LOOPs over `moves`, each with a BRANCH on `moves`. The first loop has one MAP labelled `IN` linking `moves` -> `ins` (output array `ins`); the second has one MAP labelled `OUT` linking `moves` -> `outs`. Any other value matches no label.

Then `pub.list:sizeOfList` on `ins` -> `inCount` and on `outs` -> `outCount`.

## Package contents

`in_out_count.zip` is the Integration Server package exported from the Workbench Flow simulator (package `WorkbenchFlows` 1.0): `manifest.v3` and the service files `node.ndf` and `flow.xml` under `ns/challenge/in_out_count/solve/`.

All 2 sample tests and the hidden tests passed on the site.
