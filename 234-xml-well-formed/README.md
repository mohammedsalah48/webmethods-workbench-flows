# Check that XML is well formed

Topic: XML | Difficulty: Hard | 40 points | webMethods Workbench flow challenge (`challenge.xml_well_formed:solve`)

## Task

Given xml, return valid: true when it is well-formed XML, otherwise false. The service must not fail.

Well formed means, among other things: exactly one root element, every tag closed in the right order, attribute values in quotes, and & written as &amp;.

## Signature

```
INPUTS: xml (String)
OUTPUTS: valid (String)
```

## Solution

A TRY holds pub.xml:xmlStringToXMLNode (xmldata = xml) and a MAP setting valid to true. The CATCH sets valid to false, so a parse failure becomes an answer instead of a failed service.

## Package contents

xml_well_formed.zip is the Integration Server package exported from the Workbench Flow simulator (package WorkbenchFlows 1.0): manifest.v3 and the service files node.ndf and flow.xml under ns/challenge/xml_well_formed/solve/.

All sample tests and the hidden tests passed on the site.
