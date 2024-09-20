# User Authentication

# Sign Up:

As a new user, I want to be able to create an account so that I can access all the features. When not logged in, studios and classes can still be viewed.

Acceptance Criteria:

* When logged out, I should see a "Log In" button in the navigation bar.
* Upon clicking the "Log In" button, a login modal should pop up.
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

As a registered user, I want to be able to log in to my account securely to view all studios.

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
* When logged in, the user drop down should have first name, email, and "manage studios" hyperlink.
* User can mark themselves as a potential instructor when signing up. Doing so will add them to a list of available instructors for all studios on the website.
* The settings page should have my email, username, and a "Log Out" button.
* After logging out, I should be redirected to the landing page.

# Home Page - List of Studios

# Studio:
## Create:
As a user, I want to create a new studio and have it added to the list of studios.

Acceptance Criteria:

* I should see a list of studios.
* I should be able to filter studios that have classes with a specific dance style.
* Each studio should have  a logo image and upon hovering over I should see the studio name.
* There should be a 'Create Studio' button on the home page if the user logged in has NOT already made a studio.
* Clicking the 'Create Studio' button should open a form that asks for the studio name and a studio icon and picture.
* A user should not be able to submit an empty form when creating a studio.
* If the studio input field is empty then the 'Create' button should be disabled.
* After creation, I should be redirected to the new studio's overview page.
* After creation, the studio should now be visible in the studios list in the homepage.

## Read:
As a user, I want to view my studio and its details including associated reviews, classes, and instructors.

Acceptance Criteria:
* On the studio's overview, there should be a header with the studio icon and studio name.
* The main content section should show the studio description, list of classes with instructors and dance styles.
* There should be buttons labeled "Edit Studio" and "Delete Studio" on the studios overview if you are the owner in the top of the page.
* There should be a button labeled 'Add Class' on the studio overview page that allows the studio owner to add a new class to that studio.

## Update:
As the owner of a studio, I want the ability to update studio details, such as the studio name, description, picture, icon.

Acceptance Criteria:

* As the owner of a studio, I should be able to click the ‘Edit’ button at the top of the page in the studio detail page.
* There should be a modal that pops up with a title of ‘Update Studio’.
* There should be input fields for the studio name, description, icon, and picture with the current studio data prepopulating the form.
* The name, description, icon, and picture should be required.
* There should be red error messages for each input if they do not pass validation.
* When changes are saved, the updated details should be reflected in the studio overview automatically.

## Delete:
As the owner of a studio, I want to be able to delete that studio.

Acceptance Criteria:

* As the owner of a studio, I should be able to click the ‘Delete’ button at the top of the page in the studio detail page.
* A modal should pop up with the title 'Confirm Delete'.
* There should be a warning that all associated classes will be deleted.
* There should be 'Cancel' and 'Delete' buttons.
* Confirming the deletion should permanently remove the list of studios.
* Upon successful deletion, I should be redirected to the home page with list of studios.


# Classes:

## Create:
As the owner of the studio, I want to create a new class.

Acceptance Criteria:

* On the studio overview, there should be a "Edit Instructors/Classes" button.
* Clicking the "Edit Instructors/Classes" button should redirect to managing instructors and classes page. On this page, there should be a "Add Class" button. Upon clicking that, a modal should open and ask for a class's name, description, price, dance style(drop down menu), and instructor(drop down menu).
* A user should not be able to submit an empty form when creating a class.
* There should be red error messages for each input if they do not pass validations.
* After creation, the modal should close and the class should be added automatically in the class list on the studio overview.

## Read:
As a user, I want to view all classes at a studio.

Acceptance Criteria:

* From the studio overview, I should see a list of all classes within that studio.
* Clicking on any class should open the class and show details of the class.

## Update:
As the owner of a channel, I want the ability to update class details, such as the class's name, style, description, price, and instructor.

Acceptance Criteria:

* As the owner of the studio, I should be able to click an 'Edit Class' button next to the class name.
* Upon clicking the 'Edit' button, a modal should open with a title of ‘Modify Class’.
* There should be an input for the class name with the current class name, description, style, price, and instructor prepopulating the form.
* These fields should all be required.
* There should be red error messages if the input does not pass validation.
* When changes are saved, the updated information should be reflected in the list of classes automatically.

## Delete:
As the owner of a class, I want to be able to delete a class.

Acceptance Criteria:

* As the owner of a class, I should be able to click a ‘Delete’ button next to the class name.
* Upon clicking the 'Delete' button, a modal should pop up with the title 'Confirm Delete'.
* There should be a warning that all associated information will be deleted.
* There should be 'Yes (Delete)' and 'No (Keep)' buttons.
* Confirming the deletion should permanently remove the class and its associated data.
* Upon successful deletion, I should see the class removed on the studio detail manage page.

# Instructor:

## Create:
As a user, I want to have a list of instructors in the studio detail page.

Acceptance Criteria:

* There should be a list of instructors in the studio detail page.
* There is a button after list of instructors labeled "Create instructor".
* Upon clicking this button, a modal pops open with a form to create a new instructor.
* One of the fields will have a dropdown of users that have indicated they were an instructor and choosing one will prepopulate the form.
* Form includes a profile pic (optional).
* Error validations should show if any fields are empty.

## Read:
As a user or studio owner, I would like to be able view all instructors in the studio detail page.

Acceptance Criteria:

* Each instructor should have the profile pic displayed with name.

## Update:
As the studio owner, I want to be able to edit the details of the instructor.

Acceptance Criteria:

* Upon clicking on one of the instructors in the instructor list on the studio detail page, it redirects to a link that has details of the instructor.
* There should be a "Edit" button on the top of the page.
* Upon clicking, a modal pops up with current data prepopulated in the fields.
* After submitting, I should be redirected to the details of the instructor with details updated.

## Delete:
As studio owner, I want to be able to delete an instructor from my list of instructors.

Acceptance Criteria:

* Upon clicking on one of the instructors in the instructor list on the studio detail page, it redirects to a link that has details of the instructor.
* There should be a "Delete" button on the top of the page.
* Clicking the "Delete" button should prompt a confirmation modal.
* Confirming the deletion should remove the instructor and be redirected to the studio detail page with instructors list updated.

# Class Events:

## Create:
As a studio owner, I want to see a list of all dates and times of a particular class when I click on a class.

Acceptance Criteria:

* When I click on a class, I should see all current dates and times of this particular class.
* Clicking the "Add Class Event" button should open a form with input fields for price, start time, and end time.
* This button only appears for studio owner.
* Upon submitting the form, I should see this new class event added to the list of class events.

## Read:
As a user, I want to see list of all class events of this particular class.

Acceptance Criteria:

* Dates and times should be listed for upcoming class events.

## Update:

As a studio owner, I want to be able to update the class event's details.

Acceptance Criteria:

* There should be a "Edit" button next to each class event listed.
* Upon clicking, a modal pops up with current data prepopulated in the fields.
* After submitting, I should see the updated details in the list of class details page.

## Delete:
As a studio owner, I want to be able to delete a class event.

Acceptance Criteria:

* There should be a "Delete" button next to each class event listed.
* As the studio owner, I should be able to click a ‘Delete’ button next to the class event.
* Upon clicking the 'Delete' button, a modal should pop up with the title 'Confirm Delete'.
* There should be a warning that all associated information will be deleted.
* There should be 'Cancel' and 'Delete' buttons.
* Confirming the deletion should permanently remove the class event.
* Upon successful deletion, I should see the class event removed from the class details page.