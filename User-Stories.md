# User Stories
## Users
### Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the /signup page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in
 * As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
    * When I'm on the /login page:
      * I would like to be able to enter my email and password on a clearly laid out form.
      * I would like the website to log me in upon successful completion of the lob-up form.
        * So that I can seamlessly access the site's functionality.
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User
* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the /signup or /login pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out
* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying recent popular games.
      * So that I can easily log out to keep my information secure.

## Profile
* As a logged in user, I would like to have access to my profile page via my profile icon, located at the top right corner of the nav bar. The nav bar is displayed on every page.

## Edit
* I can edit my profile via a pen icon on my profile page, when I click on this pen icon, I’m redirected to an editing form where I can edit my profile. 
 * The edit form will give me the options to reset my edits or save my changes. 

## Reviewing Profile, Boards, and Unorganized pins
 * In my profile page, I can review my profile picture, username, follower and following on the top third of the page. All my boards and a default “All Pins” board are displayed in the middle section of the page; I can also review all my unorganized pins on the lower half of the page.
	* The “All Pins” board collects all the pins I have saved.

## Boards and Pins

### Create Boards
* As a logged in user, I would like to be able to create boards in my profile page via a “+” button, this button is a drop list.

### Edit and Delete Boards
 * When I hover over each board, a clickable pen icon shows up. It will redirect me to the board editing modal via clicking. 
	* In the editing modal, I can edit and delete the selected board.

### Create Pins
* As a logged in user, I would like to be able to create pins on every page via a “+” button on the bottom right, this button will be displayed on every page; I would also like to be able to create pins in my profile page, via the “+” button, which is a drop down list.

### View Pins
* In my profile page, where all my boards are displayed, when I click on a board, it will redirect me to a page that displays all pins I stored in this board.

### Add Pins
*

### Edit and Delete Pins
* When I hover over each pin, including the unorganized pin displayed on the profile page, a clickable pen icon shows up which will redirect me to the pin editing modal. In this modal, I can move the pin to a different board, or create a new board and move the pin to the newly created board. I can also delete the pin in this editing modal.

## Follows
### Following another user
	* As a logged in user, I want to be able to follow another user from by clicking a follow button on their profile page.

	### See users that are following you
		* As a logged in user, my profile page displays the number of people I follow and the number of followers I have. I should be able to click on both followers and following users buttons to see who is following me and who I am following

	### Unfollow user
		* On another users profile page, I can click an unfollow button to unfollow that user

##Discover feed on home page
	### See feed on home page
		* when I log in, I will be taken to the home page with shows my discovery feed. The discovery feed has pins from categories that I might be interested in, popular pins, and recent pins

	### Ability to click on pins and users
		* In my discovery feed, I can click on pins to view the pen, I can click on user names, to view that users profile.


## Bonus: Notifications
	### Pin like notifications
		* On my profile page, I will be notified if another user likes one of my pins. A number with the amount of notifications will appear next to a bell notification button
	
	### Comment notifications
		* On my profile page, I will be notified if another user comments on one of my pins. A number with the amount of notifications will appear next to a bell notification button

	### Comment likes notification
		* On my profile page I will be notified if another user likes one of my comments. A number with the amount of notifications will appear next to a bell notification button


## Bonus private boards 
	### Make a board private
* When I create or edit a board, there will be a check box option to make the board private. If the board is private, only I will be able to see it.


##Bonus likes
	### Like pins or comments
		* when I view a pin or comment, I can like it by clicking the heart button


