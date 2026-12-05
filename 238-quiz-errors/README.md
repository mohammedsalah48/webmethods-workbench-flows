# Error handling

Topic: Knowledge check | Difficulty: Medium | 20 points | webMethods Workbench Knowledge check quiz (`quiz-errors`)

## Format

Five multiple-choice questions on one topic. Four of five correct passes.

## Questions and the correct answers

1. Where should pub.flow:getLastError be called?

   - At the start of every service
   - **As the first step of the CATCH block**  <- correct
   - In FINALLY
   - Just before the step that might fail

   The error is only available inside the CATCH, before another step overwrites it.

2. pub.client:http receives a 500 response from the backend. What happens to the INVOKE step?

   - It fails with an exception
   - **It succeeds; the status is in header/status and you must check it**  <- correct
   - It retries automatically
   - The service ends

   An HTTP error status is a response, not a service failure.

3. When does a FINALLY block run?

   - Only when the TRY succeeded
   - Only when the TRY failed
   - **Always, whether or not there was a failure**  <- correct
   - Only if there is no CATCH

   FINALLY is where streams, sessions and locks get closed.

4. Which failures are worth retrying?

   - Validation errors
   - **Transient ones such as timeouts and refused connections**  <- correct
   - Authentication failures
   - All of them

   Retrying bad data or bad credentials only repeats the failure.

5. What does pub.flow:throwExceptionForRetry need in order to have any effect?

   - A REPEAT step around it
   - **A caller that can retry: a trigger with retries, or a top-level service with retry configured**  <- correct
   - A FINALLY block
   - Nothing, it always retries

   It signals a transient error; something above the service has to act on that signal.

## Result

Passed 5 of 5 on the site, +20 points.

## Package contents

A Knowledge check has no flow and nothing to export, so this folder holds the questions, the correct answers and the result only.
