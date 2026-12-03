# Write JSON

Topic: JSON | Difficulty: Easy | 10 points | webMethods Workbench flow challenge (`challenge.json_build:solve`)

## Task

Given name and age, return json: a JSON string for an object with those two fields, both as text.

Example: name Mona and age 30 give json with those two keys. Field order and white space do not matter.

## Signature

```
INPUTS: name (String), age (String)
OUTPUTS: json (String)
```

## Solution

A MAP writes the two values into a document at document/name and document/age. Then pub.json:documentToJSONString reads that document from the pipeline and returns jsonString, mapped to json. Serialising a real document means special characters in the values are escaped properly.

## Package contents

json_build.zip is the Integration Server package exported from the Workbench Flow simulator (package WorkbenchFlows 1.0): manifest.v3 and the service files node.ndf and flow.xml under ns/challenge/json_build/solve/.

All sample tests and the hidden tests passed on the site.
