# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/` page:
    * I would like to be able to enter my email, username, and password to create an account.
    * I would like the website to log me in upon successful signup.
      * So that I can seamlessly access my feed
  * When I enter invalid data on the sign-up form:
    * I would like the website to let me know about failed validations so that I can correct them and try again.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/` page and not logged in:
    * I would like to be able to enter my email and password
    * I would like the website to log me in upon successful validation.
      * So that I can access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to let me know about failed validations so that I can correct them and try again

### Demo User

* As an unregistered and unauthorized user, I would like to test the site easily with a demo user button on the landing page
  * When I'm on '/':
    * I can click on a Demo User button to log me in and allow me access to the website
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account securely at the click of a button.

## Quacks

### Create quacks

* As a logged in user, I want to be able to post new quacks.
  * When I'm on the `/home` page:
    * I can write and submit a new quack.
      * So that I can share cute pictures of waterfowl

### Viewing quacks

* As a logged in user, I want to be able to view a selection of the most recent quacks.
  * When I'm on the `/home` page:
    * I can view the most recently posted quacks .
      * So that I can see and interact with pictures of waterfowl.

* As a logged in user, I want to be able to view a specific quack and its associated comments.
  * When I'm on the `/username/quack/:quackid` page:
    * I can view the content of the quack, as well as the associated replies.
      * So that I can see and interact with talk about waterfowl and share my own thoughts/pictures.

### Updating quacks

* As a logged in user, I want to be able to edit my quacks by clicking an edit button associated with the quack.
  * When I'm on the `/:myusername` or `/myusername/quacks/:id` pages
    * I can click an ellipsis modal to access an edit button to make permanent changes to quacks I have posted.
      * So that I can fix any errors or update important information

### Deleting quacks

* As a logged in user, I want to be able to delete my quacks by clicking a delete button associated it
  * When I'm on the `/:myusername` or `/:myusername/quacks/:id` pages:
    * I can click an ellipsis to drop down a modal and click a delete button to permanently delete a quack I have posted.
      * So that if I post something other than a duck or a duck fact I can delete it