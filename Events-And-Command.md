### What is command and event ?
Command : intention to do something.which may fail . expression of intent. Present tese
Event :  is  a fact . It has happened. Past tense


* Look for constraints which may inhibit or fail the command to be executed
* Constraints can be solve as a structural problem or temporal problem. structural where a query brings the state and temporal where event itself help to determine the state
* All states are just the consequence of events happening over a time. just like conscious is reflection of thoughts which are nothing but events happened in past
* temporal modeling, lot of services are interacting . Where a Process is started and ending.
* event give what, when and why, a structural model may not be able to shed any light on this

### CQRS
* 2 parts  command and queries
* command model : dealing with commands to perform the operations
* Query model to answers questions(scatter/gather result)
* they are separated physically but can be part of same business process
* events - perform an operation and into query model as well as into command model too. they also sync command and query model.
* event sourcing -  list of all events result to a specific state
