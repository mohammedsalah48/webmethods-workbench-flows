# Survive a host that is down

Topic: HTTP | Difficulty: Hard | 40 points | webMethods Workbench flow challenge (`challenge.http_reachable:solve`)

## Task

Call url with GET. Return reachable: true when the host answered (with any status code), and false when the call itself failed. The service must not fail.

In challenges a URL that contains fail or refused cannot be connected to, and one that contains slow or timeout times out.

## Signature

```
INPUTS: url (String)
OUTPUTS: reachable (String)
```

## Solution

A TRY holds the pub.client:http call (method get) and a MAP setting reachable to true. The CATCH sets reachable to false, so a refused or timed out call is reported as an answer instead of failing the service.

## Package contents

http_reachable.zip is the Integration Server package exported from the Workbench Flow simulator (package WorkbenchFlows 1.0): manifest.v3 and the service files node.ndf and flow.xml under ns/challenge/http_reachable/solve/.

All sample tests and the hidden tests passed on the site.
