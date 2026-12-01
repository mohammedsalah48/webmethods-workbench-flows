# Join a field from every document

Topic: Loops | Difficulty: Medium | 20 points | webMethods Workbench flow challenge (`challenge.join_tags:solve`)

## Task

Given `tags` (Document List, each with `name`), return `text`: the names joined with a comma and a space.

Example: red and new give `red, new`.

## Signature

```
INPUTS: tags (Document List: name String)
OUTPUTS: text (String)
```

## Solution

A LOOP over `tags` with output array `nameList`; the body is a MAP linking `tags/name` -> `nameList`, which builds a String List of the names. Then `pub.string:makeString` with `elementList` = nameList and `separator` = `, `, `value` -> `text`. The separator goes between elements only, so a single tag has no trailing comma.

## Package contents

`join_tags.zip` is the Integration Server package exported from the Workbench Flow simulator (package `WorkbenchFlows` 1.0): `manifest.v3` and the service files `node.ndf` and `flow.xml` under `ns/challenge/join_tags/solve/`.

All 2 sample tests and the 1 hidden test passed on the site.
