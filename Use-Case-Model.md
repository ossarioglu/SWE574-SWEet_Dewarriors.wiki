# Introduction

In this document, we aim to have the actors and goals of the system, brief format use cases, fully-dressed format use cases, and some Use-Case diagrams. All use cases are intended to be written in _Essential, and Black-Box Style_, which provides a UI-independent and avoids a system-internals elaboration approach. Using these techniques, we intend to elicitate most of the functional requirements and clear ambiguities. After the emergence of the final form of our use cases, we are planning to benefit from each use case to create our feature tests, as they correspond to end-to-end scenarios.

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
A User requests for logging out. Then the system clears her/his session data stored in the system. Activity Stream Service logs the "User's logout".

## Create Service
A User goes to the "Create Service" page, enters the title, location, time, participant limit, credits, cancellation deadline. User also tags her/his Service, using tags from Wikidata / Tag Service.
User submits the Service and the system records it. Activity Stream Service logs the "Service Creation". Notification Service notifies Users, who probably want to know about the created service.

**Q:** What happens if problems occur with Wikidata when the Tag Service requests?<br>
**Q:** Who are the users that probably want to know about a created service?<br>
**Q:** What are the limits of some fields? What are the maximum values of the participant limit and credits?

**ASK TO SUZAN HOCA:** What about max service ownership validations? (Instead can we have a credit limit?)

## Create Event
A User goes to the "Create Event" page, enters the title, location, time, participant limit, requires approval values. User also tags her/his Event, using tags from Wikidata / Tag Service (What happens if problems occur with Wikidata?).
User submits the Event and the system records it. Activity Stream Service logs the "Event Creation". Notification Service notifies Users, who probably want to know about the created event.

**Q:** What happens if problems occur with Wikidata when the Tag Service requests?<br>
**Q:** Who are the users that probably want to know about a created service?<br>
**Q:** What about max event ownership validations? Is there a restriction regarding that?<br>
**Q:** Do Events have a cancellation deadline?

**ASK TO SUZAN HOCA:** First Come First Served? Should we consider any option for Assign/FCFS?


## Take Service
A User views offered services that are relevant to her/his profile. The User requests attendance. The system validates whether the application deadline of the Service is not due. If so, the Credit Service validates whether the User has sufficient credits to attend the service. The system creates an Attendance Request, and its status is "Waiting for Approval". Activity Stream Service logs the User's Attendance Request to the service. Notification Service notifies the service owner. The service owner approves the Attendance Request coming from the User. Credit Service validates whether the User has sufficient credits to attend the service. If so, the Credit Service blocks the required amount of credit and updates the User's total available credit. Activity Stream Service logs the service owner's approval of the User's attendance request. Notification Service notifies the User regarding the approval of her/his Attendance Request to the Service. Notification Service notifies the followers of the User regarding the service attendance of the User.

**Q:** What does "relevant to her/his profile" mean?<br>
**Q:** Are the application deadline and cancellation deadline the same objects? If so, we should add this to our requirements.

## Attend Event
A User views events that are relevant to her/his profile. User requests for attendance. As events do not require approval and credits, the system only validates whether the participant limit of the event is still sufficient for the User's attendance. If so, the system stores the User's attendance at the event, increases participant count by one, and updates. Activity Stream Service logs the User's attendance at the event. Notification Service notifies the event owner regarding the attendance of the User. Notification Service also notifies the followers of the User regarding the User's attendance at the event.

**Q:** What does "relevant to her/his profile" mean?<br>
**Q:** May events require approval for attendance?

## Cancel Service Attendance
A User requests for the cancellation of her/his attendance at the service. The system validates the cancellation deadline of the Service whether it is out of date. If so, the system deletes the User's service attendance and updates the participant count of the service. Activity Stream Service logs User's service attendance cancellation. Notification Service notifies the service owner regarding the User's service attendance cancellation. Credit Service releases the block on the User's credits that were collected for the service attendance.

**Q:** What about the cancellation deadline? Is it for Users or Owners?<br>
**A:** It is a value that both affect the Users and the Owners.

**COMMENT:** Consider "NO-SHOW", "FORCE MAJEUR CANCELATION", "AGREED CANCELLATION?"

## Cancel Event Attendance
A User requests for the cancellation of her/his attendance at the event. The system deletes the User's event attendance and updates the participant count of the event. Activity Stream Service logs User's event attendance cancellation. Notification Service notifies the event owner regarding the User's event attendance cancellation.

## Approve Attendance Request
An Owner views attendance requests coming from other Users to the service that she/he owns. The Owner approves a User's attendance request. Credit Service validates whether the User has sufficient credits to take the service. If so, the system stores the User's service attendance. Credit Service blocks the required amount of credit and updates the User's total available credits. Activity Stream Service logs the Owner's approval and User's attendance at the service. Notification Service notifies the attending User regarding the approval of her/his attendance request at the service. Notification Service notifies the followers of the User regarding her/his attendance at the service.

## Reject Attendance Request
An Owner views attendance requests coming from other Users to the service that she/he owns. The system stores the rejection of the attendance request. Activity Stream Service logs the service attendance rejection. Notification Service notifies the rejected User regarding the rejection of her/his attendance request at the service.

## Modify Service
An Owner goes to the "edit service" page to modify her/his service data. The system validates whether the Service's cancellation deadline is not due. If so, the Owner modifies some modifiable fields, such as start date, location, title, participant limit. The Owner saves the changes. The system updates the Service. Activity Stream Service logs the update operation and updated fields with their new values. Notification Service notifies participants of the Service regarding the amendments on the Service.

**Q:** Is the "participant limit" a modifiable field?<br>
**Q:** Is the "credits" a modifiable field? 

## Cancel Service
An Owner requests to cancel a Service that she/he owns. The system validates whether the Service's cancellation deadline is not due. If so, after the User's confirmation the system updates the Service's status as "canceled". The system deletes all attendance and attendance requests at the Service. Credit Service releases the block of the credits collected from the participants that were paid to attend the Service. Activity Stream Service logs the service cancellation. Notification Service notifies the Users either attending or having an attendance request at the service.

**Q:** What are the restrictions regarding a service's cancellation?

## Cancel Event
An Owner requests to cancel an Event that she/he owns. The system validates whether the event's cancellation is possible. After her/his confirmation, the system updates the Event's status as "canceled". The system deletes all attendance and attendance requests at the Event. Activity Stream Service logs the event cancellation. Notification Service notifies the Users either attending or having an attendance request at the event.

**Q:** What are the restrictions regarding an event's cancellation?

## Rate Service
The system asks a User who attended a service for her/his review after the User's confirmation verifies her/his attendance at the Service. The User gives a point between 1-5 for the service and adds her/his comment. Then the User submits. The system records the User's rating and comment. Activity Stream logs the User's comment and rating. Notification Service notifies the Owner about the rating.

**Q:** Is the confirmation of service attendance a correct scenario?

# Fully-Dressed Format Use Cases
| **Use Case UC1: Take Service**  |
| ------------- |
| **Scope:** Community Platform Service<br><br>**Application Level:** user goal<br><br>**Primary Actor:** User<br><br>**Stakeholders and Interests:**<br>- _User:_ Wants easy access to relevant services, expend her/his credits to services that she/he is interested in, easy application to services, no refund errors when service is canceled or her/his application is rejected, strong interaction between other Users, know about Users' activities.<br>- _Owner:_ Wants easily create service offers, collect credits via her/his service offers, no errors regarding credit transfer to her/his account, make her/his service offers visible and well-known, easily categorize her/his service offers, specify service locations easily, modify her/his service offers.<br>- _Activity Stream Service:_ Wants to receive activity creation requests in W3C Activity Streams 2.0 Standard and store them, provide activity stream data to Notification Service.<br>- _Notification Service:_ Wants to notify the various groups of Users for various activities.<br>- _Credit Service:_ Wants to carry out different User credit operations according to various domain events.<br><br>**Preconditions:**<br>- User is identified and authenticated<br>- Owner created at least one service offer that can match with the User<br><br>**Success Guarantee (or Postconditions):** Service Attendance confirmation is saved. Credits blocked from the User are correctly collected. The participant limit is correctly calculated. Activity records are saved. Relevant Users are notified. Reciprocal confirmations of the User and the Owner regarding the Service process are stored. Owner receives the credits equal to Service's credit value.<br><br>**Main Success Scenario (or Basic Flow):**<br>1. User finds a Service that her/his total credits are sufficient to take and applies.<br>2. System stores the User's application to the Service.<br>3. Credit Service blocks the required amount of the User's credits to take the Service.<br>4. Activity Stream Service logs the User's application to the Service.<br>5. Owner receives a notification by Notification Service regarding the User's application to the Service.<br>6. Owner approves the User's application to the Service.<br>7. The System stores the Owner's approval of the User's application to the Service.<br>8. The System stores the User's attendance at the Service.<br>9. Activity Stream Service logs the Owner's approval of the User's application to the Service.<br>10. User receives a notification by Notification Service regarding her/his Service application approval by Owner.<br>11. Followers of the User receive a notification by Notification Service regarding the Service attendance of the User.<br>12. As soon as the Service's date passes, User receives a notification by Notification Service regarding the confirmation of her/his service attendance.<br>13. User confirms that she/he took the Service.<br>14. User provides feedback regarding the Service Owner.<br>15. Owner confirms that the User took the Service.<br>16. Owner provides feedback regarding the User's attitude during the Service.<br>17. After the User's and the Owner's confirmations of each other's attendance, credits of User blocked for the service are reduced from the User's blocked credits.<br>18. After every User attending the Service confirms that the service has been provided by the Owner, the credits value of the Service is transferred to the Owner's account.<br><br>**Extensions (or Alternative Flows)**<br>1a. User applies a Service that her/his total credits are insufficient:<br>&nbsp;&nbsp;&nbsp;&nbsp;1. Inform the User regarding the insufficiency of her/his credits to the Service.<br>&nbsp;&nbsp;&nbsp;&nbsp;2. Suggest Services that the User's credits are sufficient to apply.<br>1-11a. Owner cancels the Service:<br>&nbsp;&nbsp;&nbsp;&nbsp;1. Inform the User regarding the cancellation of the Service.<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1a. The User's application to the Service has been stored before the Service cancellation:<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1. Delete the User's application immediately.<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1b. Credit Service blocked the required amount of the User's credits to take the Service<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1. Release the User's credit block immediately.<br>&nbsp;&nbsp;&nbsp;&nbsp;2. Delete the User's attendance at the Service<br>&nbsp;&nbsp;&nbsp;&nbsp;3. Release the User's credit block for the Service.<br>&nbsp;&nbsp;&nbsp;&nbsp;4. Notify the User regarding the cancellation of the Service.<br>13a. Within 48 hours, User does not confirm that the service has been provided by Owner:<br>&nbsp;&nbsp;&nbsp;&nbsp;1. The system automatically creates and stores service attendance confirmation.<br>&nbsp;&nbsp;&nbsp;&nbsp;2. The system creates feedback for the Owner that has a rating and does not have a comment.<br>&nbsp;&nbsp;&nbsp;&nbsp;3. Notification Service notifies the Owner regarding the automatic confirmation and feedback.<br>13b. Within 48 hours, User rejects that the service has been provided by Owner:<br>&nbsp;&nbsp;&nbsp;&nbsp;1. The system stores the rejection response.<br>&nbsp;&nbsp;&nbsp;&nbsp;2. Notification Service notifies the Owner regarding the rejection response of the User.<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2a. Owner claims that the service has been provided and she/he confirmed that the User took the service:<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1. Owner reports this situation to the Administration.<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2b. Owner claims that the service has been provided and she/he rejected that the User took the service:<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1. Owner reports this situation to the Administration.<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2c. Owner accepts that the service has not been provided:<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1. The system stores the Owner's rejection response.<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2. User's credit block is released immediately.<br><br>**Special Requirements:**<br>// Some non-functional requirements supporting to carry out the functional requirements below will be noted...<br><br>**Open Issues:**<br>- What happens if a User took to a Service does not confirm her/his attendance at the Service and provide feedback.|

| **UC2: Create Service** |
| ------------- |
| **Scope:** Community Platform Service Application<br><br>**Level:** user goal<br><br>**Primary Actor:** Owner<br><br>**Stakeholders and Interests:**<br>- _Owner:_ Wants easily create service offers, easily categorize her/his service offers, specify service locations easily, no implicit errors during service creation.<br>- _Activity Stream Service:_ Wants to receive activity creation requests in W3C Activity Streams 2.0 Standard and store them, provide activity stream data to Notification Service.<br>- _Notification Service:_ Wants to notify the various group of Users regarding service creation.<br>- _Tag Service:_ Wants to provide a hierarchical tag structure via Wikidata.<br><br>**Preconditions:**<br>- Owner is identified and authenticated<br><br>**Success Guarantee (or Postconditions):** Service is saved. Activity records for service creation are saved. Relevant Users are notified.<br><br>**Main Success Scenario (or Basic Flow):**<br>1. Owner goes to "Create Service" page.<br>2. Owner enters Service title.<br>3. Owner searches location and picks the relevant one.<br>4. Owner enters Service date and time.<br>5. Owner enters Service participant limit.<br>6. Owner enters Service amendment deadline.<br>7. Owner tags the Service, using the Tag Service.<br>8. Owner submits the Service.<br>9. System validates whether there are blank values.<br>10. System validates whether the Owner has too many credits to create a Service.<br>11. System stores the Service.<br>12. Followers of the Owner receive a notification by Notification Service regarding the details of the Service that the Owner created.<br><br>**Extensions (or Alternative Flows):**<br>9a. Owner has too many credits to create a Service:<br>&nbsp;&nbsp;&nbsp;&nbsp;1. Inform the Owner regarding the abundance of her/his credits to create a Service.<br>2-8a. Owner submits before accurately filling all values regarding the Service:<br>&nbsp;&nbsp;&nbsp;&nbsp;1. Inform the Owner regarding the validation error emerging due to the blank values.|

| **UC3: Create Event** |
| ------------- |
| **Scope:** Community Platform Service Application<br><br>**Level:** user goal<br><br>**Primary Actor:** Owner<br><br>**Stakeholders and Interests:**<br>- _Owner:_ Wants easily create event offers, easily categorize her/his event offers, specify event locations easily, no implicit errors during event creation.<br>- _Activity Stream Service:_ Wants to receive activity creation requests in W3C Activity Streams 2.0 Standard and store them, provide activity stream data to Notification Service.<br>- _Notification Service:_ Wants to notify various group of Users regarding event creation.<br>- _Tag Service:_ Wants to provide a hierarchical tag structure via Wikidata.<br><br>**Preconditions:**<br>- Owner is identified and authenticated<br><br>**Success Guarantee (or Postconditions):** Event is saved. Activity records for event creation is saved. Relevant Users are notified.<br><br>**Main Success Scenario (or Basic Flow):**<br>1. Owner goes to "Create Event" page.<br>2. Owner enters Event title.<br>3. Owner searches location and picks the relevant one.<br>4. Owner enters Event date and time.<br>5. Owner enters Event participant limit.<br>6. Owner enters Event amendment deadline.<br>7. Owner tags the Event, using the Tag Service.<br>8. Owner submits the Event.<br>9. System validates whether there are blank values.<br>10. System stores the Event.<br>11. Followers of the Owner receive a notification by Notification Service regarding the details of the Event that the Owner created.<br><br>**Extensions (or Alternative Flows):**<br>2-8a. Owner submits before accurately filling all values regarding the Service:<br>&nbsp;&nbsp;&nbsp;&nbsp;1. Inform the Owner regarding the validation error emerging due to the blank values.|