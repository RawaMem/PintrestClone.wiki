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
* As a logged-in user, I want to log out via an easy-to-find log-out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying recent popular games.
      * So that I can easily log out to keep my information secure.


# Profile
* As a logged-in user, I would like to have access to my profile page via my profile icon, located at the top right corner of the navbar. The navbar is displayed on every page.

## Edit
* I can edit my profile via a pen icon on my profile page, when I click on this pen icon, I’m redirected to an editing form where I can edit my profile. 
* The edit form will give me the options to reset my edits or save my changes. 

## Reviewing Profile, Boards, and Unorganized pins
* On my profile page, I can review my profile picture, username, follower and following on the top third of the page. All my boards and a default “All Pins” board are displayed in the middle section of the page; I can also review all my unorganized pins on the lower half of the page.
> The “All Pins” board collects all the pins I have saved.

# Boards and Pins

## Create Boards
* As a logged-in user, I would like to be able to create boards on my profile page via a “+” button, this button is a drop list.

## Edit and Delete Boards
* When I hover over each board, a clickable pen icon shows up. It will redirect me to the board editing modal via clicking. 
> In the editing modal, I can edit and delete the selected board.

## Create Pins
* As a logged in user, I would like to be able to create pins on every page via a “+” button on the bottom right, this button will be displayed on every page; I would also like to be able to create pins in my profile page, via the “+” button, which is a drop-down list.

## View Pins
* In my profile page, where all my boards are displayed, when I click on a board, it will redirect me to a page that displays all pins I stored on this board.

## Add Pins
* Add Pins to “unorganized pin”: As a logged-in user, when I see a pin that I like, I would like to be able to click the save button(displays when I hover over the pin) and add the pin to my unorganized pins section in my profile. 

* Add Pins to boards: As a logged-in user, when I hover over a pin, a “Profile” button will be displayed, when I click on it, a modal pops up, I can save the pin to an existing board or create a new board then add the pin to it.

## Edit and Delete Pins
* When I hover over each pin, including the unorganized pin displayed on the profile page, a clickable pen icon shows up which will redirect me to the pin editing modal. In this modal, I can move the pin to a different board, or create a new board and move the pin to the newly created board. I can also delete the pin in this editing modal.

# Comments
## Reading Comments
* As a logged-in user, I want to be able to see comments on the pins.
* When I'm on the users/:user_id/pins/:pin_id/comments:
* I can see the 10 recent comments on the specific pin and see the likes associated with each pin

## Create Comments
* As a logged-in user, I want to be able to post new comments.
* When I'm on the users/:user_id/pins/:pin_id/comments:
* I can write and submit a new comment.
> so that I can share my idea and thoughts with the owner of the pin

## Updating Comments
* When I'm on the users/:user_id/pins/:pin_id/comments:
* I can edit and submit a newly edited comment using the pen button when hovered over the   comment
* I would be able to edit my comment and correct any spelling errors I have on a specific comment on the pin

## Delete Comments
* As a logged-in user, I want to be able to delete my comments by clicking a pen button associated with the comment.
> When I'm on the users/:user_id/pins/:pin_id/comments:
> I can delete a comment I have created
> I would be able to delete the previous comments I have created.

## Like Comments
* When I'm on the users/:user_id/pins/:pin_id/comments:
> I can like other people’s comments
> I would be able to like either my own comment or any comment.

# Follows

## Review/Follow back/ Unfollow followers and followings
* As a logged-in user, I would like to see how many people I’m following and the number of followers I have on my profile page. I would also like to be able to check all my followers by clicking on “Follower link”, the link will redirect me to the followers modal, in which, I can review my followers, can also follow my followers back. When I click on the “following link”, the link will redirect me to the following modal, in which I can review all the people that I’m currently following, I can also unfollow people.

## Following another user
* As a logged-in user, I want to be able to follow another user by clicking a follow button on their profile page.

## Unfollow user
* On another users profile page, I can click an unfollow button to unfollow that user

# Discover feed on home page
## See feed on home page
* when I log in, I will be taken to the home page with shows my discovery feed. The discovery feed has pins from categories that I might be interested in, popular pins, and recent pins

# Ability to click on pins and users
* In my discovery feed, I can click on pins to view the pen, I can click on user names, to view that user's profile.

# Bonus: Notifications
## Pin like notifications
* On my profile page, I will be notified if another user likes one of my pins. A number with the amount of notifications will appear next to a bell notification button
	
## Comment notifications
* On my profile page, I will be notified if another user comments on one of my pins. A number with the amount of notifications will appear next to a bell notification button

## Comment likes notification
* On my profile page I will be notified if another user likes one of my comments. A number with the number of notifications will appear next to a bell notification button

## Private boards 
### Make a board private
* When I create or edit abroad, there will be a check box option to make the board private. If the board is private, only I will be able to see it.

##  Likes
### Like pins or comments
* when I view a pin or comment, I can like it by clicking the heart button



  

