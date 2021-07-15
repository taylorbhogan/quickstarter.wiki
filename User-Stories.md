# Users

## Sign Up

As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.

When I'm on the /signup page:
* I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
* I would like the website to log me in upon successful completion of the sign-up form so that I can seamlessly access the site's functionality

When I enter invalid data on the sign-up form:
* I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password) so that I can try again without needing to refill forms I entered valid data into.

## Log in
As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.

When I'm on the /login page:
* I would like to be able to enter my email and password on a clearly laid out form.
* I would like the website to log me in upon successful completion of the log-in form so that I can seamlessly access the site's functionality

When I enter invalid data on the log-in form:
* I would like the website to inform me of the validations I failed to pass so that I can try again without needing to refill forms I entered valid data into.

## Demo User
As an unregistered and unauthorized user, I would like an easy to find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.

When I'm on either the /signup, /login pages, or splash page:
* I can click on a Demo User button to log me in and allow me access as a normal user so that I can test the site's features and functionality without needing to stop and enter credentials.

## Log Out
As a logged in user, I want to log out via an easy to find log out button on the navigation bar.

While on any page of the site:
* I can log out of my account and be redirected to the home page so that I can easily log out to keep my information secure.

---

# Projects

## Create Projects
As a logged in user, I want to be able to post new projects.

When I'm on the `/new-projects` page:
* I can start and submit projects so that users can back my projects.
* I can set a goal and a deadline, in addition to writing a description, so that users can learn more about my project.

## Viewing Projects
As a logged in or logged out user, I want to be able to view projects.

When I'm on the home page:
* I can view projects organized in several categories (featured, recommended, "taking off", "home stretch") so that I can learn about currently live projects.

As a logged in or logged out user, I want to be able to view specific projects.

When I'm on the `/projects/:id` page:
* I can view the details of a specific project so that I can learn about the product and its goals and deadline.

As a creator of a project, I can view my projects.

When I'm on my user page:
* I can view all of my projects, so that I can keep track of both live and expired projects.

## Update Projects
As a creator of a project, I want to be able to update the project's details.

When I'm on the `projects/:id` page (_?? OR IN THE USER'S PROFILE PAGE ??_):
* I can edit the details of my project so that I can maintain the project's current information.

## Delete Projects 
As a logged in user, I want to be able to delete (_?? CANCEL ??_) a project that I have created.

When I'm on the `projects/:id` page (_?? OR IN THE USER'S PROFILE PAGE ??_):
* I can delete a project that I have started so that users can no longer back my project and be refunded if they provided financial support.

---

# Backing Projects
As a logged in user, I can back projects.

When I'm on the `projects/:id` page:
* I can click a button to back a project so that I can support projects I believe in.

As a logged in user, I can view projects I have backed.

When I'm on my profile page:
* I can view all of the projects I have backed so that I can keep track of all my backings and supported projects.

---

# Search

As a logged in user or logged out user, I can search for projects.

When I'm on any page:
* I can type keywords in the navigation header's search bar to find live projects by their names and descriptions.
* I can click on a result item from a search so that I can easily access the project's page.

---

# Categories/Discover

As a logged in user or logged out user, I can narrow down projects by category.

When I'm on any page:
* I can click the "Discover" link in the navigation header so that I can view projects based on sections or categories.
* I can click one of the featured sections in the navigation header so that I can view projects related to a specific section.
