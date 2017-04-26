## Event Structures
AWS SNS topics are used as the means of communicating between the various internal components (picoservices?) of the application.

- logNotify: is published to whenever any component wishes to log something
- orderNotify: is published to whenever there's a directive to do something with an order
- positionNotify: is published to whenever there's a directive to something with a position 

### Parallel Logging
In order that internal logging doesn't get in the way of the business the application is trying to perform we want to log in parallel to getting on with the day job. What this means is that instead of the orderHandler logging hey I've received an event, we make the logHandler subscribe to the same event as the orderHandler, so they run in parallel when the event is fired.

This means the logHandler needs to be able to understand the content of the event message body, in at least enough detail to know if the message should be sent as an SMS to anyone.

In order to achieve this we set a rule that sets the top level of the message body of an event to contain a few important fields.

### Event Structure
Each event must contain the following high level structure:

    { "time" : "should contain the time of the message",
      "escalate" : "set to sms to make the logger send an SMS containing the body",
      "body" : "contains the event body that will be logged and interpreted by receiving handler" }

We'll provide a wrapper function to consistently set the timestamp of the event, and optionally set the SMS and put the event body where it should be.
 

