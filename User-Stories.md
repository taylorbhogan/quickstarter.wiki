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
  * goal
  * name
  * blurb
  * story
  * mediaShowCaseUrl
  * campaign duration
  * Category and/or subCategory ID
* upon successful submission: publish project and redirect project/:id/edit page
* upon unsuccessful submission: see errors and valid entries 
 on a repopulated form.  


## Viewing Projects
### Collection:
As any user, I want to view a collection of projects, so I can learn about potential project(s) of interest.
* view a selection of projects on the homepage
* click project(s) to take me to the project's page 


### Individual:
As any user, I want to view a selected project's details, so I can determine its worthiness of backing.
* Details include:
  * project goal
  * project name
  * blurb
  * story
  * primary media 
  * campaign duration
  * Category or subCategory: if subCategory exist

### My Projects:
As a logged-in user I want to view projects I have created, so I can keep track of my projects.
* view a selection of my projects on my profile page
* click project(s) to take me to my project's page 


## Update Projects
As a logged in user, I want to update the project's details, so I can maintain consistency with my project(s) development.
* view edit button on project's page if it belongs to me
* clicked to be redirected to project update form 
* click cancel button on project page to deactivate a project


---

As a logged in user, I want to cancel my backing of a project, so I can retract my support.
* view a cancel button on a project's reward card 
* click the cancel button to retract my support 


### Rewards for Backing 
As a logged in user, I want to create rewards to incentivize the backing of my project.
When I'm on the `projects/:id` page:
* I can click a button to back a project so that I can support projects I believe in.

As the creator of a project, I want to create project rewards, so users can choose a reward when they back my project.
* Reward details include: 
 * estimated delivery date
 * country to ship to selection
 * value of specific reward(s)
 * Quantity/If Limited
 * blurb
 * name
* upon successful submission: publish reward card and redirect project/:id/edit page
* upon unsuccessful submission: see errors and valid entries 
 on a repopulated form.  

As a creator of a project, I want to manage project rewards, so I can accurately represent available incentives 
* if reward has no associated backers: view an edit and delete button on the reward card 
* if reward does have associated backers: view a cancel button 
* click the cancel button to disable the reward button
* click the delete button to delete the reward entirely
* editable reward details include: 
 * estimated delivery date
 * country to ship to selection
 * value of specific reward(s)
 * Quantity/If Limited
 * blurb
 * name
* upon successful submission: publish reward card and redirect project/:id/edit page
* upon unsuccessful submission: see errors and valid entries on a repopulated form. 

---

# Search

As a user, I want to search for projects so I can find projects that fit my search criteria.
* view a search bar at the top of the page that allows me to enter my search criteria
* submit my search to view a page that displays projects that fit my search criteria
* click an individual search result to view the project's page 

---

# Categories/Discover

As a logged in user or logged out user, I can narrow down projects by category.

When I'm on any page:
* I can click the "Discover" link in the navigation header so that I can view projects based on sections or categories.
* I can click one of the featured sections in the navigation header so that I can view projects related to a specific section.
