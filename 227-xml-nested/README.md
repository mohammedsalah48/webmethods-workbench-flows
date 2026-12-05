# Read a value deep inside XML

Topic: XML | Difficulty: Medium | 20 points | webMethods Workbench flow challenge (`challenge.xml_nested:solve`)

## Task

Given xml, an order, return city: the text of order › customer › address › city.

## Signature

```
INPUTS: xml (String)
OUTPUTS: city (String)
```

## Solution

pub.xml:xmlStringToXMLNode (xmldata = xml) gives node, pub.xml:xmlNodeToDocument turns node into doc whose top level key is the root element, then a MAP links the deep path doc/order/customer/address/city to city.

## Package contents

xml_nested.zip is the Integration Server package exported from the Workbench Flow simulator (package WorkbenchFlows 1.0): manifest.v3 and the service files node.ndf and flow.xml under ns/challenge/xml_nested/solve/.

All sample tests and the hidden tests passed on the site.
