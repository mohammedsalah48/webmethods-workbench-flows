# Build a document for every entry

Topic: Loops | Difficulty: Medium | 20 points | webMethods Workbench flow challenge (`challenge.people_docs:solve`)

## Task

Given `names` (String List), return `people`: a Document List where each document has `name` (as given) and `upper` (the name in upper case).

Example: `[Mona, Omar]` gives `[{Mona, MONA}, {Omar, OMAR}]`.

## Signature

```
INPUTS: names (String List)
OUTPUTS: people (Document List: name String, upper String)
```

## Solution

A LOOP with input array `names` and output array `people`. Body: `pub.string:toUpper` (`inString` = names), `value` -> `people/upper`, then a MAP linking `names` -> `people/name`. Each pass builds a fresh `people` document and the LOOP collects it into the output list.

## Package contents

`people_docs.zip` is the Integration Server package exported from the Workbench Flow simulator (package `WorkbenchFlows` 1.0): `manifest.v3` and the service files `node.ndf` and `flow.xml` under `ns/challenge/people_docs/solve/`.

All 2 sample tests and the 1 hidden test passed on the site.
