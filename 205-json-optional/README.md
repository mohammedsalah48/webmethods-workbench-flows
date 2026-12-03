# Handle a field that may be missing

Topic: JSON | Difficulty: Medium | 20 points | webMethods Workbench flow challenge (`challenge.json_optional:solve`)

## Task

Given payload, a JSON object, return nickname from it. When the field is missing, or its value is JSON null, return n/a.

## Signature

```
INPUTS: payload (String)
OUTPUTS: nickname (String)
```

## Solution

pub.json:jsonStringToDocument turns payload into doc. A BRANCH on doc/nickname has a kid labelled $null that sets nickname to n/a (the engine treats a missing field as null, so absent and JSON null take the same path) and a $default kid that links doc/nickname to nickname.

## Package contents

json_optional.zip is the Integration Server package exported from the Workbench Flow simulator (package WorkbenchFlows 1.0): manifest.v3 and the service files node.ndf and flow.xml under ns/challenge/json_optional/solve/.

All sample tests and the hidden tests passed on the site.
