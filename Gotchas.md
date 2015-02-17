### Timers

**WARNING!!!**  
JavaScript's native timer functions, `setTimeout` and `setInterval`, should not be used in redwood experiments and neither should AngularJS's $timeout provider or any other timer functions from libraries such as jQuery. Using any of these timers will likely cause issues especially if a subject page is refreshed as they cannot be controlled by the redwood framework. Redwood provides its own timeout function, `rs.timeout`, that can be used instead. It also provides a syncrhonizedStopWatch service which can be used in particular cases. Please read the [[page on timers|Timers]] for more details.
### User input

State changes: in order to keep an experiment from breaking on page refreshes, all user input should be handled using redwood messages. So, when the user clicks a button for instance, no state change should take place immediately. Instead, a message should be sent using rs.trigger or rs.send, and then only when that message is received should any state change take place.

Double-input: It is often necessary to prevent the user from submitting an input twice, before the first one has been processed. A general pattern to prevent this could be: disable the input when the user clicks on it (before sending the message), and then enable it again after processing the message.

### Background
Redwood is based on a messaging framework where clients (subject and admin browsers) send messages to the router (running on the redwood server). The router then echoes these messages to all other clients. The state of a running experiment is defined by the set of messages that have been sent from clients to the server. When a client page is refreshed, the router will resend the entire message queue to that client and it is expected that this will be sufficient to restore the state of the client. Any functionality that executes in response to events other than messages (eg. user input events, JavaScript timer events, etc) will not be executed when the message queue is replayed. For this reason it is imperative that all functionality that involves a change of subject state should be executed in response to a message. All events generated using the RedwoodSubject JavaScript library (e.g. `trigger` and `send`) will send the required messages to the server.
