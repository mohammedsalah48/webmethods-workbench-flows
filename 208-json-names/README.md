# List a field from a JSON array

Topic: JSON | Difficulty: Hard | 40 points | webMethods Workbench flow challenge (`challenge.json_names:solve`)

## Task

Given payload, a JSON object with an array users, return names: a String List with the name of every user.

## Signature

```
INPUTS: payload (String)
OUTPUTS: names (String List)
```

## Solution

pub.json:jsonStringToDocument turns payload into doc. A LOOP over doc/users with output array names has one MAP that links doc/users/name to names, so each pass appends the current user's name.

## Package contents

json_names.zip is the Integration Server package exported from the Workbench Flow simulator (package WorkbenchFlows 1.0): manifest.v3 and the service files node.ndf and flow.xml under ns/challenge/json_names/solve/.

All sample tests and the hidden tests passed on the site.
