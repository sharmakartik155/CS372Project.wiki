# outliner.php
This is the home page of the website. If the user is not logged in, demo.php is loaded underneath the header. If the user is already logged in, docs.php is loaded.

# header.php
This is the header that will be displayed on every page of the website. It will include the outlineR logo that links to the homepage and the product name both on the left side. On the right will be a pair of buttons that change dynamically depending on what page the user is on and if they are logged in or not.

# login.php
A basic login page where the user provides an email/username and password to login in. There is also a link to the register page in case the user doesn't have an account.

# logout.php
Will be loaded when a user clicks the "Logout" button.

# register.php
A basic signup page where the user provides an email, username, password, confirmed password and an avatar. A default avatar will be provided incase the user doesn't have or want to upload a picture. There is also a link to the login page in case the user already has an account.

# demo.php
The OutlineR demo will be featured on the home page when you are not logged in. This demo box will include a JavaScript typing effect that prints a default message to give the user a feeling of real-time edits, a lock button and multiple themes that the user can select from. The user will be able to type and edit after the typing effect has been loaded. This demo document is saved if the user decides to either login in or signup so that they can access what they have written once logged in. Beside the demo will be a quick overview of the product along with a list of features that have hover actions which shows previews.

# docs.php
This is the page where users can access, edit and browse their docs. This page can only be accessed when the user is logged in and will replace demo.php. While logged in, the two buttons in the header will be "Logout" and "My Docs". "Logout" will load logout.php and log the user out of the site and load demo.php. 

## docs.php/broswe
This is where the user can browse through all of their docs including their recent doc, and the docs shared with them and a list of all of their docs. The button in the header is changed from "My Docs" to "Settings".

## docs.php/edit
This is where the user can edit their docs. The user can set their doc to be "Private", "Protected", "Unlisted" and "Public".  
Private - Only the user can access.  
Protected - Only those given access to the doc can access.  
Unlisted - Only those with a link can access.  
Public - Anyone can access.

## docs.php/view
This is where the user can view their docs.

# settings.php
This page can only be accessed when the user is logged in and while in docs.php. The button in the header will change from "Settings" to "My Docs" while on this page. There are four categories of settings here which are "Profile", "Preferences", "Security" and "Your Data". In "Profile" the user will be able to change their email, alias and avatar here as well as add a bio. In "Preferences" the user will be able to change their doc prefernces such as their themes, sizes and access. In "Security" the user can change... In "Your Data" the user will be able to delete or export their docs.

# editor.php

# viewer.php

# footer.php
This is a basic footer file that is loaded on every page that includes the name of the company and a 'contact us' link.

See /Storyboards/storyboard3.pdf for visual representation of these files. These files are subject to change over the course of development.