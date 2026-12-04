# Tell a timeout from a refused connection

Topic: HTTP | Difficulty: Hard | 40 points | webMethods Workbench flow challenge (`challenge.http_problem:solve`)

## Task

Call url with GET and return outcome. The service must not fail. The host answered gives OK, a timeout gives TIMEOUT, a refused connection gives REFUSED, and any other failure gives ERROR.

## Signature

```
INPUTS: url (String)
OUTPUTS: outcome (String)
```

## Solution

A TRY holds the pub.client:http call (method get) and a MAP setting outcome to OK. The CATCH calls pub.flow:getLastError (mapped to err) and then a BRANCH on err/errorType: java.net.SocketTimeoutException sets TIMEOUT, java.net.ConnectException sets REFUSED, and $default sets ERROR.

## Package contents

http_problem.zip is the Integration Server package exported from the Workbench Flow simulator (package WorkbenchFlows 1.0): manifest.v3 and the service files node.ndf and flow.xml under ns/challenge/http_problem/solve/.

All sample tests and the hidden tests passed on the site.
