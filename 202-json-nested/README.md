# Read a value deep inside JSON

Topic: JSON | Difficulty: Medium | 20 points | webMethods Workbench flow challenge (`challenge.json_nested:solve`)

## Task

Given payload, a JSON order, return city: the value at order, customer, address, city.

## Signature

```
INPUTS: payload (String)
OUTPUTS: city (String)
```

## Solution

pub.json:jsonStringToDocument turns payload into doc. A MAP then links doc/order/customer/address/city to city. A slash path walks the nested documents, and any other fields in the payload are ignored.

## Package contents

json_nested.zip is the Integration Server package exported from the Workbench Flow simulator (package WorkbenchFlows 1.0): manifest.v3 and the service files node.ndf and flow.xml under ns/challenge/json_nested/solve/.

All sample tests and the hidden tests passed on the site.
