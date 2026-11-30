# Split a sentence into words

Topic: Lists | Difficulty: Easy | 10 points | webMethods Workbench flow challenge (`challenge.sentence_to_words:solve`)

## Task

Given `sentence`, words separated by spaces, return `words` as a String List.

## Signature

```
INPUTS: sentence (String)
OUTPUTS: words (String List)
```

## Solution

One INVOKE of `pub.string:tokenize` with `inString` = sentence and `delim` = a single space; output `valueList` -> `words`.

tokenize treats the delimiter as a character class and collapses runs of it, so double spaces do not produce empty entries.

## Package contents

`sentence_to_words.zip` is the Integration Server package exported from the Workbench Flow simulator (package `WorkbenchFlows` 1.0): `manifest.v3` and the service files `node.ndf` and `flow.xml` under `ns/challenge/sentence_to_words/solve/`.

All 2 sample tests and all 1 hidden test passed on the site.
