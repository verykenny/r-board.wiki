# User Stories
## User Auth
* As an unregistered user, I want to be able to sign up for the website via a signup form so that I can view my household whiteboard.
    - [ ] A link/button appears on the splash page for signup.
    - [ ] When clicking the link/button, a sign-up form is rendered.
    - [ ] User is able to enter a desired username, their email, and a password.
    - [ ] If, after clicking a confirmation button, the data the user provided is successfully validated, the user is redirected to their new home page.
    - [ ] When refreshing the page, or traveling to other pages, the user stays logged in.

* As a user, I want to be able to log in via a login form so I can add a sticky note to my household whiteboard.
    - [ ] A form appears on the splash page for login
    - [ ] User is able to enter their username and password
    - [ ] If, after clicking a confirmation button, the data the user provided is successfully validated, the user is redirected to their home page.
    - [ ] When refreshing the page, or traveling to other pages, the user stays logged in.

* As a user, I want an easy to find button that will allow me to sign in as a demo user so I can quickly see what the app does.
    - [ ] A link/button appears on the splash page for demo login.
    - [ ] When clicking the link/button, the user is redirected to the demo user home page.
    - [ ] When refreshing the page, or traveling to other pages, the user stays logged in.

* As a logged in user, I want an easy to find button that will allow me to log out so that nobody else can use my account on this machine.
    - [ ] A link/button appears on the fly-out menu on the home page for log out.
    - [ ] When clicking this link/button, the session ends and the user is logged out.
    - [ ] When refreshing the page, or traveling to other pages, the user stays logged out.


## Whiteboards
* As a logged in user, I want to be able to create a new whiteboard so I can keep track of reminders.
    - [ ] A link/button appears on the fly-out menu on the home page to create a new whiteboard
    - [ ] When clicking the link/button, a new link for the whiteboard named 'Home' is added to their list of whiteboards on the fly-out menu
    - [ ] This link is clickable and will render a view of a new whiteboard with default setup

* As a logged in user, I want to be able to update the name of my whiteboard so I can easily keep track of what is on it.
    - [ ] A link/button appears next to the name of my whiteboard on the fly-out menu on the home page
    - [ ] When clicking the link/button, the name of the whiteboard will become editable
    - [ ] If, after editing the name and hitting enter or clicking away from the edit space, the data is validated, the name of the whiteboard is updated on the fly-out menu on the home page
    - [ ] After refreshing the page, the name of the whiteboard remains updated

* As a logged in user, I want to be able to update the background of my whiteboard so I can make it more representative of what I'm using it for.
    - [ ] A link/button appears next to the name of my whiteboard on the fly-out menu on the home page
    - [ ] When clicking the link/button, an additional flyout-menu will appear with options for backgrounds
    - [ ] After selecting an option and pressing the submit button, the additional fly-out menu will disappear and the background of the whiteboard will update
    - [ ] After refreshing the page, the background of the whiteboard remains updated

* As a logged in user, I want to be able to delete my whiteboard when I don't need it anymore.
    - [ ] A link/button appears next to the name of my whiteboard on the fly-out menu on the home page
    - [ ] When clicking the link/button, a confirmation button will appear
    - [ ] After confirming, the name of the whiteboard will be removed from the list of names of whiteboards on the fly-out menu.

## Add/Join Whiteboard
* As a logged in user, I want to be able to search for my family and add them to my whiteboard so they can see notes I make for us.
    - [ ] A link/button appears next to the name of my whiteboard on the fly-out menu on the home page
    - [ ] When clicking the link/button, an additional flyout-menu will appear with a search bar
    - [ ] After searching by either username or email address, selecting a user, and pressing submit, the name of the whiteboard is added to the list of names of white boards on the fly-out menu of the selected user.
    - [ ] When the selected user logs in, they will see the newly added whiteboard on the list of whiteboard names

* As a logged in user, I want to be able to request access to a whiteboard so that I can add notes for my family members to see.
    - [ ] A link/button appears on the fly-out menu on the home page
    - [ ] When clicking the link/button, an additional flyout-menu will appear with a search bar
    - [ ] After searching by either username or email address, selecting a user, and pressing submit, the additional fly-out menu re-renders with a list of whiteboards owned by the user.
    - [ ] After selecting a whiteboard and pressing submit, the user's name is added to the list of requests of owners of the whiteboard.
    - [  When an owner of the whiteboard logs in, they will see the newly added name on the list of requests


* As a logged in user, I want to be able to see requests for access to my whiteboard so that I can approve/deny access for the right people.
    - [ ] A link/button appears on the fly-out menu on the home page
    - [ ] When clicking the link/button, an additional flyout-menu will appear with a list of requests for access to my whiteboards
    - [ ] Each request will have the option to approve or deny the request
    - [ ] After either approving or denying the request, the request will disappear
    - [ ] If the request is approved, the user whose information was on the request will see the name of the board from the request on their list of whiteboards
    - [ ] If the request is denied, the user whose information was on the request will see no changes.

* As a logged in user, I want to be able to see users who can access my whiteboard so that I can deny access for old roommates.
    - [ ] A link/button appears on the fly-out menu next to the name of the whiteboard on the home page
    - [ ] When clicking the link/button, an additional flyout-menu will appear with a list of users with access to that whiteboard
    - [ ] Each user will have the option to remove them
    - [ ] After clicking the button to remove them, a confirmation button will appear.
    - [ ] After confirming, the user will disappear
    - [ ] The user who was removed will no longer see the name of the board on their list of whiteboards
    - [ ] If a user does not own the whiteboard, they will not see the option to remove access

* As a logged in user, I want to be able to leave a whiteboard so that I no longer see it on my list of whiteboards.
    - [ ] A link/button appears on the fly-out menu next to the name of the whiteboard on the home page
    - [ ] When clicking the link/button, a confirmation button will appear.the name of the whiteboard will disappear from the list of whiteboards on the fly-out menu
    - [ ] After confirming, the name of the whiteboard will disappear from the list of whiteboards on the fly-out menu
    - [ ] If the user owns the whiteboard, they will not see the option to leave it, only to delete it.


## Whiteboard Item: Sticky Note
* As a logged in user, I want to be able to create a sticky note for my whiteboard so that we can keep track of the babysitter's number.
    - [ ] A link/button appears on the fly-out menu on the home page
    - [ ] When clicking the link/button, an additional flyout-menu will appear with a link/button to add a sticky note
    - [ ] When clicking the link/button, all the fly-out menus will disappear and a sticky note will appear in the middle of the whiteboard.
    - [ ] After refreshing the page, the sticky note stays where it was.

* As a logged in user, I want to be able to move my sticky note around the whiteboard so that I can re-organize my whiteboard space.
    - [ ] When clicking and dragging the sticky note, it will stay where it is placed on the whiteboard.
    - [ ] After refreshing the page, the sticky note will still be where it was placed.

* As a logged in user, I want to be able to update my sticky note so that I can add relevant information.
    - [ ] A link/button appears on the sticky note when the mouse hovers over it
    - [ ] When clicking the link/button, the text of the sticky note becomes editable
    - [ ] After pressing enter or clicking away, the text of the sticky note is updated
    - [ ] After refreshing the page, the sticky note's text will still be updated.

* As a logged in user, I want to be able to delete my sticky note when we don't need it anymore.
    - [ ] A link/button appears on the sticky note when the mouse hovers over it
    - [ ] When clicking the link/button, a confirmation button will appear
    - [ ] After confirming, the sticky note will disappear
    - [ ] After refreshing, the sticky note will still be gone

## Whiteboard Item: To-Do List
* As a logged in user, I want to be able to create a to-do list for my whiteboard so that we can keep track today's household chores.
    - [ ] A link/button appears on the fly-out menu on the home page
    - [ ] When clicking the link/button, an additional flyout-menu will appear with a link/button to add a todo list
    - [ ] When clicking the link/button, all the fly-out menus will disappear and an empty todo list will appear in the middle of the whiteboard.
    - [ ] After refreshing the page, the todo list stays where it was.


* As a logged in user, I want to be able to move my to-do list around the whiteboard so that I can re-organize my whiteboard space.
    - [ ] When clicking and dragging the todo list, it will stay where it is placed on the whiteboard.
    - [ ] After refreshing the page, the todo list will still be where it was placed.


* As a logged in user, I want to be able to add an item to my to-do list so that we can keep track of another shopping item.
    - [ ] A link/button appears on the todo list when the mouse hovers over it
    - [ ] When clicking the link/button, a new line appears at the bottom of the todo list and the space for it becomes editable
    - [ ] After pressing enter or clicking away, the text of the todo item is updated
    - [ ] After refreshing the page, the todo list will still be updated.


* As a logged in user, I want to be able to update my to-do list when I complete an item.
    - [ ] A checkbox appears on the todo list next to each todo item
    - [ ] When clicking the checkbox, the box is toggled between checked and unchecked
    - [ ] After refreshing the page, the todo item's checkbox will still be updated.

* As a logged in user, I want to be able to delete my to-do list when we don't need it anymore.
    - [ ] A link/button appears on the todo list when the mouse hovers over it
    - [ ] When clicking the link/button, a confirmation button will appear
    - [ ] After confirming, the todo list will disappear
    - [ ] After refreshing, the todo list will still be gone