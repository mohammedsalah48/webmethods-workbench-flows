# Route an XML message by its type

Topic: XML | Difficulty: Medium | 20 points | webMethods Workbench flow challenge (`challenge.xml_route:solve`)

## Task

Given xml, a message such as <message type="invoice">...</message>, return queue: billing for type invoice, shipping for type order, and manual for any other type or when there is no type.

## Signature

```
INPUTS: xml (String)
OUTPUTS: queue (String)
```

## Solution

Parse to doc and BRANCH on doc/message/@type: the kid labelled invoice sets queue to billing, order sets shipping, and $default sets manual. A missing attribute leaves the switch empty, which falls to $default.

## Package contents

xml_route.zip is the Integration Server package exported from the Workbench Flow simulator (package WorkbenchFlows 1.0): manifest.v3 and the service files node.ndf and flow.xml under ns/challenge/xml_route/solve/.

All sample tests and the hidden tests passed on the site.
