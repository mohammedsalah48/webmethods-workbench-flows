# Text and an attribute on the same element

Topic: XML | Difficulty: Medium | 20 points | webMethods Workbench flow challenge (`challenge.xml_body_and_attribute:solve`)

## Task

Given xml such as <price currency="EUR">12.50</price>, return amount (the text) and currency (the attribute).

## Signature

```
INPUTS: xml (String)
OUTPUTS: amount (String), currency (String)
```

## Solution

When an element carries attributes, its text is kept in the field *body. After the usual parse to doc, one MAP links doc/price/*body to amount and doc/price/@currency to currency.

## Package contents

xml_body_and_attribute.zip is the Integration Server package exported from the Workbench Flow simulator (package WorkbenchFlows 1.0): manifest.v3 and the service files node.ndf and flow.xml under ns/challenge/xml_body_and_attribute/solve/.

All sample tests and the hidden tests passed on the site.
