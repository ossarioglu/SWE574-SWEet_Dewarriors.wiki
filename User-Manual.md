## Landing Page:
When any visitor visits the web application at localhost or deployed URL, the first page they visit will be the landing page. 

There will be 2 options, Sign-up and Log-in button, for using the website, users shall push Sign-up button.

<img width="339" alt="image" src="https://user-images.githubusercontent.com/92673495/171853157-9c7201f9-4f27-407f-9b48-7d30bc1519ac.png">


## Registration page:
When cliking on signup button, the Registration page is loaded

<img width="340" alt="image" src="https://user-images.githubusercontent.com/92673495/171853171-b64ecb87-5dc4-4fad-913a-28665aa6c05b.png">

 
If user enters his/her information in the required fields and clicks sign up button, they will be automatically logged in and redirected to the home page.

## Log-in page:


In order to log-in, users shall enter Their usernames and passwords and then click on Enter. After that, if information is correct, the webpage will lead them to the homepage.

<img width="358" alt="image" src="https://user-images.githubusercontent.com/92673495/171853297-eb67ce95-c245-4a0e-b0bb-2858228cd82d.png">


## Home Page:

After users successfuly finish the authentication process, the first page they encounter is the Home Page. On the Home Page, we have an activity stream that shows activities going on in the webapp, like the name of recently created offers, with a button that creates a link to that offer, and other messages when a user starts following another user.  

<img width="347" alt="image" src="https://user-images.githubusercontent.com/92673495/171853374-eef9468b-43fe-4e92-b0cf-852b55888710.png">

## Navbar:

The navbar is providing links to different pages of the application and additionally, it provides a search section. Users can search offers by their title from any page they are currently at, only by typing the desired title into the search section on the navbar.

<img width="347" alt="image" src="https://user-images.githubusercontent.com/92673495/171853418-07e60a20-ddfc-4b09-89f5-67c64e1969be.png">



## Exploring offers section:

Users can search offers based on different sortings:
	
* Keywords of title
* Starting date and time
* Duration of offer
* Tags
* Type of an offer(Event or Service)
* Name of the offer provider
* Geolocation
* Map Geolocation
    *  Geolocation and Map Geolocation can not have different locations
* Distance(by Kilometer)
    * In case of leaving the location empty, the distance of the user's profile location gets calculated.
    * In case user has provided the location, distance gets calculated from the selected location 

<img width="452" alt="image" src="https://user-images.githubusercontent.com/92673495/171853468-1cdce42b-7aa7-46a7-b00c-1221cf46c04a.png">




Badge and Semantic searching impression on search results:

In our system we have 5 different user types, which have different priorities.
Badges from highest to lowest priority:


Newcomer
Community Builder
People with no badges
Master Event Organizer
Great Service Provider

The results of the users’ searching, must have some offers from people with different badges. Our system first gets all the results for newcomers’ offers and adds them to our recommendation algorithm, which gives out a newcomer’s offer that is closest to the user’s profile and users’ search filtering.
Mentioned process happens for the rest of the offers that belong to other badge owners( CommunityBuilder —> People with no badges → Master Event Organizer → Great Service Provider).
And then the mentioned cycle would get repeated over and over, till there is no offer results left.























Messaging:

Users can send each other messages, by clicking on mails from the right navbar.






Then, messaging page would show up. By clicking on the “Compose a new message” button, users can send a message to other users.







Users can even send a message to different users at the same time, to do so, they just have to type a username, then space and another username. After clicking on either Subject or Body input place, the system will automatically recognize the usernames and put ; after each one as a confirmation.





Inside the inbox section, users can see the received messages. Messages with blue colors stand for unread messages and those with normal colors are seen ones.


Users can reply to a message by clicking on the “Reply” button.



By doing so, A pop up message would appear that has the receiver’s username and subject automatically inside it.










In case the received or sent message has more than one receiver, by clicking on “Reply all” button, the system automatically gets all the usernames as the recipients and would automatically add the previous subject as well.














Both sent and received messages, have options to get deleted. For doing so user can click on “Delete” button, and then user needs to confirm deletion. 
















Users can see the deleted messages in the “Deleted” section.





They can restore deleted messages, by clicking on the “Restore” button.








Next, there is another title in the navbar, that leads to the “Create Offer” page. From here, users can type in the required fields: Title, Location, Start Date, Duration, Amendment Deadline, Tags, Participation Limit, Type, and adding a photo. Both Services and Events are considered as offers, and they are created from the same page.


Feed Page:

The feed page is quite similar to the home page, except that they imply only the users that we are following. If the users we follow create new offers or start following new users, the notifications will appear on this page.  


Dropdown on right corner

At the end of the navbar,  we have a dropdown menu, with information of the amount of credit left, and other links that take us to: Profile page, My Offers page, Handshaking page and Mails page. Lastly there is also a link for logging out of the system. Also, notice the red circle on top of the profile image, on right side. This number shows the notifications. If clicked, the webapp leads to a page, where all notifications are listed. User might choose to mark the notification as seen.

Profile Page 

The profile page has some basic information of the user related to: Username, Name, email, credirs, blocked credits, total number of  handshakes, Ranking avarage point, skills, interests, badges, location. Lastly, there is a button leading to the update profile page. All information above, can be edited from the update profile page.



Update Profile Page 

Update profile page is displaying fields that can be edited by the user. The user can change profile picture, choose location, add new tags for their interests and skills from this page.



My Offers page

This page displays as a list, all ongoing offers, belonging to the user. Next to each offer, there are two buttons, one for deleting the offer, and the other for editing offer. Edit offer button takes to edit offer page, where all fields can be modified as the user desires. 

Handshake page

On handshaking page, User can see all people who have aplied to thier offer. Among those, user can choose with whom to handshake and realise the offered service/ event.

Admin page

If entering the website url + /admin/ , in our case, meaning the link below:
http://ec2-52-214-80-212.eu-west-1.compute.amazonaws.com/admin/login/?next=/admin/
we can enter as a superuser: admin, password: admin. From here, we have the ability to delete or edit anything, like users, events, etc.

