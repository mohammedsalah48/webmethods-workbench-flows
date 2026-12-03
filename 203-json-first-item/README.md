# Read from a JSON array

Topic: JSON | Difficulty: Medium | 20 points | webMethods Workbench flow challenge (`challenge.json_first_item:solve`)

## Task

Given payload, a JSON object with an array items, return name: the name of the first item.

## Signature

```
INPUTS: payload (String)
OUTPUTS: name (String)
```

## Solution

pub.json:jsonStringToDocument turns payload into doc. A MAP then links doc/items[0]/name to name. The bracketed index picks the first element of the parsed list before reading its name field.

## Package contents

json_first_item.zip is the Integration Server package exported from the Workbench Flow simulator (package WorkbenchFlows 1.0): manifest.v3 and the service files node.ndf and flow.xml under ns/challenge/json_first_item/solve/.

All sample tests and the hidden tests passed on the site.
