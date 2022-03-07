7th March 2022

# Osman's Notes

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
 


-----------------------------------------------------

# Gokhan's notes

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

# Betul's notes

* Recommendation success algorithm (Like and take the service)
    * System asks you whether you like the recommendation

# Discussions:
* Keywords: Edit, Follow, Recommendation, Browse, Search, History, Featured Service, Main Page (having these featured services), Notifications
   * List Featured Services for admin
* Admin:
   * New users 
* Search:
   * Search containing search parameter by topic, tags, profile, etc.
   * Offline / Online
   * Start date

# Elicitation Questions:
* What's the expectation from "detailed search feature"? (keywords in all areas, date interval, location, service type (online/offline)
* Do we need sorting?
* What's Milestones and Deadline for Demo?
* Is there any different specification for "Handshaking Feature" from last semester?
* How many events to notify the user? Any limitation such as Duration limit (past 7 days)? (or all)
* Should we see the activity details of any user profile visited?
* Will we create a web page from scratch or build one of ourselves webpage?






