# Write XML with an attribute

Topic: XML | Difficulty: Hard | 40 points | webMethods Workbench flow challenge (`challenge.xml_build_attribute:solve`)

## Task

Given id and status, return xml: an order element with the attribute id and a status element inside it.

Example: <order id="A1"><status>NEW</status></order>. Indentation does not matter.

## Signature

```
INPUTS: id (String), status (String)
OUTPUTS: xml (String)
```

## Solution

A MAP sets document/order/@id = %id% and document/order/status = %status%; a field starting with @ is written as an attribute. pub.xml:documentToXMLString turns the document into xmldata, linked to xml.

## Package contents

xml_build_attribute.zip is the Integration Server package exported from the Workbench Flow simulator (package WorkbenchFlows 1.0): manifest.v3 and the service files node.ndf and flow.xml under ns/challenge/xml_build_attribute/solve/.

All sample tests and the hidden tests passed on the site.
