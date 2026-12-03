# JSON that is only an array

Topic: JSON | Difficulty: Hard | 40 points | webMethods Workbench flow challenge (`challenge.json_root_array:solve`)

## Task

Given payload, a JSON array of whole numbers such as [4,10,6], return total: their sum, and count: how many there are.

## Signature

```
INPUTS: payload (String)
OUTPUTS: total (String), count (String)
```

## Solution

pub.json:jsonStringToDocument turns a top level array into a document under $rootArray. A BRANCH on doc/$rootArray picks the list: the $null kid links doc itself to nums (in case the parser returned the array directly) and the $default kid links doc/$rootArray to nums. Then pub.math:addIntList on nums gives total and pub.list:sizeOfList on nums gives count.

## Package contents

json_root_array.zip is the Integration Server package exported from the Workbench Flow simulator (package WorkbenchFlows 1.0): manifest.v3 and the service files node.ndf and flow.xml under ns/challenge/json_root_array/solve/.

All sample tests and the hidden tests passed on the site.
