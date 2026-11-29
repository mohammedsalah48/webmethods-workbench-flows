# common.t24:sendOFS - OFS message sender for Temenos T24

Not a Workbench challenge. This is the flow service built from Mohammed's own documentation (14-page guide: "دليل بناء Flow Service لإرسال رسائل OFS إلى Temenos T24"), reproduced step by step in the Workbench Flow simulator and exported as an Integration Server package.

Service: `common.t24:sendOFS` (package `CommonT24` 1.0, folder `common/t24`)

## What it does

The caller sends an application name, an optional version/function/process, an optional transaction id, a company code, a credential alias and a list of T24 fields. The service:

1. fills the defaults for whatever the caller left out,
2. reads the T24 user and password from the password store under `%credentialAlias%_USER` and `%credentialAlias%_PWD`,
3. turns every field into `FIELD:MV:SV=VALUE`,
4. joins them with commas and builds the single-line OFS message,
5. sends it on the JMS queue `T24.OFS.IN` through alias `T24_JMS` and waits for the reply (30 s),
6. splits the reply header into `txnId` and `status`, returns the rest as `messages`,
7. sets `success` from the status, and
8. on any technical failure, catches it and returns `success = false`, `status = -99`, `messages[0]` = the error.

## Signature

```
INPUTS
application      String            application name (required)
version          String            version without the application name, or empty
function         String            I / A / R / D / S, default I
process          String            PROCESS or VALIDATE, default PROCESS
txnId            String            record id for amend or authorise
company          String            company / branch code (optional)
credentialAlias  String            password-store key prefix, e.g. T24_FT
fields           Document List     name, mv, sv, value (all String)

OUTPUTS
ofsRequest   String       the message that was sent
ofsResponse  String       the raw reply from T24
txnId        String       transaction id returned by T24
status       String       1, -1, other codes, or -99 for a technical error
success      String       true / false
messages     String List  reply parts, or error messages
```

The document type `OFSField` from the guide cannot be created in the simulator (it has no document-type editor), so the same four fields are declared inline on the `fields` Document List in the signature.

## Flow structure (same shape as the guide's final tree)

```
sendOFS
└─ SEQUENCE (exit on SUCCESS)            TRY-CATCH
   ├─ SEQUENCE (exit on FAILURE)         TRY
   │   ├─ 5 x BRANCH (evaluate labels)   step 1: empty defaults for function, process, version, company, txnId
   │   ├─ INVOKE getPassword   x2        step 2: user and pwd, then drop key and value
   │   ├─ LOOP over /fields              step 3: mv/sv defaults, fieldStr, appendToStringList, drop fieldStr
   │   ├─ INVOKE makeString              step 4: join with ","
   │   ├─ MAP ofsRequest                 step 5: build the message, drop pwd and fieldList
   │   ├─ INVOKE sendAndWait             step 6: T24_JMS / T24.OFS.IN / QUEUE / 30000
   │   ├─ BRANCH on ofsResponse          step 7: $null -> EXIT FAILURE "No reply from T24"
   │   ├─ INVOKE indexOf                 step 8: position of the first comma
   │   ├─ BRANCH on commaPos == -1       step 8b: no comma, so commaPos = length(ofsResponse)
   │   ├─ INVOKE substring               step 9: header
   │   ├─ INVOKE tokenize "/" + MAP      step 10: txnId = [0], status = [2]
   │   ├─ INVOKE tokenize ","            step 11: messages
   │   ├─ BRANCH on status               step 12: 1 -> success true, $default -> false
   │   └─ MAP cleanup                    drop every temporary, keep the outputs
   └─ SEQUENCE (exit on DONE)            CATCH
       ├─ INVOKE getLastError
       └─ MAP    success = false, status = -99, messages[0] = lastError/error
```

## Test run in the simulator

Input: `application = FUNDS.TRANSFER`, `version = ACTR`, `process = VALIDATE`, `company = EG0010001`, `credentialAlias = T24_FT`, and four fields (DEBIT.ACCT.NO 12345, CREDIT.ACCT.NO 67890, DEBIT.CURRENCY EGP, DEBIT.AMOUNT 100).

Built message, exactly as the guide's example:

```
FUNDS.TRANSFER,ACTR/I/VALIDATE,INPUTT/123456/EG0010001,,DEBIT.ACCT.NO:1:1=12345,CREDIT.ACCT.NO:1:1=67890,DEBIT.CURRENCY:1:1=EGP,DEBIT.AMOUNT:1:1=100
```

Simulated reply `FT2433400123/MSG123/1,TRANSACTION.TYPE:1:1=AC,DEBIT.ACCT.NO:1:1=12345` gave `txnId = FT2433400123`, `status = 1`, `success = true`, `messages = [FT2433400123/MSG123/1, TRANSACTION.TYPE:1:1=AC, DEBIT.ACCT.NO:1:1=12345]`. The run completed with only the declared inputs left in the pipeline.

The CATCH path was exercised too: when the reply step returns nothing, the flow ends with `success = false`, `status = -99`.

## What the simulator cannot do (and what was done instead)

- **Password store** (`pub.security.outboundPasswords:getPassword`): the simulator has no password store, so both INVOKE steps carry a mock output (`INPUTT` / `123456`). On a real Integration Server the real service runs and the keys come from IS Admin > Security > Outbound Passwords.
- **JMS** (`pub.jms:sendAndWait`): the simulator has no JMS client, so the step carries a mock reply. On the server it sends to `T24.OFS.IN` via the `T24_JMS` alias and waits for the reply with the same CorrelationID. If the bank uses the WebSphere MQ Adapter instead, replace it with a Put and a Get on the reply queue, as the guide says.
- **MAP "Overwrite pipeline value"**: the simulator's MAP always writes, it has no overwrite toggle. So the guide's non-destructive defaults (step 1) are done with one small BRANCH per variable (`%var% == $null || %var% == ""`) instead of a single MAP, which keeps caller values such as `process = VALIDATE` intact.
- **Source index on a link (step 10)**: the simulator's MAP has no indexed link, so `txnId` and `status` are set with variable substitution `%headerTokens[0]%` and `%headerTokens[2]%`, which is the same lookup.
- **Skipping step 9 when there is no comma (step 8b)**: a BRANCH cannot skip the next step, so the guard sets `commaPos = length(ofsResponse)`, which makes the substring return the whole reply as the header, exactly as the guide intends.
- **Document type `OFSField`**: no document-type editor in the simulator, so the four fields are declared inline in the signature (see above).

## Package contents

`common.t24-sendOFS.zip` is the exported package: `manifest.v3` (package `CommonT24`, version 1.0) and `ns/common/t24/sendOFS/` with `node.ndf` and `flow.xml`. Install it on an Integration Server and the service appears in Designer under `common > t24`.
