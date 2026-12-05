# List the repeated elements

Topic: XML | Difficulty: Hard | 40 points | webMethods Workbench flow challenge (`challenge.xml_names:solve`)

## Task

Given xml, a list of users such as <users><user><name>Mona</name></user><user><name>Omar</name></user></users>, return names: a String List with the name of every user. There are always at least two users.

## Signature

```
INPUTS: xml (String)
OUTPUTS: names (String List)
```

## Solution

After parsing, doc/users/user is a Document List because the element repeats. A LOOP over doc/users/user with outArray = names holds one MAP that links doc/users/user/name to names, so each iteration contributes one entry and the LOOP collects them into the String List.

## Package contents

xml_names.zip is the Integration Server package exported from the Workbench Flow simulator (package WorkbenchFlows 1.0): manifest.v3 and the service files node.ndf and flow.xml under ns/challenge/xml_names/solve/.

All sample tests and the hidden tests passed on the site.
