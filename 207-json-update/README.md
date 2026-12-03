# Change a value inside JSON

Topic: JSON | Difficulty: Hard | 40 points | webMethods Workbench flow challenge (`challenge.json_update:solve`)

## Task

Given payload, a JSON object, return result: the same JSON with the field status set to DONE (added when it is not there). Every other field must stay as it was. Field order and white space do not matter.

## Signature

```
INPUTS: payload (String)
OUTPUTS: result (String)
```

## Solution

pub.json:jsonStringToDocument turns payload into doc, a MAP sets doc/status to DONE (which adds the field when it is absent), then pub.json:documentToJSONString on doc returns the whole object as result. Working on the parsed document keeps every other field intact.

## Package contents

json_update.zip is the Integration Server package exported from the Workbench Flow simulator (package WorkbenchFlows 1.0): manifest.v3 and the service files node.ndf and flow.xml under ns/challenge/json_update/solve/.

All sample tests and the hidden tests passed on the site.
