# Add a document to a list

Topic: Lists | Difficulty: Medium | 20 points | webMethods Workbench flow challenge (`challenge.add_contact:solve`)

## Task

Given `contacts` (Document List with `name` and `email`), and the values `name` and `email`, return `contacts` with a new entry for that person added at the end.

Example: `[{Mona, m@x.com}]` plus `Omar` / `o@x.com` gives `[{Mona, m@x.com},{Omar, o@x.com}]`.

## Signature

```
INPUTS: contacts (Document List: name String, email String), name (String), email (String)
OUTPUTS: contacts (Document List: name String, email String)
```

## Solution

A leading MAP builds the new document in the pipeline: `newContact/name` = `%name%` and `newContact/email` = `%email%`.

Then one INVOKE of `pub.list:appendToDocumentList` with `toList` = contacts and `fromItem` = newContact, output `toList` -> `contacts`. A trailing MAP drops `newContact` so the helper document does not leak into the output or later calls.

## Package contents

`add_contact.zip` is the Integration Server package exported from the Workbench Flow simulator (package `WorkbenchFlows` 1.0): `manifest.v3` and the service files `node.ndf` and `flow.xml` under `ns/challenge/add_contact/solve/`.

All 2 sample tests and the 1 hidden test passed on the site.
