# Count the entries of a JSON array

Topic: JSON | Difficulty: Medium | 20 points | webMethods Workbench flow challenge (`challenge.json_count:solve`)

## Task

Given payload, a JSON object with an array items, return count: how many items there are.

## Signature

```
INPUTS: payload (String)
OUTPUTS: count (String)
```

## Solution

pub.json:jsonStringToDocument turns payload into doc, then pub.list:sizeOfList on doc/items returns size, mapped to count. No loop is needed: the parsed list knows its own size.

## Package contents

json_count.zip is the Integration Server package exported from the Workbench Flow simulator (package WorkbenchFlows 1.0): manifest.v3 and the service files node.ndf and flow.xml under ns/challenge/json_count/solve/.

All sample tests and the hidden tests passed on the site.
