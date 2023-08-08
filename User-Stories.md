# User Stories

## Sign up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form and redirect me to my user profile page (`/profile`).
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

## Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the log-in form and redirect me to my user profile page (`/profile`).
  * When I enter invalid data on the log-in form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

## Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

## Log Out

* As a logged-in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to the `/home` page.
      * So that I can easily log out to keep my information secure.

## User Profile

* As a logged-in user, I want to be able to view and edit my user profile information.
  * When I'm on the `/profile` page:
    * I can view my current username, email, and profile picture.
    * I can edit my username, email, and profile picture using a clearly laid out form.
  * When I update my profile information:
    * I would like the website to inform me if my changes were successful.
    * I would like my profile to display the updated information after successful changes.
    * If unsuccessful, I would like the website to inform me of failed validations without deleting my input data.

## Skills

* As a logged-in user, I can browse  for skills listed on the platform.
* As a logged-in user, I can create new skill listings for the skills I offer, including a name, description, and price.
* As a logged-in user, I can update my existing skill listings.
* As a logged-in user, I can delete skill listings I no longer want to offer.

## Service Requests

* As a logged-in user, I can view service requests posted by others, specifying the skills they need.
* As a logged-in user, I can create new service requests, detailing the required skill, description, and budget.
* As a logged-in user, I can update and manage my own service requests.
* As a logged-in user, I can accept or decline service requests from other users.
* As a logged-in user, I can delete a request if it is no longer needed

## Reviews and Ratings

* As a logged-in user, I can view reviews and ratings for other users based on past transactions.
* As a logged-in user, I can leave reviews and ratings for other users after completing a service request.
* As a logged-in user, I can view the reviews I have received and the ones I have given.
