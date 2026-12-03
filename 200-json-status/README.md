# Read one value from JSON

Topic: JSON | Difficulty: Easy | 10 points | webMethods Workbench flow challenge (`challenge.json_status:solve`)

## Task

Given `payload`, a JSON string such as `{"status":"shipped"}`, return `status`.

## Signature

```
INPUTS: payload (String)
OUTPUTS: status (String)
```

## Solution

`pub.json:jsonStringToDocument` (`jsonString` = payload) -> `doc`, then a MAP links `doc/status` -> `status`. Extra fields in the payload are ignored because only the one path is read.

## Package contents

`json_status.zip` is the Integration Server package exported from the Workbench Flow simulator (package `WorkbenchFlows` 1.0): `manifest.v3` and the service files `node.ndf` and `flow.xml` under `ns/challenge/json_status/solve/`.

All sample tests and the hidden test passed on the site.
