# Was the call successful?

Topic: HTTP | Difficulty: Hard | 40 points | webMethods Workbench flow challenge (`challenge.http_ok:solve`)

## Task

Call url with GET. Return status, and ok: true when the status is in the 200 range, otherwise false.

A URL with a status code as a path segment, such as https://api.example.com/500, answers with that code.

## Signature

```
INPUTS: url (String)
OUTPUTS: status (String), ok (String)
```

## Solution

pub.client:http with url mapped to url and method get, then a MAP links header/status to status. pub.string:substring takes the first character of status, and a BRANCH on that character has a kid labelled 2 that sets ok to true and a $default kid that sets it to false, so every 2xx code counts as success.

## Package contents

http_ok.zip is the Integration Server package exported from the Workbench Flow simulator (package WorkbenchFlows 1.0): manifest.v3 and the service files node.ndf and flow.xml under ns/challenge/http_ok/solve/.

All sample tests and the hidden tests passed on the site.
