## Table of Contents:
* A. [Membership and Registration](https://github.com/ossarioglu/SWE574-SWEet_Dewarriors/wiki/Revision-of-Requirements-for-MVP2#a-membership-and-registration)

* B. [Administration of Platform](https://github.com/ossarioglu/SWE574-SWEet_Dewarriors/wiki/Revision-of-Requirements-for-MVP2#b-administration-of-platform)

* C. [Features of System:](https://github.com/ossarioglu/SWE574-SWEet_Dewarriors/wiki/Revision-of-Requirements-for-MVP2#c-features-of-system)

   * a) [Platform Principles](https://github.com/ossarioglu/SWE574-SWEet_Dewarriors/wiki/Revision-of-Requirements-for-MVP2#c-a-platform-principles)
   * b) [Service Creation (offering and event) and Amendments](https://github.com/ossarioglu/SWE574-SWEet_Dewarriors/wiki/Revision-of-Requirements-for-MVP2#c-b-service-creation-offering-and-event-and-amendments)
   * c) [Search](https://github.com/ossarioglu/SWE574-SWEet_Dewarriors/wiki/Revision-of-Requirements-for-MVP2#c-c-search)
   * d) [Profile Management and Friendship](https://github.com/ossarioglu/SWE574-SWEet_Dewarriors/wiki/Revision-of-Requirements-for-MVP2#c-d-profile-management-and-friendship)
   * e) [Notification](https://github.com/ossarioglu/SWE574-SWEet_Dewarriors/wiki/Revision-of-Requirements-for-MVP2#c-e-notification)
   * f) [Request and Assignment](https://github.com/ossarioglu/SWE574-SWEet_Dewarriors/wiki/Revision-of-Requirements-for-MVP2#c-f-request-and-assignment)
   * g) [Handshaking](https://github.com/ossarioglu/SWE574-SWEet_Dewarriors/wiki/Revision-of-Requirements-for-MVP2#c-g-handshaking)
   * h) [Timeline Management](https://github.com/ossarioglu/SWE574-SWEet_Dewarriors/wiki/Revision-of-Requirements-for-MVP2#c-h-timeline-management)

## A. Membership and Registration:
1. Guest users shall monitor the most popular upcoming public events, recent events, services and offerings. 
1. Guests shall search for services, events, members, locations.
1. Guests shall not see members participating in the events.
1. Guests shall not attend public events accepting limited members.
1. Guests shall not officially attend public events accepting unlimited people.
1. Guests shall see registration advice to the application.
1. Users shall follow a sign-up process to become authenticated.
1. Users shall sign up to use services.
1. Users shall provide the following mandatory fields for the Sign-up process:
    * Valid email address and password
    * Username
    * First name
    * Last name
    * Mobile phone number.
    * Personal interests and skills
    * A short bio
    * Location
    * Profile Picture
1. Members shall receive a verification email after registration.
1. System shall not have any approval pending process.
1. System shall give users 5 gift credits at signup.
1. Members shall log in by email and password.
1. Users shall not sell any products.
1. System shall promote some offers given by "New Comer" users.
1. The users shall give and receive "Badges"
1. System shall have a system for "Badges".
1. Badges shall be given by users to other users.
1. Badges shall represent different characteristics of users (example: "Mentor" badged users interact with community, help "new comers" to make new friends).
1. System shall keep personal data properly in accordance with KVKK.
1. Badges shall consist of Master Event Organizer, Great Mentor for Novices, Great Service Provider.
1. Master Event Organizer badge shall be deserved after organizing 30+ events.
1. Great Mentor for Novices badge shall be deserved after taking 10+ services from novice members.
1. Great Service Provider badge shall be deserved after giving 30+ services and having reputation points 4/5.

## B. Administration of Platform:
1. Users shall report any other user whose behavior is considered offensive.
1. System shall notify the Admin when a users is reported.
1. Admins shall ban any reported user who post offensive arguments, porn, illegal service, and similar unethical behavior.
1. Admin shall reset the users’ credit, if user keeps not showing up to registered activities.
1. Admin shall send a ‘come to sense’ message to a user who has not shown up to her/his offered or taken activity.
1. Admins shall manually add a user in case there is a problem with the user's account.
1. Admins shall be able to manually remove a user.
1. Admins shall solve the software related problems.
1. Admin shall promote newcomer's events in the system.
1. Admin shall view and modify information for: registered users, offers and events created by users, activities of other users.
1. Admin shall have a dashboard to view the status of the system.
     * How many users
     * How many logins
     * How many activities
     * Display and compare activity time in Graphs
     * Customizable time interval selection as default week
1. Admin shall feature services with small number of interactions, if admin considered the service useful and worthy of promoting

## C. Features of System:
### C. a) Platform Principles

1. System shall be a web application.
1. System shall be capable of giving service for millions of users. 
1. The prototype of the system shall have a lower capacity.
1. The system shall consist of members who mutually provide&take services and create&join events. 
1. The currency of the system shall be measured in hours.
1. Users shall receive hours for provided services.
1. Users shall spend hours for taken services.
1. User shall attend only one event at one time (no double-booking)
1. Users shall not be able to request joining an offered service in case they do not have enough credit.
1. Maximum credit of the users shall be 15 hours. 
1. System shall not allow users, who already have 15 hours of credit, to give services.



### C. b) Service Creation (offering and event) and Amendments

1. Users shall offer services to other users by creating offerings in system.
1. Users shall be able to create recursive events for fixed times (i.e. for next 3 Sundays at 2:00 pm), each appointment should be separate events.
1. Services categories' shall be created by the service category entries of members.
    * Services shall have a title.
    * Services shall have a location.
    * Services shall have a description.
    * Services shall have duration.
    * Duration of services shall be based on hours.
    * Services shall have content.
    * Services shall have a participation limit.
    * Deadline feature
         * DL for apply
         * Editing DL - notification for editing (last 24 hours no edit)
1. Users shall be able to edit their services
1. Users shall be able to delete their services
1. Users shall set a deadline date for possible cancelation of their offered services.
1. Users shall lose credits for canceling the offered or taken service after the cancellation deadline.
1. Service offerer shall set a deadline for requesting to join her/his offered activity.
1. When a service is canceled by its owner, credits paid by the participant members shall be refunded to them.
1. When a service is canceled by its owner, credits paid for the service to the owner shall be subtracted from the owner.
1. Cancelled services shall be seen on the timeline with the status canceled.
1. Users shall create social events, which are non-credit activities.
    * Events shall have a location.
    * Events shall have a title.
    * Events shall have a description.
    * Events shall have a start date.
    * Events shall have an end date.
    * Events shall have a weekly/monthly/yearly/one-time repetition term.
    * Events shall have participants.
    * Events shall have an optional participant limit.
    * Deadline feature
         * DL for apply
         * Editing DL - notification for editing (last 24 hours no edit)
1. System shall deduct a deposit amount from the event participants at application. 
1. System shall return the deposit amount to the event participants after the event takes place. 
1. Event organiser shall decide on the amount of the refundable credit. (This process is designed to dicipline participation in non-credit activities).
1. Users shall not get any punishments for not showing up to the events.
1. Events shall have a rating, given by their participants.
1. Users shall create events with time, location, duration and optionally number of people allowed.
1. Services shall have a rating, given by their participants.
1. Service providers shall be able to offer services designed for multiple simultaneous service takers.
1. All takers of services with multiple-simultaneous-service-takers shall pay the service credit representing the duration of the service (ex. -1 hour credit taken from 3 participants).
1. Providers of services with multiple-simultaneous-service-takers shall receive the payment only once, representing the duration of the service (ex. +1 hour credit given. NOT 3x1= 3 hours).
1. Events shall have privacy options with options: public/private.
1. Public events shall be distributed to the applicants according to the first come first served principle.
1. Private events shall have a participant picking option.
1. Creators of private events shall display all applicants, decide on the participants, select participants and decline the rest of the applicants.

### C. c) Search
1. Users shall search and find services, events, members by typing keywords in the search bar and clicking on search button.
1. The search results shall consist of services, events, members related to the keyword.
1. The search function shall not work case sensitive.
1. System shall provide filters for the search result by providing filter areas like credits, date, time, location etc. 
1. Users shall filter search results, by using the filters provided by the system.
1. Search results shall display services according to user's availability of time credits.
1. Services searched but not found by members shall be displayed on a board to whole members.
1. Users shall search services they need to the platform in case no one is offering it, to trigger other users to possibly offer these services.
1. Search shall have a "Recommendation Feature":
     * Services that may be interesting for me
     * Start with profile, and track user behaviors, compare similar users having similar behaviors, and use data for recommendation.
     * Recommendation success algorithm (Like and take the service) checks whether you like the recommendations 
1. Search results shall be a mixture of popular offers, offers provided by newcomers, recommended offers and others.

### C. d) Profile Management and Friendship
1. Members shall follow each other.
1. Members shall see their following and follower members.
1. Members shall have a page, on which their services are represented.
1. Members shall see upcoming and past events.
1. Members shall see attendees of upcoming and past events.
1. Members shall see the services offered by their following friends.
1. Members shall see the activities and events, taken by their following friends.
1. Members shall see the activities that might be interesting to them based on their profiles.
1. Members shall have an option for not sharing their joint activities with others.
1. Members shall see services offered by new comers.
1. Members shall send messages to each other via the application.
1. Members shall send emails to each other via the application.
1. Members shall see each person’s and each activity’s reviews and rates.
1. Users shall exchange contact information after agreeing on a service.
1. Users shall see their own activities (Activity Log) at "History of services" (what services have been offered so far).


### C. e) Notification
1. System shall send notifications related to the following user activities:
     * request to join offer,
     * approval of request to the offer, 
     * reporting user, 
     * cancellation of the offers to be joined,
     * creation of new offer
     * upcoming offers
1. System shall give a ‘Notice me’ badge to the users who tried to get into +10(could be parametric) activities but no one had selected them so far.

### C. f) Request and Assignment
1. Users shall apply for services if their credits are enough to afford that service.
1. System shall block the required service credit amount of the users who applied to a service, but have not been confirmed as official attendants by the service provider.
1. Service providers shall display all service applications, accept applicants as official attendants and decline all other applicants.
1. System shall return the blocked credit amount of the declined applicants.
1. Users shall be able to cancel appointments.
1. Canceling appointments shall decrease the reputation points.
1. Users shall display the list of service attendees.

### C. g) Handshaking
1. After service occurs, users shall evaluate each other by rating and giving comments.
   * possible evaluation criteria:
       * punctuality of participation: ontime / late / cancel
       * content
       * personal views
1. The evaluations shall affect the reputation points.
1. Members shall vote for an event between scores 1 and 5, 5 meaning the highest rank.
1. Reputation point of a member shall be the average of the ratings given for all services and events of that member.
1. Service offerer shall receive the service credits after the rating of the activity, when she/he claims that service had been successfully offered on the promised conditions and service taker approves that service had been successfully received.
1. Members shall vote for events they attended.
1. Members shall vote for services they attended.
1. Members shall comment for services they receive.
1. Voting for services members receive shall be optional.
1. Voting for events members attend shall be optional.
1. Commenting on services members receive shall be optional.
1. Commenting on events members attend shall be optional.

### C. h) Activity stream Management
1. System shall have an activity stream feature.
1. Users shall see the activities of their followed users via the activity stream.
1. The activity stream shall display notifications of: recently created events, recently canceled events, friends who joined events, “New Comers” joining the system, new logged in friends.
1. Activity stream feature shall verify the W3C Activity streams standards.

