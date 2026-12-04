# Leave the service early

Topic: Flow control | Difficulty: Medium | 20 points | webMethods Workbench flow challenge (`challenge.exit_early:solve`)

## Task

Given name and skip: when skip is true, set status to SKIPPED and do nothing else: name stays as it was. Otherwise convert name to upper case and set status to DONE.

## Signature

```
INPUTS: name (String), skip (String)
OUTPUTS: name (String), status (String)
```

## Solution

A BRANCH on skip. The kid labelled true is a SEQUENCE that sets status to SKIPPED and then runs an EXIT with from = $flow and signal = SUCCESS, which ends the service before the name is touched. The $default kid is a SEQUENCE that runs pub.string:toUpper (inString = name) into name and then sets status to DONE.

## Package contents

exit_early.zip is the Integration Server package exported from the Workbench Flow simulator (package WorkbenchFlows 1.0): manifest.v3 and the service files node.ndf and flow.xml under ns/challenge/exit_early/solve/.

All sample tests and the hidden tests passed on the site.
