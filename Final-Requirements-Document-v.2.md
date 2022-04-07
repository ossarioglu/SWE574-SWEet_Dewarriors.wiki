## Table of Contents:
1. [I.   Membership and Registration](https://github.com/ossarioglu/SWE574-SWEet_Dewarriors/wiki/Final-Requirements-Document-v.2#membership-and-registration)
1. [II.  Administration of Platform](https://github.com/ossarioglu/SWE574-SWEet_Dewarriors/wiki/Final-Requirements-Document-v.2#administration-of-platform)
1. [III. Features of System:](https://github.com/ossarioglu/SWE574-SWEet_Dewarriors/wiki/Final-Requirements-Document-v.2#features-of-system)
   * [A. Platform Principles](https://github.com/ossarioglu/SWE574-SWEet_Dewarriors/wiki/Final-Requirements-Document-v.2#platform-principles)
   * [B. Service Creation (offering and event) and Amendments](https://github.com/ossarioglu/SWE574-SWEet_Dewarriors/wiki/Final-Requirements-Document-v.2#service-creation-offering-and-event-and-amendments)
   * [C. Search](https://github.com/ossarioglu/SWE574-SWEet_Dewarriors/wiki/Final-Requirements-Document-v.2#search)
   * [D. Profile Management and Friendship](https://github.com/ossarioglu/SWE574-SWEet_Dewarriors/wiki/Final-Requirements-Document-v.2#profile-management-and-friendship)
   * [E. Notification](https://github.com/ossarioglu/SWE574-SWEet_Dewarriors/wiki/Final-Requirements-Document-v.2#notification)
   * [F. Request and Assignment](https://github.com/ossarioglu/SWE574-SWEet_Dewarriors/wiki/Final-Requirements-Document-v.2#request-and-assignment)
   * [G. Handshaking](https://github.com/ossarioglu/SWE574-SWEet_Dewarriors/wiki/Final-Requirements-Document-v.2#handshaking)
   * [H. Timeline Management](https://github.com/ossarioglu/SWE574-SWEet_Dewarriors/wiki/Final-Requirements-Document-v.2#timeline-management)

## Membership and Registration:
**I.1.** Authenticated users can use the platform. Members, who are real people, form the community.  
**I.2.** Guests users can monitor the most popular upcoming public events, recent events, what kind of services provided, basic offerings and what's going on at society.  
**I.3.** Guests shall be able to search for services, events, members, locations.   
**I.4.** Guests shall not be able to see members participating in the events.   
**I.5.** Guests shall not be able to attend public events accepting limited members.   
**I.6.** Guests shall not be able to officially attend public events accepting unlimited people.   
**I.7.** Guests shall see registration advice to the application.   
**I.8.** In order to be authenticated, users should follow a sign-up process.   
**I.9.** Sign-up process requires providing information below: These are mandatory fields, which needs to be filled before using service.  
* Valid email address and password
* Username
* First name
* Last name
* Mobile phone number.
* Personal interests and skills with information on "What do you know or good at?", "What would you like to learn or interested in?"
* A short bio
* Location
* Picture is an optional field, maybe beneficial for attacking users for your services, or getting service.

**I.10.** Members shall receive a verification email after registration.  
**I.11.** System shall not have any approval pending process which means everyone can join the community.  
**I.12.** Members will have 5 gift credits for the signup  
**I.13.** Members shall be able to log in by email and password.  
**I.14.** Platform users are equal and from an idealistic community , so services offered has no superiority against each other, and users shall not be able to sell any products.  
**I.15.** General morality rules are applied in system: no offensive arguments, no porn, no illegal service, no unethical behavior. 
**I.16.** Whenever user doesn't follow any of these rules, they are flagged as inappropriate. If there are more flags, admins can remove user from system.  
**I.17.** "New Comers" to systems are promoted by reminders.  
**I.18.** There are "Badges" for level of users. "Mentor" badged users interact with community, help "new comers" to make new friends.  
**I.19.** Application shall keep personal data properly in accordance with KVKK. 
**I.20.** Badges shall consist of Master Event Organizer, Great Mentor for Novices, Great Service Provider.  
**I.21.** Master Event Organizer badge shall be deserved after organizing 30+ events.  
**I.22.** Great Mentor for Novices badge shall be deserved after taking 10+ services from novice members.  
**I.23.** Great Service Provider badge shall be deserved after giving 30+ services and having reputation points 4/5.  
**I.24.** There needs to be a small bonus for people who takes offers from new comers. 


## Administration of Platform:
**II.1.** A group of moderators will be assigned as admin at first.  
**II.2.** Administrator user shall view and modify information for all registered users, all offers and events created by users, view activities of other users.  
**II.3.** Admin, as a superuser, shall get a notification, in order to decide on removing a special service, if certain amount of people have flagged it illegal.  
**II.4.** If there is inappropriate things in services, users can report and admins can set it as invisible.  
**II.5.** Admin shall remove a user from the community, in case offering an illegal service had been repeated by her/him.  
**II.6.** Admin shall be able to reset the users’ credit, in case the user keeps repeating not showing up to an activity which she/he was supposed to offer or take.  
**II.7.** Admin shall be able to send a ‘come to sense’ message to a user who has not shown up to her/his offered or taken activity.  
**II.8.** Admins shall be able to manually add a user in case there is a problem with her/his account.  
**II.9.** Admins shall be able to manually remove a user.  
**II.10.** Admins shall be able to solve the software related problems.  
**II.11.** Admins shall be able to see all the conflicts as well as private details of each user.  
**II.12.** According to conflict resolution, users lose credits, or get bad reputation. A mechanism to report and admin is required.  
**II.13.** Admin can promote new comers' events in the system.  
**II.14.** Admin shall have a dashboard to view activities at system.  
* How may users
* How may logins
* How may activity in system
* Compare situations in interval of times in Graphs with fancy looking
* Customizable time interval selection as default week

**II.15.** Admin applies Showcase (featured) services that they don’t have attention, and nobody noticed for promoting them.  
**II.16.** Admin manages inappropriate service flag (inactive - in visible).  

## Features of System:
### Platform Principles

1. Platform will be a web application having frontend and backend.
1. System should be capable of giving service for millions of users. As prototype, capacity for fewer is ok.
1. The community consists of members, their services, and events. Mutually providing and taking services, members maintain their existence in the community.
1. The currency of the community is hour. Members begin their journey in the community with an initial amount of this currency. During their journey in the community, they spend their hours when they take service and they earn hours when they provide a service.
1. A new member shall initially have 5 hours to take services (could be parametric, and be updated by admin as needed)
1. User can be only at one event at the same time (no double-booking)
1. Users shall only be able to offer services, whenever their credits had been reseted by the admin after punishment.
1. Users shall not be able to request for joining an offered service in case they do not have enough credit.
1. Credit limit is max 15 hours, so credits can be between 0 to 15. If user have 15 credits, he/she cannot offer new service.
1. Users shall be able to only offer up to 10 services before they join other peoples’services. (could be parametric)
1. Time and location service should work (given distance to given location) for searching activities



### Service Creation (offering and event) and Amendments

1. Users can offer services to other signed community members by creating offerings in system.
1. Users can create recursive events for fixed times (i.e. for next 3 Sundays at 2:00 pm), each event should be seperate events.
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
1. Users will be able to edit their services
1. Users will be able to delete their services
1. Users shall be able to customize deadline for cancelation on their offered services.
1. Users shall lose credits for canceling the offered or taken service on a due date.
1. Service offerer shall be able to set a deadline for requesting to join her/his offered activity.
1. When a service is canceled by its owner, credits paid by the participant members shall be refunded to them.
1. When a service is canceled by its owner, credits paid for the service to the owner shall be subtracted with the credit of service.
1. Cancelled services shall be able to be seen on the timeline with the status canceled.
1. Users can create social events as a non-credit activity.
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
1. In order to dicipline participation for these non-credit activities, a deposit amount is deducted from your account when you apply the event, and it’s returned back after participation of event. Amount of this refundable credit shall be decided by organiser
1. Users shall not get any punishments for not showing up to the events.
1. Events shall have a rate.
1. Users shall be able to create events with time, location, duration and optionally number of people allowed.
1. Services shall have a rate.
1. Users shall be able to offer services together.
1. Users can create an offering as a group-event, however, user doesn't get total time credits of all participants.
1. Events shall have privacy options with options public/private.
1. Events shall have an optional participant picking option.

### Search
1. Users can search and find services at platform by a keyword, the result shall consist of services, events, members related to the keyword.
1. The search function shall not work case sensitive.
1. Users can filter the search result by providing filter areas like credits date etc.
1. Users shall filter search results with type.
1. Platform offers services according to availability of time credits after user searches events in system.
1. Users shall be able to do add the services they need, to the platform in case no one is offering it, this way other users can get triggered and offer these services.
1. Services searched but not found by members shall be displayed on a board to whole members.
1. Search shall have a "Recommendation Feature":
     * Services that may be interesting for me
     * Start with profile, and track user behaviors, compare similar users having similar behaviors, and use data for recommendation.
     * Recommendation success algorithm (Like and take the service) checks whether you like the recommendations 
1.Search results, shall be a mixture of new comers offer and others.

### Profile Management and Friendship
1. Members shall be able to follow each other.
1. Members shall be able to see their following and follower members.
1. Members shall have a page, on which their services are represented.
1. Members shall be able to see upcoming and past events.
1. Members shall be able to see attendees of upcoming and past events.
1. Members shall be able to see the services offered by their following friends.
1. Members shall be able to see the activities and events, taken by their following friends.
1. Members shall be able to see the activities that might be interesting to them based on their profiles.
1. Members shall have an option for not sharing their joint activities with others.
1. Members shall be able to see services offered by new comers.
1. Members shall be able to send messages to each other via the application.
1. Members shall be able to send emails to each other via the application.
1. Members shall be able to see each person’s and each activity’s reviews and rates.
1. Users shall be able to exchange contact information after agreeing on a service.
1. History of services (what services are offered) should be reached at my own activities (Activity Log)
1. Recent activities of following users shall be viewed as  who’s editing, who is active with W3C activity stream standard (When somebody is doing something)

### Notification
1. System should notifications when any transaction happens about user related features, Notification service works for entire system
1. Participant members of the event shall be notified when the event owner cancels the event.
1. Members shall be notified of the upcoming events they participate in.
1. Users shall get a ‘Notice me’ badge from the system, in case they had tried to get into multiple activities but no one had selected them so far.

### Request and Assignment
1. Users should apply for services. They can apply multiple times, however their application is limited according to their credits.
1. When users apply, their credit is blocked for the amount required for offering.
1. There is an approval process for offering users. He/she checks applications and decide on user to get service.
1. Users can decline its service attendees
1. If user is not selected for offering, his/her blocked credit is returned back to user.
1. Appointments can be cancelled affecting reputation point.
1. Users can list their service attendees

### Handshaking
1. After service occurs, users evaluate each other by rating and give comments on below affecting reputation points.
   * punctuality of participation: ontime / late / cancel
   * content
   * personal views
1. Members shall be able to vote for an event between scores 1 and 5.
1. Reputation point of members shall be the average rate of all services and events a member owns.
1. Service offerer shall be able to receive the promised credits only after the activity, when she/he claims that service had been successfully offered on the promised conditions and service taker approves that service had been successfully received.
1. Reputation scoring is based on whether service is taken/given. If a user doesn't follow a scheduled appointment, or cancel last minute, reputation score is decreased.
1. Members shall be able to vote for events they attended.
1. Members shall be able to vote for services they attended.
1. Members shall be able to comment for services they receive.
1. Voting for services members receive shall be optional.
1. Voting for events members attend shall be optional.
1. Commenting on services members receive shall be optional.
1. Commenting on events members attend shall be optional.

### Timeline Management
1. Platform should have a timeline for users, so users can be updated on recent events, interested topics, and “New Comers” joining to system.
1. Cancelled events shall be able to be seen on the timeline with the status canceled.
1. W3C Activity streams standards should be used to represent events such as when somebody has done something
