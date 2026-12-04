# Parse JSON without failing

Topic: Error handling | Difficulty: Hard | 40 points | webMethods Workbench flow challenge (`challenge.safe_json:solve`)

## Task

Given payload, try to read it as JSON. If it is valid JSON with a name field, return valid = true and that name. If it is not valid JSON, the service must not fail: return valid = false and name = unknown.

## Signature

```
INPUTS: payload (String)
OUTPUTS: valid (String), name (String)
```

## Solution

A TRY holds pub.json:jsonStringToDocument (jsonString = payload) writing document to doc, a MAP sets valid to true, a MAP links doc/name to name, and a BRANCH on name sets name to unknown when the field is absent. The CATCH sets valid to false and name to unknown.

## Package contents

safe_json.zip is the Integration Server package exported from the Workbench Flow simulator (package WorkbenchFlows 1.0): manifest.v3 and the service files node.ndf and flow.xml under ns/challenge/safe_json/solve/.

All sample tests and the hidden tests passed on the site.
