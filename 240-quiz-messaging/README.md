# Messaging and triggers

Topic: Knowledge check | Difficulty: Medium | 20 points | webMethods Workbench Knowledge check quiz (`quiz-messaging`)

## Format

Five multiple-choice questions on one topic. Four of five correct passes.

## Questions and the correct answers

1. Why set deliveryMode to PERSISTENT on a JMS message that carries business data?

   - So that it is delivered faster
   - **So that it survives a restart of the JMS provider**  <- correct
   - So that it is encrypted
   - So that several consumers can read it

   Persistence is what survives a provider restart.

2. pub.jms:sendAndWait returns and JMSReplyMessage is null. What happened?

   - The request was rejected
   - **No reply arrived within the timeout**  <- correct
   - The reply had an empty body
   - The connection alias is disabled

   The wait expired with no reply.

3. A messaging trigger calls its service but the document it receives is empty. What is the usual mistake?

   - The trigger is set to concurrent processing
   - **The service's input variable is not named with the full name of the publishable document type**  <- correct
   - The document type is Volatile
   - The service has no outputs

   The trigger passes the document under the fully qualified name of its type; a differently named input stays empty.

4. When should a trigger use serial processing?

   - Whenever speed matters
   - **When documents must be handled in the order they were published**  <- correct
   - When the service is slow
   - When documents are large

   Serial processing keeps the order, at the cost of throughput.

5. With CLIENT_ACKNOWLEDGE, when should a message be acknowledged?

   - As soon as it is received
   - **After it has been processed successfully**  <- correct
   - Before the consumer is created
   - Never

   Acknowledging early means the message is gone even if processing then fails.

## Result

Passed 5 of 5 on the site, +20 points.

## Package contents

A Knowledge check has no flow and nothing to export, so this folder holds the questions, the correct answers and the result only.
