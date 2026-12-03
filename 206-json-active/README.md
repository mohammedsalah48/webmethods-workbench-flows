# Branch on a JSON true/false value

Topic: JSON | Difficulty: Medium | 20 points | webMethods Workbench flow challenge (`challenge.json_active:solve`)

## Task

Given payload, a JSON object with a true/false field active, return state: ENABLED when it is true, otherwise (false or missing) DISABLED.

## Signature

```
INPUTS: payload (String)
OUTPUTS: state (String)
```

## Solution

pub.json:jsonStringToDocument turns payload into doc. A BRANCH on doc/active has a kid labelled true that sets state to ENABLED and a $default kid that sets it to DISABLED, so false and a missing field both end up DISABLED.

## Package contents

json_active.zip is the Integration Server package exported from the Workbench Flow simulator (package WorkbenchFlows 1.0): manifest.v3 and the service files node.ndf and flow.xml under ns/challenge/json_active/solve/.

All sample tests and the hidden tests passed on the site.
