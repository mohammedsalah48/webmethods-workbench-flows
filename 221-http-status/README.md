# Call a URL and read the status

Topic: HTTP | Difficulty: Medium | 20 points | webMethods Workbench flow challenge (`challenge.http_status:solve`)

## Task

Call url with the GET method and return status: the HTTP status code of the response.

In challenges the call is simulated: a normal URL answers 200, and a URL with a status code as a path segment, such as https://api.example.com/404, answers with that code.

## Signature

```
INPUTS: url (String)
OUTPUTS: status (String)
```

## Solution

One pub.client:http call with url mapped to url and method set to get, which puts the response in header and body, then a MAP links header/status to status. The call runs with live off, so the simulator answers without touching the network.

## Package contents

http_status.zip is the Integration Server package exported from the Workbench Flow simulator (package WorkbenchFlows 1.0): manifest.v3 and the service files node.ndf and flow.xml under ns/challenge/http_status/solve/.

All sample tests and the hidden tests passed on the site.
