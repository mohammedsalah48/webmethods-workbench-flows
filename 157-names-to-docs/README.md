# Turn a string list into a document list

Topic: Lists | Difficulty: Medium | 20 points | webMethods Workbench flow challenge (`challenge.names_to_docs:solve`)

## Task

Given `names` (String List), return `people`: a Document List with one document per name, each with a single field `name`.

## Signature

```
INPUTS: names (String List)
OUTPUTS: people (Document List of name)
```

## Solution

One INVOKE of `pub.list:stringListToDocumentList` with `fromList` = names and `key` = `name`; output `toList` -> `people`.

`key` is the field name used inside each document, so the same service builds documents with any single field.

## Package contents

`names_to_docs.zip` is the Integration Server package exported from the Workbench Flow simulator (package `WorkbenchFlows` 1.0): `manifest.v3` and the service files `node.ndf` and `flow.xml` under `ns/challenge/names_to_docs/solve/`.

All 2 sample tests and all 1 hidden test passed on the site.
