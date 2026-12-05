# Read an attribute

Topic: XML | Difficulty: Medium | 20 points | webMethods Workbench flow challenge (`challenge.xml_attribute:solve`)

## Task

Given xml, an order such as <order id="A1" priority="high">...</order>, return orderId and priority from the attributes of order.

## Signature

```
INPUTS: xml (String)
OUTPUTS: orderId (String), priority (String)
```

## Solution

In the document an attribute is a field whose name starts with @. Parse with pub.xml:xmlStringToXMLNode and pub.xml:xmlNodeToDocument, then one MAP links doc/order/@id to orderId and doc/order/@priority to priority.

## Package contents

xml_attribute.zip is the Integration Server package exported from the Workbench Flow simulator (package WorkbenchFlows 1.0): manifest.v3 and the service files node.ndf and flow.xml under ns/challenge/xml_attribute/solve/.

All sample tests and the hidden tests passed on the site.
