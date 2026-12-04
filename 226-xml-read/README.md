# Read one value from XML

Topic: XML | Difficulty: Easy | 10 points | webMethods Workbench flow challenge (`challenge.xml_read:solve`)

## Task

Given xml, an order such as <order><status>shipped</status></order>, return status.

## Signature

```
INPUTS: xml (String)
OUTPUTS: status (String)
```

## Solution

pub.xml:xmlStringToXMLNode (xmldata = xml) gives node, pub.xml:xmlNodeToDocument turns node into doc whose top level key is the root element, then a MAP links doc/order/status to status.

## Package contents

xml_read.zip is the Integration Server package exported from the Workbench Flow simulator (package WorkbenchFlows 1.0): manifest.v3 and the service files node.ndf and flow.xml under ns/challenge/xml_read/solve/.

All sample tests and the hidden tests passed on the site.
