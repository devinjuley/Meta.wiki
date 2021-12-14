# README
## User Story
* As a developer, I want to be able to access a README file that will tell me more about the website.
## Acceptance Criteria
* A README file can be found at the top of the root directory of the project and in the GitHub Wiki.

# Favicon
## User Story
* As a user, I wanted to be able to see an updated favicon image so that I can identify your website in the list of open tabs.
## Acceptance Criteria
* Favicon updated to new icon that is based off of the theme or name of the website.

# Deploy
## User Story
* As a developer, I want to be able to deploy the app to Heroku to make sure I can consistently make changes to the website if needed.
## Acceptance Criteria
* The starter application has been deployed to Heroku.

# About the developer
## User Story
* As a developer and/or hiring manager, I want to be able to click links that redirect me to GitHub and LinkedIn to learn more about the developer of the website.
## Acceptance Criteria
* Links to the developers GitHub and LinkedIn will be displayed on the main feed page(home page).

# Error Handling
## User Story
* As a developer, I want to validate the login and sign-up forms being submitted by users on the website.
## Acceptance Criteria
* On the login page(splash page): If the email address or password is incorrect, the login will fail and an error message notifying the user of the failed login will appear.
* On the sign-up page: If any of the required fields are left blank or if the email address provided already has an account attached to it, the sign-up will fail.  A list of error messages will appear at the top of the form to notify the user of the failed sign-up. The error messages will point out which fields were incorrect.

# Sign up
## User Story
* As an unregistered user, I want to be able to create an account and access the website by clicking the "sign up" link on the splash page.
## Acceptance Criteria
* On the splash page there is a "sign up" button
* Clicking the "sign up " button will redirect the user to the sign up form
* The unregistered user will need to fill out various fields, including: first name, last name, email, workplace, city, state, etc.
* Once the form is filled out, the user can press "submit", which will create an account and redirect the user to the main feed page.

# Login
## User Story
* As a registered user, I want to be able to log into my account and access the website.
## Acceptance Criteria
* When a logged out user first visits the site, they will be able to use the login form present on the websites splash page to access the website.
* They will need to type in their email and password, then press "login" to be redirected to the users main feed page.

# Demo User
## User Story
* As an unregistered user, I want to be able to log into the website to see a demo of the website as a demo user.
## Acceptance Criteria
* When a user first visits the website, they will see a "demo user" button on the splash page.
* Pressing this button will automatically log them in as a demo user, which will provide them access to the full functionality of the website.

# Log Out
## User Story
As a registered and currently logged in user, I want to be able to log out of my account at the website.
## Acceptance Criteria
* A registered and currently logged in user will have access to a logout button located in the navbar.
* Clicking the "log out" button will log them out of the website and redirect them to the splash page.

# Posts
## User Story
* As a registered and currently logged in user, I want the ability to create posts that include an image and/or a text message.
## Acceptance Criteria
* A currently logged in user will be able to create posts by filling out the "what's on your mind?" form that will be displayed at the top of the main feed page and the profile page.
* This form will take in a text message and/or an image.
* Pressing "post" will create a new post to the website that will show up in other users main feed and on the logged in users profile feed.

# Comments
## User Story
* As a registered and currently logged in user, I want to be able to create comments on other users and my own posts.
## Acceptance Criteria
* A currently logged in user will be able to type comments into a comment box located under each posts on the website.
* Pressing "post" will submit the comment to the post and show up in the posts comment feed.

# Search
## User Story
* As a registered and currently logged in user, I want to be able to search the website for other users by first name and/or last name.
## Acceptance Criteria
* A currently logged in user will be able to access a search field in the navbar.
* Typing into the search field will display a box below the field that is populated with user search results.
* Clicking a user that is displayed in the search results box will redirect the user to that users profile.

# Friends
## User Story
* As a logged in user, I want to be able to add other users to my friends list.  I want posts made by my friends to populate my main feed.
## Acceptance Criteria
* Visiting another users profile will provide access to an "add friend" button.
* clicking this "add friend" button will send a friend request to the other user.
* Friend requests from other users will be displayed in a dropdown menu in the navbar.
* Clicking "accept" on the friend request will add the user to your friends list and include their posts in your main feed.
* Clicking "deny" on the friend request will remove the notification, but it will not notify the other person that the friend request has been denied.