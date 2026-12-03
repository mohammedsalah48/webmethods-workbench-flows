# Write a list as JSON

Topic: JSON | Difficulty: Hard | 40 points | webMethods Workbench flow challenge (`challenge.json_wrap_list:solve`)

## Task

Given names (String List), return json: a JSON object with count (the number of names, as text) and names (the list).

## Signature

```
INPUTS: names (String List)
OUTPUTS: json (String)
```

## Solution

pub.list:sizeOfList on names writes size straight into document/count (a string), a MAP links names to document/names (the list goes into the document as an array), then pub.json:documentToJSONString reads document from the pipeline and returns jsonString, mapped to json.

## Package contents

json_wrap_list.zip is the Integration Server package exported from the Workbench Flow simulator (package WorkbenchFlows 1.0): manifest.v3 and the service files node.ndf and flow.xml under ns/challenge/json_wrap_list/solve/.

All sample tests and the hidden tests passed on the site.
