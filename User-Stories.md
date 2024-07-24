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

As a registered user, I want to be able to log in to my account securely to access my the servers I am a member of.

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

As a logged in user, I should have a home page that gives me an overview of all the servers I am a part of, my username alongside the "User Settings" button, and any direct messages.

Acceptance Criteria:
* I should see a list of servers I have joined on the left.
* Each server should have the on image and upon hovering over I should see the server name.
* I should be able to create or join a new server from this section.
* I should see a list of channels within each server.

# Server:
## Create:
As a user, I want to create a new server so that I can organize my channels and invite members.

Acceptance Criteria:

* There should be a 'Create Server' button on the home page.
* Clicking the 'Create Server' button should open a form that asks for the server name and optionally, a server icon.
* A user should not be able to submit an empty form when creating a server.
* If the server input field is empty then the 'Create' button should be disabled.
* After creation, I should be redirected to the new server's overview page with a welcome message.
* After creation, the server should now be visible in the server list on the user's dashboard.

## Read:
As a user, I want to view all my servers and their associated channels.

Acceptance Criteria:
* On the server overview, there should be a header with the server icon and server name.
* On top of the page, I should be able to see a drop-down menu labeled with the sever name.
* The drop-down menu should have buttons labeled 'Create channel', 'Edit' and 'Delete'.
* The main content section should show the server description and a list of channels.
* There should be a button labeled 'Add Channel' on the server details page that allows the user to add a new channel to that server.

## Update:
As the owner of a server, I want the ability to update server details, such as the server name and icon.

Acceptance Criteria:

* As the owner of a server, I should be able to click the ‘Edit’ button from the drop-down.
* There should be a modal with a title of ‘Update Server’.
* There should be input fields for the server name and server icon with the current server data prepopulating the form.
* The name and icon fields should be required.
* There should be red error messages for each input if they do not pass validation.
* When changes are saved, the updated details should be reflected in the server overview.

## Delete:
As the owner of a server, I want to be able to delete a server that is no longer needed.

Acceptance Criteria:

* As the owner of a server, I should be able to click the ‘Delete’ button from the drop-down.
* A modal should pop up with the title 'Confirm Delete'.
* There should be a warning that all associated channels will be deleted.
* There should be 'Cancel' and 'Delete' buttons.
* Confirming the deletion should permanently remove the server and its associated channels.
* Upon successful deletion, I should be redirected to the home page.


# Channel:

## Create:
As a server member, I want to create a new channel within a server.

Acceptance Criteria:

* On the server overview, there should be an "Add Channel" button.
* Clicking the "Add Channel" button should open a form that asks for the channel name.
* A user should not be able to submit an empty form when creating a channel.
* There should be red error messages for each input if they do not pass validations.
* After creation, the channel should be visible in the channel list on the server overview.

## Read:
As a user, I want to view all channels within a server.

Acceptance Criteria:

* From the server overview, I should see a list of all channels within that server.
* Clicking on any channel should open the channel and show the message history.

## Update:
As the owner of a channel, I want the ability to update channel details, such as the channel name.

Acceptance Criteria:

* As the owner of a channel, I should be able to click an 'Edit' button next to the channel name.
* Upon clicking the 'Edit' button, a modal should open with a title of ‘Update Channel’.
* There should be an input for the channel name with the current channel name prepopulating the form.
* The name should be required.
* There should be red error messages if the input does not pass validation.
* When changes are saved, the updated name should be reflected in the channel list.

## Delete:
As the owner of a channel, I want to be able to delete a channel that is no longer needed.

Acceptance Criteria:

* As the owner of a channel, I should be able to click a ‘Delete’ button next to the channel name.
* Upon clicking the 'Delete' button, a modal should pop up with the title 'Confirm Delete'.
* There should be a warning that all associated messages will be deleted.
* There should be 'Cancel' and 'Delete' buttons.
* Confirming the deletion should permanently remove the channel and its associated messages.
* Upon successful deletion, I should be redirected to the server default channel if it exists.

# Messages:

## Create:
As a user, I want to send messages in a channel to communicate with other members.

Acceptance Criteria:

* There should be a message input field at the bottom of the channel view.
* I should be able to type a message in the input field.
* Pressing 'Enter' should send the message.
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