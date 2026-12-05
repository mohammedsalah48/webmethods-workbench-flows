# Write XML

Topic: XML | Difficulty: Medium | 20 points | webMethods Workbench flow challenge (`challenge.xml_build:solve`)

## Task

Given name and city, return xml: a customer element with a name and a city element inside it, in that order.

Example: <customer><name>Mona</name><city>Cairo</city></customer>. Indentation and an XML declaration do not matter.

## Signature

```
INPUTS: name (String), city (String)
OUTPUTS: xml (String)
```

## Solution

A MAP builds the document: document/customer/name = %name% and document/customer/city = %city%. pub.xml:documentToXMLString takes that document and returns xmldata, which is linked to xml. The single top level field becomes the root element, so no string concatenation is involved and an & in a value is escaped by the service.

## Package contents

xml_build.zip is the Integration Server package exported from the Workbench Flow simulator (package WorkbenchFlows 1.0): manifest.v3 and the service files node.ndf and flow.xml under ns/challenge/xml_build/solve/.

All sample tests and the hidden tests passed on the site.
