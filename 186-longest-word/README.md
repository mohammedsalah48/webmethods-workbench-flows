# Find the longest word

Topic: Loops | Difficulty: Hard | 40 points | webMethods Workbench flow challenge (`challenge.longest_word:solve`)

## Task

Given `words` (String List), return `longest`: the word with the most characters. When several share the top length, return the first of them.

Example: `[map, branch, loop]` gives `branch`.

## Signature

```
INPUTS: words (String List)
OUTPUTS: longest (String)
```

## Solution

A MAP sets `maxLen` = `0` and `longest` to empty. A LOOP over `words`: `pub.string:length` (`inString` = words), `value` -> `len`, then a BRANCH with label evaluation on and one MAP labelled `%len% > %maxLen%` that links `words` -> `longest` and `len` -> `maxLen`. The comparison is strict, so a later word of equal length never replaces the first.

## Package contents

`longest_word.zip` is the Integration Server package exported from the Workbench Flow simulator (package `WorkbenchFlows` 1.0): `manifest.v3` and the service files `node.ndf` and `flow.xml` under `ns/challenge/longest_word/solve/`.

All 2 sample tests and the hidden tests passed on the site.
