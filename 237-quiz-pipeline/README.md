# The pipeline and mapping

Topic: Knowledge check | Difficulty: Easy | 10 points | webMethods Workbench Knowledge check quiz (`quiz-pipeline`)

## Format

Five multiple-choice questions on one topic. Four of five correct passes.

## Questions and the correct answers

1. After an INVOKE step, what happens to the service's output variables if you do not map or drop them?

   - They are discarded automatically
   - **They stay in the pipeline and are visible to later steps**  <- correct
   - They are returned only if declared
   - The step fails

   Outputs stay in the pipeline until something drops them.

2. You link document a to b in a MAP and then change b/name. What happens to a/name?

   - Nothing, b is an independent copy
   - **It changes too, because both names refer to the same document**  <- correct
   - The MAP fails
   - a is deleted

   Linking a document does not deep copy it, so both names point at the same document.

3. What does the Drop action in the Pipeline view do?

   - Deletes the service
   - **Removes a variable from the pipeline at that point**  <- correct
   - Sets the variable to an empty string
   - Hides the variable in Designer only

   Drop removes the variable so later steps and the caller no longer see it.

4. Which variables does a caller receive from a flow service?

   - Only the declared outputs
   - **Everything left in the pipeline when the service ends**  <- correct
   - Only variables linked in the last MAP
   - Nothing unless pub.flow:setResponse is called

   The declared signature documents the contract, but the whole pipeline is returned. That is why cleaning up matters. This is the one this run answered wrongly first time.

5. In Set Value, what does %orderId% mean when variable substitution is ticked?

   - The literal text %orderId%
   - **The current value of the pipeline variable orderId**  <- correct
   - A global variable
   - A comment

   With substitution on, %name% is replaced by the variable's value at run time.

## Result

Passed 4 of 5 on the site, +10 points.

## Package contents

A Knowledge check has no flow and nothing to export, so this folder holds the questions, the correct answers and the result only.
