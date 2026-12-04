# Read the body of a response

Topic: HTTP | Difficulty: Hard | 40 points | webMethods Workbench flow challenge (`challenge.http_message:solve`)

## Task

Call url with GET and read the JSON body of the response. Return message: the field status of the body when there is one, otherwise the field error.

In challenges a normal URL answers with a body whose status field is OK, and a URL such as https://api.example.com/404 answers with an error field holding simulated 404.

## Signature

```
INPUTS: url (String)
OUTPUTS: message (String)
```

## Solution

pub.client:http with method get, then pub.string:bytesToString on body/bytes gives the body text, and pub.json:jsonStringToDocument turns it into doc. A BRANCH on doc/status links doc/error to message when status is missing and doc/status to message otherwise.

## Package contents

http_message.zip is the Integration Server package exported from the Workbench Flow simulator (package WorkbenchFlows 1.0): manifest.v3 and the service files node.ndf and flow.xml under ns/challenge/http_message/solve/.

All sample tests and the hidden tests passed on the site.
