## Membership and Registration:
|**Requirements** | **Osman** | **Gökhan** | **Zahra** | **Sabri** |
|:------------------|:-----|:-------|:-----|:-----|
|Authenticated users can use the platform. Members, who are real people, form the community.|x|x|||
|Guests users can monitor the most popular upcoming public events,  recent events, what kind of services provided, basic offerings and what's going on at society.|x|x|x||
|Guests shall be able to search for services, events, members, locations.|x|x|x||
|In order to be authenticated, users should follow a sign-up process.|x|||x|
|Sign-up process requires providing information below: These are mandatory fields, which needs to be filled before using service.|x|x|x||
|     * Valid email address and password|x|x|x||
|     * Username|x||x||
|     * First name|x|x|x||
|     * Last name|x|x|x||
|     * Mobile phone number.||x|||
|     * Personal interests and skills with information on "What do you know or good at?", "What would you like to learn or interested in?" |x|x|x||
|     * A short bio|x|x|||
|     * Location|x|x|x||
|Picture is an optional field, maybe beneficial for attacking users for your services, or getting service.|x||x||
|Members shall receive a verification email after registration.||x|||
|System shall not have any approval pending process which means everyone can join the community.|||x||
|Members will have 5 gift credits for the signup|x|||x|
|Members shall be able to log in by email and password.||x||x|
|Platform users are equal and from an idealistic community , so services offered has no superiority against each other, and users shall not be able to sell any products.|x||x||
|General morality rules are applied in system: no offensive arguments, no porn, no illegal service, no unethical behavior|x||x||
|Whenever user doesn't follow any of these rules, they are flagged as inappropriate. If there are more flags, admins can remove user from system.|x||x||
||||||
|"New Comers" to systems are promoted by reminders.|x|x|x||
|There are "Badges" for level of users. "Mentor" badged users interact with community, help "new comers" to make new friends.|x|x|x||
| **Below Requires Team Discussion** |||||
|Badges shall consist of Master Event Organizer, Great Mentor for Novices, Great Service Provider.||x|||
|Master Event Organizer badge shall be deserved after organizing 30+ events.||x|||
|Great Mentor for Novices badge shall be deserved after taking 10+ services from novice members.||x|||
|Great Service Provider badge shall be deserved after giving 30+ services and having reputation points 4/5.||x|||
||||||
|Users will be able to recover their password||||x|
|Users can edit their profile information||||x|
|Users will be able to logout||||x|
|User shall be blocked after 10 invalid password attempt.||||x|
|Users' password shall be stored in database with MD5 hash.||||x|
|Users shall not be able to set a password less than 8 character.||||x|
|Application shall keep personal data properly in accordance with KVKK||||x|
||||||
|Guests shall not be able to see members participating in the events.||x|||
|Guests shall not be able to attend public events accepting limited members.||x|||
|Guests shall not be able to officially attend public events accepting unlimited people.||x|||
|Guests shall see registration advice to the application.||x|||

## Administration of Platform:
|**Requirements** | **Osman** | **Gökhan** | **Zahra** | **Sabri** |
|:------------------|:-----|:-------|:-----|:-----|
|A group of moderators will be assigned as admin at first.|x||||
|Administrator user shall view and modify information for all registered users, all offers and events created by users, view activities of other users.|||x|x|
|Admin, as a superuser, shall get a notification, in order to decide on removing a special service, if certain amount of people have flagged it illegal.|x||x||
|Admin shall remove a user from the community, in case offering an illegal service had been repeated by her/him.|||x|x|
|Admin shall be able to reset the users’s credit, in case the user keeps repeating not showing up to an activity which she/he was supposed to offer or take.|||x||
|Admin shall be able to send a ‘come to sense’ message to a user who has not shown up to her/his offered or taken activity.|||x||
|Admins shall be able to manually add a user in case there is a problem with her/his account.|||x||
|Admins shall be able to manually remove a user.|||x|x|
|Admins shall be able to solve the software related problems.|||x||
|Admins shall be able to see all the conflicts as well as private details of each user.|x||x||
|According to conflict resolution, users lose credits, or get bad reputation. A mechanism to report and admin is required.|x||||
|As 2nd version, delegation to some users is possible according to good-will.|x||||

## Features of System:
|**Requirements** | **Osman** | **Gökhan** | **Zahra** | **Sabri** |
|:------------------|:-----|:-------|:-----|:-----|
|**To be updated**|||||





# NEW SEMESTER Requirements

We will make all non-working services working
Application process flow

REQUIREMENTS
* Deadline feature
	* DL for apply
	* Editing DL - notification for editing (last 24 hours no edit)
* Notification have to work for entire system
* Time and location have to work (given distance to given location) OSLO example
* History of services - what services are offered. My own activities (Activity Log)
* Follow users works
	* Recent activities of following users: who’s editing, who is active W3C standard activity (When somebody is doing something)
* Admin user type: Gives you  ability to see entire system. 
	* How may users, logins, activity in system (DASHBOARD) 
		* Compare situations in interval of times (Graphs - fancy looking)
		* Customizable time (interval selection) Default week could be used
	* Admin - Showcase (featured) services that they don’t have attention, but nobody noticed
	* Inappropriate service flag (inactive - in visible)
* Search active
* Recommendation Feature:
	* Services that may be interesting for me
	* Start with profile, and track user behaviors, compare similar users having similar behaviors, and use data for recommendation.

PLATFORM:
* Web application development

- Notifications have to work, location and time has to work, search has to work 
- History of services. I must be able to see what I offered and What services I received. I must be able to see the number of things.
- I will be able to see follow activities.
- We must use W3C Activity streams standards to represent events such as when somebody has done something.
- There must be a user type admin. This user must see how many services have been created, who logged in, etc.
- Admin can see a service which is very well but anybody did not apply. It may set a featured service. There may be a featured services queue.
- If there is inappropriate things in services, users can report and admins can set it as invisible.
- There should be a recommendation engine. We must have a recommendations page. We should show the services in which the user probably will like to the user.
- Admin must be able to see activities by date.
- There must be an application deadline to services.

* Recommendation success algorithm (Like and take the service)
    * System asks you whether you like the recommendation

* Keywords: Edit, Follow, Recommendation, Browse, Search, History, Featured Service, Main Page (having these featured services), Notifications
   * List Featured Services for admin
* Admin:
   * New users 
* Search:
   * Search containing search parameter by topic, tags, profile, etc.
   * Offline / Online
   * Start date
