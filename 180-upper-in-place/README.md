# Change a field in every document

Topic: Loops | Difficulty: Medium | 20 points | webMethods Workbench flow challenge (`challenge.upper_in_place:solve`)

## Task

Given `products` (Document List with `code` and `price`), return `products` with every code converted to upper case. Everything else stays as it is.

Example: `ab-1` becomes `AB-1`, price unchanged.

## Signature

```
INPUTS: products (Document List: code String, price String)
OUTPUTS: products (Document List: code String, price String)
```

## Solution

A LOOP over `products` with output array `newProducts`. Body: `pub.string:toUpper` (`inString` = products/code), `value` -> `products/code`, then a MAP linking the whole current `products` document -> `newProducts`. After the loop a MAP links `newProducts` -> `products` and drops `newProducts`, so price and any other field are carried over untouched.

## Package contents

`upper_in_place.zip` is the Integration Server package exported from the Workbench Flow simulator (package `WorkbenchFlows` 1.0): `manifest.v3` and the service files `node.ndf` and `flow.xml` under `ns/challenge/upper_in_place/solve/`.

All 2 sample tests and the 1 hidden test passed on the site.
