# Read values out of JSON

Topic: JSON | Difficulty: Medium | 20 points | webMethods Workbench flow challenge (`challenge.json_extract:solve`)

## Task

Given `payload`, a JSON string shaped like `{"customer":{"id":"7","name":"Mona"}}`, return `customerId` and `customerName`.

## Signature

```
INPUTS: payload (String)
OUTPUTS: customerId (String), customerName (String)
```

## Solution

`pub.json:jsonStringToDocument` (`jsonString` = payload) -> `doc`, which turns the text into a document.

Then a MAP links `doc/customer/id` -> `customerId` and `doc/customer/name` -> `customerName`, reading the nested fields straight out of the parsed document.

## Package contents

`json_extract.zip` is the Integration Server package exported from the Workbench Flow simulator (package `WorkbenchFlows` 1.0): `manifest.v3` and the service files `node.ndf` and `flow.xml` under `ns/challenge/json_extract/solve/`.

All sample tests and the hidden test passed on the site.
