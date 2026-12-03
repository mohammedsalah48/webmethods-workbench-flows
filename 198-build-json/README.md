# Build a JSON response

Topic: JSON | Difficulty: Medium | 20 points | webMethods Workbench flow challenge (`challenge.build_json:solve`)

## Task

Given `id` and `name`, return `json`: a JSON string of the form `{"customer":{"id":"...","name":"..."}}`.

White space and key order do not matter, but the structure must match exactly: no extra fields.

## Signature

```
INPUTS: id (String), name (String)
OUTPUTS: json (String)
```

## Solution

A MAP writes the two values into a document at `document/customer/id` and `document/customer/name`; the slash paths create the nested `customer` document.

Then `pub.json:documentToJSONString` (no input mapping: it reads `document` from the pipeline) -> `jsonString` -> `json`. Building a real document instead of gluing strings means quotes, backslashes and other special characters in the values are escaped properly by the JSON serialiser.

## Package contents

`build_json.zip` is the Integration Server package exported from the Workbench Flow simulator (package `WorkbenchFlows` 1.0): `manifest.v3` and the service files `node.ndf` and `flow.xml` under `ns/challenge/build_json/solve/`.

All sample tests and the hidden test passed on the site.
