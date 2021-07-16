# Users

## Sign Up

As an unregistered/unauthorized user, I want to sign up for the website via a sign-up form, so I can gain full access to the website features.
* enter my email, username, and password on sign-up form.
* upon successful submission: login and redirect to home
* upon invalid submission: see errors and valid entries 
 on a repopulated form.  


## Log in
As a registered/unauthorized user, I want to log in to the website via a log-in form, so that I can access my profile.
* enter my email, username, and password on log-inform
* upon successful submission: login and redirect to home      
* upon invalid submission: see error(s) and reset the log-in form


## Demo User
As an unregistered/unauthorized user, I want to click the demo button, so I can access all of the site's features without making an account.
* see a clear demo button
* upon demo click: login as demo user and redirect to home


## Log Out
As a logged in user, I want to log out via a log out button on the navigation bar, so I can end my session.
* upon logout: end session, secure user data, and redirect to the home page

---

# Projects

## Create Projects
As a logged in user, I want to post a new project, so others can view my innovation and back me up.
* enter project details: 
  * set goal/deadline,
  * detailed description
  * set rewards 
* upon successful submission: publish project and redirect project page
* upon unsuccessful submission: see errors and valid entries 
 on a repopulated form.  
*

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
