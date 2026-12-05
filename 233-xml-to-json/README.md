# Turn XML into JSON

Topic: XML | Difficulty: Hard | 40 points | webMethods Workbench flow challenge (`challenge.xml_to_json:solve`)

## Task

Given xml, an order element with simple child elements, return json: a JSON object with one field per child element, without the order level.

Example: <order><id>A1</id><customer>Mona</customer></order> gives {"id":"A1","customer":"Mona"}. Field order and white space do not matter.

## Signature

```
INPUTS: xml (String)
OUTPUTS: json (String)
```

## Solution

Parse to doc, then a MAP links doc/order (the element below the root key) to a helper document payload so the order level itself is not rendered. pub.json:documentToJSONString with document = payload returns jsonString, linked to json.

## Package contents

xml_to_json.zip is the Integration Server package exported from the Workbench Flow simulator (package WorkbenchFlows 1.0): manifest.v3 and the service files node.ndf and flow.xml under ns/challenge/xml_to_json/solve/.

All sample tests and the hidden tests passed on the site.
