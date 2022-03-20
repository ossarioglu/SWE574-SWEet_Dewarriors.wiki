# Introduction

In this document, we aim to have the actors and goals of the system, brief format use cases, fully-dressed format use cases, and some Use-Case diagrams. All use cases are intended to be written in _Essential, and Black-Box Style_, which provides a UI-independent and avoids a system-internals elaboration approach. We intend to elicitate most of the requirements by using these techniques. After the final form of our use cases, we are planning to benefit from each use case to create our software tests, as they correspond to test scenarios.

# Actors and Goals

| Actor  | Goal |
| ------------- | ------------- |
| User  | Register to system<br>Login to System<br>Logout from System<br>Create Services<br>Create Events<br>Take Services<br>Attend Events<br>Cancel Service Attendance<br>Cancel Event Attendance<br>Find Services<br>Find Events<br>Cancel Service Attendance<br>Cancel Event Attendance<br>Rate Services<br>Rate Events<br>Report Inappropriate Services<br>Report Inappropriate Events<br>Expend Credits<br>Follow Users<br>View User Profiles|
| Owner  | Approve Service Attendance Requests<br>Reject Service Attendance Requests<br>Manage Services<br>Manage Events<br>Cancel Services<br>Cancel Events<br>Collect Credits<br>Collect Reputation Points|
| Administrator | View User Activities<br>Boost Services (Featured Services)<br>Review Reported Services<br>Hide or Delete Reported Services<br>Review Reported Events<br>Hide or Delete Reported Events|
| Activity Stream Service | Store User Activities Permanently |
| Recommendation Engine | Present Services and Events that a User will probably like|
| Wikidata / Tag Service | Provide hierarchial tag data for Services and Events|
| Notification Service | Notify Users regarding the system activities they need to know|
| Search Service | Provide relevant results according to Users' search|
| Credit Service | Manage User credits with respect to domain events|

# Brief Format Use Cases
## Register to System
A person without an account visits the system. She/He enters her/his first name, last name, email, password, and password again. The system validates the person's entries and creates a User, which has defaulted 5 credits, with that information. Activity Stream Service logs "User registration".

## Authenticate User
A User visits the system and enters her/his credentials, which are email and password. The system validates the credentials of the User and the User is authenticated. Activity Stream Service logs the "User's login".

## Logout User
A User clicks the logout. Then the system clears her/his session data stored in the system. Activity Stream Service logs the "User's logout".

## Create Service
A User goes to the "Create Service" page, enters the title, location, time, participant limit, credits, requires approval values. User also tags her/his Service, using tags from Wikidata / Tag Service.
User submits the Service and the system records it. Activity Stream Service logs the "Service Creation". Notification Service notifies Users, who probably want to know about the created service.

**Q:** What happens if problems occur with Wikidata when the Tag Service requests?

**Q:** Who are the users that probably want to know about a created service? 

**ASK TO SUZAN HOCA:** What about max service ownership validations? (Instead can we have a credit limit?)

## Create Event
A User goes to the "Create Event" page, enters the title, location, time, participant limit. User also tags her/his Event, using tags from Wikidata / Tag Service (What happens if problems occur with Wikidata?).
User submits the Event and the system records it. Activity Stream Service logs the "Event Creation". Notification Service notifies Users, who probably want to know about the created event.

**Q:** What happens if problems occur with Wikidata when the Tag Service requests?

**Q:** Who are the users that probably want to know about a created service?

**Q:** What about max service ownership validations?

**ASK TO SUZAN HOCA:** First Come First Served? Should we consider any option for Assign/FCFS?


## Take Service
A User views offered services that are relevant to her/his profile. The User requests attendance. Credit Service validates whether the User has sufficient credits to attend the service. If the service requires approval of its Owner, the system creates an Attendance Request, and its status is "Waiting for Approval". Activity Stream Service logs the User's Attendance Request to the service. Notification Service notifies the service owner. The service owner approves the Attendance Request coming from the User. Credit Service validates whether the User has sufficient credits to attend the service. If so, the Credit Service collects the required amount of credit and updates the User's total credit. Activity Stream Service logs the service owner's approval of the User's attendance request. Notification Service notifies the User regarding the approval of her/his Attendance Request to the Service. Notification Service notifies the followers of the User regarding the service attendance of the User.

**Q:** Should we also update and add credits for the service owner as soon as confirmation of Attendance Request occurs? Should we wait for the attendance confirmation of the User?

**Q:** What does "relevant to her his profile" mean?

## Attend Event
A User views events that are relevant to her/his profile. User requests for attendance. As events do not require approval and credits, the system only validates whether the participant limit of the event is still sufficient for the User's attendance. If so, the system User's attendance at the event, increases participant count by one, and updates. Activity Stream Service logs the User's attendance at the event. Notification Service notifies the event owner regarding the attendance of the User. Notification Service also notifies the followers of the User regarding the User's attendance at the event.

**Q:** What does "relevant to her his profile" mean?

**Q:** May events require approval for attendance?

## Cancel Service Attendance
A User requests for the cancellation of her/his attendance at the service. The system deletes the User's service attendance and updates the participant count of the service. Activity Stream Service logs User's service attendance cancellation. Notification Service notifies the service owner regarding the User's service attendance cancellation. Credit Service refunds the User's credits that were collected for the service attendance.

**Q:** What about the cancellation deadline? Is it for Users or Owners?

## Cancel Event Attendance
A User requests for the cancellation of her/his attendance at the event. The system deletes the User's event attendance and updates the participant count of the event. Activity Stream Service logs User's event attendance cancellation. Notification Service notifies the event owner regarding the User's event attendance cancellation.

## Approve Attendance Request
An Owner views attendance requests coming from other Users to the service that she/he owns. The Owner approves a User's attendance request. Credit Service validates whether the User has sufficient credits to take the service. If so, the system stores the User's service attendance. Credit Service collects the required amount of credit from the User and updates the User's total credits. Activity Stream Service logs the Owner's approval and User's attendance at the service. Notification Service notifies the attending User regarding the approval of her/his attendance request at the service. Notification Service notifies the followers of the User regarding her/his attendance at the service.

## Reject Attendance Request
An Owner views attendance requests coming from other Users to the service that she/he owns. The system stores the rejection of the attendance request. Activity Stream Service logs the service attendance rejection. Notification Service notifies the rejected User regarding the rejection of her/his attendance request at the service.

## Modify Service
An Owner goes to the "edit service" page to modify her/his service data. Owner modifies some modifiable fields, such as start date, location, title, participant limit, requires approval. The Owner saves the changes. The system updates the Service. Activity Stream Service logs the update operation and updated fields with their new values. Notification Service notifies participants of the Service regarding the amendments on the Service.

**Q:** Is the "participant limit" a modifiable field? 
**Q:** Is the "requires approval" a modifiable field? 

## Cancel Service
An Owner requests to cancel a Service that she/he owns. The system validates whether the service's cancellation is possible. After her/his confirmation, the system updates the Service's status as "canceled". The system deletes all attendance and attendance requests at the Service. Credit Service refunds the credits collected from the participants that were paid to attend the Service. Activity Stream Service logs the service cancellation. Notification Service notifies the Users either attending or having an attendance request at the service.

**Q:** What are the restrictions regarding a service's cancellation?

## Cancel Event
An Owner requests to cancel an Event that she/he owns. The system validates whether the event's cancellation is possible. After her/his confirmation, the system updates the Event's status as "canceled". The system deletes all attendance and attendance requests at the Event. Activity Stream Service logs the event cancellation. Notification Service notifies the Users either attending or having an attendance request at the event.

**Q:** What are the restrictions regarding an event's cancellation?

## Rate Service
The system asks a User who attended a service for her/his review after the User's confirmation verifies her/his attendance at the Service. The User gives a point between 1-5 for the service and adds her/his comment. Then the User submits. The system records the User's rating and comment. Activity Stream logs the User's comment and rating. Notification Service notifies the Owner about the rating.

**Q: **Is the confirmation of service attendance a correct scenario?