# Built-in services

Topic: Knowledge check | Difficulty: Medium | 20 points | webMethods Workbench Knowledge check quiz (`quiz-builtin`)

## Format

Five multiple-choice questions on one topic. Four of five correct passes.

## Questions and the correct answers

1. In a date pattern, what is the difference between MM and mm?

   - None
   - **MM is month, mm is minutes**  <- correct
   - MM is minutes, mm is month
   - MM is 24-hour, mm is 12-hour

   Upper case is the date field, lower case is the time field.

2. pub.string:tokenize is given a,,b with delimiter ,. How many tokens come back?

   - 3, the middle one empty
   - **2**  <- correct
   - 1
   - It fails

   Empty segments are dropped, so the result is a and b.

3. Which service turns a String List into one delimited String without a LOOP?

   - pub.string:concat
   - **pub.string:makeString**  <- correct
   - pub.list:appendToStringList
   - pub.string:tokenize

   makeString joins a list with a delimiter.

4. What must always follow pub.storage:lock?

   - pub.storage:keys
   - **pub.storage:put or pub.storage:unlock, on every path including errors**  <- correct
   - pub.storage:registerStore
   - Nothing, locks are released when the step ends

   A lock without a release on the error path is the usual cause of deadlocks in the short-term store.

5. For a very large XML file, which approach keeps memory use flat?

   - xmlStringToXMLNode then xmlNodeToDocument on the whole document
   - **Read it as a stream and use a node iterator with a moving window**  <- correct
   - Read it as a String and tokenize it
   - pub.io:streamToBytes first

   getXMLNodeIterator with movingWindow releases each record after it has been processed.

## Result

Passed 5 of 5 on the site, +20 points.

## Package contents

A Knowledge check has no flow and nothing to export, so this folder holds the questions, the correct answers and the result only.
