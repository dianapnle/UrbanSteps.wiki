# User Authentication

# Sign Up:

As a new user, I want to be able to create an account so that I can access the communication features.

Acceptance Criteria:

* When logged out, I should see a "Log In" button in the navigation bar.
* Upon clicking the "Log In" button, I should be directed to a Log In form.
* At the bottom of the form, there should be a hyperlink labeled "Register" if I have no account.
* Upon clicking the "Register" hypertext, I should be directed to a "Create an account" form.
* The page should include a field asking for an email.
* The email validation should check for the "@" symbol and a domain.
* There should be an error message under the field if the email does not pass validation or if there is none given.
* The rest of the form should ask for a username and password.
* All fields are required for successful signup.
* There should be error messages for each field if they do not pass validations.
* If there are any validations, the "Sign Up" button should be disabled.
* Upon successful signup, I should be logged in and redirected to the dashboard or home page.

# Log in:

As a registered user, I want to be able to log in to my account securely to view all studios and their classes.

Acceptance Criteria:
  
* Upon clicking the "Log In" button, I should be directed to a Log In form.
* The page should include a field asking for a username or email to log in as well as a field asking for a password.
* The form should include a "Demo User" button. Upon clicking this button, the user should be logged in to a "demo" account.
* I should be able to use either my username or email alongside my password to log in.
* If the email or username entered does not exist in the database, or the password is entered incorrectly, there should be error text that says "Email/Username and/or password credentials are invalid".
* If email/username or password does not pass validations, the error messages should appear below each incorrect field after user attempts to log in.
* After a successful login, I should be redirected dashboard or home page.

# Log out:

As a registered user, I want to be able to log out of my account securely to ensure security of my information.

Acceptance Criteria:
* The user profile should have a "User Settings" button where I am redirected to my account settings.
* The settings page should have my email, username, and a "Log Out" button.
* After logging out, I should be redirected to the landing page.

# Home Page

As a logged in user, I should have a home page that gives me an overview of all the studios, my username alongside the "User Settings" button, and any direct messages.

Acceptance Criteria:
* I should see a list of studios.
* Each studio should have the on image and upon hovering over I should see the server name.
* I should be able to create a new studio from this section.
* I should see a list of studios no matter which link I click on this website.

# Studio:
## Create:
As a user, I want to create a new studio and have it added to the list of studios.

Acceptance Criteria:

* There should be a 'Create Studio' button on the home page if the user logged in has NOT already made a studio.
* Clicking the 'Create Studio' button should open a form that asks for the studio name and a studio icon.
* A user should not be able to submit an empty form when creating a studio.
* If the studio input field is empty then the 'Create' button should be disabled.
* After creation, I should be redirected to the new studio's overview page.
* After creation, the studio should now be visible in the studios list in a drop down menu in the dashboard and homepage.

## Read:
As a user, I want to view my studio and its associated classes, instructors, and styles.

Acceptance Criteria:
* On the studio's overview, there should be a header with the studio icon and studio name.
* The main content section should show the studio description, list of classes with instructors and dance styles.
* There should be buttons labeled "Edit Studio" and "Delete Studio" on the studios overview if you are the owner in the top of the page.
* On top of the page, I should be able to see a drop-down menu with list of all studios on the website.
* There should be a button labeled 'Add Class' on the studio overview page that allows the user to add a new class to that studio.

## Update:
As the owner of a studio, I want the ability to update studio details, such as the studio name and icon.

Acceptance Criteria:

* As the owner of a server, I should be able to click the ‘Edit’ button at the top of the page.
* There should be a modal that pops up with a title of ‘Update Studio’.
* There should be input fields for the studio name, description, and studio icon with the current studio data prepopulating the form.
* The name, description, and icon fields should be required.
* There should be red error messages for each input if they do not pass validation.
* When changes are saved, the updated details should be reflected in the studio overview automatically.

## Delete:
As the owner of a studio, I want to be able to delete that studio.

Acceptance Criteria:

* As the owner of a studio, I should be able to click the ‘Delete’ button at the top of the page in the overview.
* A modal should pop up with the title 'Confirm Delete'.
* There should be a warning that all associated classes will be deleted.
* There should be 'Cancel' and 'Delete' buttons.
* Confirming the deletion should permanently remove the list of studios.
* Upon successful deletion, I should be redirected to the home page with list of studios.
* Since each user is only able to own one studio, the "Create Studio" should be present and not present if user already is an owner of a studio.


# Classes:

## Create:
As the owner of the studio, I want to create a new class.

Acceptance Criteria:

* On the studio overview, there should be an "Create Class" button.
* Clicking the "Create Class" button should open a form that asks for the Class's dance style(drop down menu), description, price, dance style(drop down menu), and instructor(drop down menu).
* A user should not be able to submit an empty form when creating a class.
* There should be red error messages for each input if they do not pass validations.
* After creation, the class should be visible in the class list on the studio overview.

## Read:
As a user, I want to view all classes at a studio.

Acceptance Criteria:

* From the studio overview, I should see a list of all classes within that studio.
* Clicking on any class should open the class and show details of the class.

## Update:
As the owner of a channel, I want the ability to update class details, such as the class's name, style, description, price, and instructor.

Acceptance Criteria:

* As the owner of a class, I should be able to click an 'Edit Class' button next to the class name.
* Upon clicking the 'Edit' button, a modal should open with a title of ‘Update Class’.
* There should be an input for the class name with the current class name, description, style, price, and instructor prepopulating the form.
* These fields should all be required.
* There should be red error messages if the input does not pass validation.
* When changes are saved, the updated information should be reflected in the list of classes.

## Delete:
As the owner of a channel, I want to be able to delete a class that is no longer provided.

Acceptance Criteria:

* As the owner of a class, I should be able to click a ‘Delete’ button next to the class name.
* Upon clicking the 'Delete' button, a modal should pop up with the title 'Confirm Delete'.
* There should be a warning that all associated information will be deleted.
* There should be 'Cancel' and 'Delete' buttons.
* Confirming the deletion should permanently remove the class and its associated data.
* Upon successful deletion, I should be redirected to the studio overview if it exists.

# Instructor:

## Create:
As a user, I want to create an "instructor" for a dance class.

Acceptance Criteria:

* There should be a list of users on the website.
* I should be able to assign a user as an instructor for a class.
* Choosing an instructor should take remove that user from the list of users that can be assigned.
* I should not be able to send an empty message.
* The sent message should appear in the message list.

## Read:
As a user, I want to view messages in a channel.

Acceptance Criteria:

* The message list should display messages in chronological order.
* Each message should show the sender's username, timestamp and message content.

## Update:
As the owner of a message, I want to be able to edit my messages.

Acceptance Criteria:

* Upon hovering over my own message, I should see an "Edit" button.
* Clicking the "Edit" button should make the message editable.
* The edited message should show a "Save" button to confirm the changes.
* The edited message should show an "(edited)" label next to the timestamp.

## Delete:
As the owner of a message, I want to be able to delete my messages.

Acceptance Criteria:

* Upon hovering over my own message, I should see a "Delete" button.
* Clicking the "Delete" button should prompt a confirmation modal.
* Confirming the deletion should remove the message from the message list.

# Reactions:

## Create:
As a user, I want to add reactions to messages to express my emotions or responses quickly.

Acceptance Criteria:

* There should be an "Add Reaction" button/icon next to each message.
* Clicking the "Add Reaction" button/icon should open a list of available emojis.
* I should be able to select an emoji to react to the message.
* The selected reaction should appear below the message, along with a count.
* The count for a reaction should increase by one per user if multiple users add the same reaction.

## Read:
As a user, I want to view reactions to messages to see how others have responded.

Acceptance Criteria:

* Reactions should be displayed below each message.
* Each reaction should display the emoji and the count of users who have reacted with that emoji.
* Hovering over a reaction should display a tooltip with the usernames of users who added that reaction.

## Delete:
As a user, I want to be able to delete my reaction.

Acceptance Criteria:

* The user should be able to remove the reaction.
* If I click on a reaction I have added to a message, it should decrease the count of that reaction.
* If the count of the reaction will decrease to zero upon deletion, it should also remove the reaction emoji from the message.