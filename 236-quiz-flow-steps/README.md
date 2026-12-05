# Flow steps

Topic: Knowledge check | Difficulty: Easy | 10 points | webMethods Workbench Knowledge check quiz (`quiz-flow-steps`)

## Format

Five multiple-choice questions on one topic. Four of five correct passes.

## Questions and the correct answers

1. Which step runs exactly one of its children?

   - SEQUENCE
   - **BRANCH**  <- correct
   - LOOP
   - REPEAT

   BRANCH picks the one child whose label matches the switch.

2. Inside a LOOP over the list items, what does the variable items hold?

   - The whole list
   - **The current element**  <- correct
   - The index of the current element
   - Nothing: it is hidden during the loop

   Each iteration replaces the array variable with the current element.

3. A BRANCH has children labelled A, B and $default. The switch variable does not exist. Which child runs?

   - A
   - None, the BRANCH fails
   - **$default**  <- correct
   - B

   With no $null label, a missing variable falls through to $default.

4. What does a SEQUENCE that exits on SUCCESS do?

   - Runs every child regardless of failures
   - **Stops at the first child that succeeds**  <- correct
   - Stops at the first child that fails
   - Runs its children in parallel

   Exit on SUCCESS tries each child until one completes without error.

5. Which step would you use to try an operation again after a failure?

   - LOOP
   - **REPEAT**  <- correct
   - BRANCH
   - EXIT

   REPEAT repeats its children on FAILURE, with a count and an interval.

## Result

Passed 5 of 5 on the site, +10 points.

## Package contents

A Knowledge check has no flow and nothing to export, so this folder holds the questions, the correct answers and the result only.
