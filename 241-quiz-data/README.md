# Files, databases and security

Topic: Knowledge check | Difficulty: Hard | 40 points | webMethods Workbench Knowledge check quiz (`quiz-data`)

## Format

Five multiple-choice questions on one topic. Four of five correct passes.

## Questions and the correct answers

1. An order header and its lines are inserted on a LOCAL_TRANSACTION connection and must succeed or fail together. What is needed?

   - Two NO_TRANSACTION connections
   - **Start a transaction, run both inserts, commit, and roll back in CATCH**  <- correct
   - A REPEAT step around the inserts
   - Nothing: one flow is always one transaction

   One transaction around both inserts, with rollback on the error path.

2. A ZIP file is corrupt after an FTP transfer that reported success. What is the usual cause?

   - Passive mode
   - **It was sent in ASCII mode instead of binary**  <- correct
   - The file name was too long
   - The session was not logged out

   ASCII mode rewrites line endings and corrupts binary data.

3. How do you make sure a partner never reads a half-written file you upload?

   - Upload it twice
   - **Upload under a temporary name and rename it when the transfer is complete**  <- correct
   - Use active mode
   - Add a timestamp to the name

   The rename is instant, so the final name only ever refers to a complete file.

4. You must encrypt a payload so that only one partner can read it. Which key encrypts it?

   - Your private key
   - **The partner's public key (certificate)**  <- correct
   - Your public key
   - The partner's private key

   Only the holder of the matching private key, the partner, can decrypt it.

5. A flow builds SQL for pub.db:execSQL from user input. How is injection prevented?

   - Wrap the value in quotes
   - **Use ? placeholders and pass the values in $dbParamValues**  <- correct
   - Convert the value to upper case
   - Run it inside TRY

   Bound parameters are never interpreted as SQL, whatever they contain.

## Result

Passed 5 of 5 on the site, +40 points.

## Package contents

A Knowledge check has no flow and nothing to export, so this folder holds the questions, the correct answers and the result only.
