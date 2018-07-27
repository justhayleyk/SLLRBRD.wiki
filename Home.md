## Models
Ad Board
Display Image and Short Description
Ads
Image
Short Description
Long Description
Price
User
User
Name
Email
Phone Number
Ad’s they posted
Comments they have made
Private messages
Favourites
Search/filter
Comments
Post an Ad
Favourites (star/watch an ad)
Private messaging

## Features

## Stacks
Front End:
Bootstrap/Semantic 
Javascript
jQuery
Backend
Firebase -- Ad Database//Users
Local storage 
Session Storage -- Login
JavaScript
User Stories
As a ______________ I want to _____________ so I can ______________.

As the first visitor I should be able to see posts. (Pre populated Data -- API)
## Acceptance Criteria
- [ ] Connect to a third-party API with Ads
- [ ] Populate database with 25 Ads
As as visitor I want to browse ads so I can see what I can buy. (MVP) 
## Acceptance Criteria
- [ ] Index.html has ads listed (6 ads per page)
- [ ] Each ad should show the following information
     - [ ] Image
     - [ ] Title
     - [ ] Short Description
     - [ ] Price
- [ ] Sign up button
- [ ] login/logout button
- [ ] post an ad button
As a visitor I want to view an individual ad so i can see the details. (MVP) 
## Acceptance Criteria
- [ ] individual ad page
- [ ] each visitor will be able to view ad content 
     - [ ] All Images
     - [ ] Ad Title
     - [ ] Ad long description
     - [ ] User information
     - [ ] Email
     - [ ] Number
- [ ] data pulled from database and loaded statically

As a visitor I want to be able to create an account. (MVP)
##  Acceptance criteria	
- [ ] Project site has an account creation/Sign Up page
- [ ] this page has a form containing the following controls: 
- [ ] this page has a text input field for first name
- [ ] this page has a text input field for last name
- [ ] this page has a text input field for email address
- [ ] this page has a text input field for phone number
- [ ] this page has a password input field
- [ ] this page has a submit/Sign Up button
- [ ] site should link to jquery cdn
- [ ] submit button has a click event handler which  posts account details to database
- [ ] Page doesn’t accept empty text values for name and email

As a visitor with an account I should be able to login (MVP)
## Acceptance Criteria
- [ ] login page or modal
- [ ] this page has a text input field for email address
- [ ] this page has a password input field
- [ ] javascript / jquery to submit the inputs
- [ ] authenticated by the database
As an authenticated user I want to post an ad so I can sell my stuff.  (MVP)
## Acceptance Criteria
- [ ] post an ad page with a form 
- [ ] Navigation buttons
     - [ ] Home
     - [ ] My Ads
- [ ] Inputs 
- [ ] image 
- [ ] title 
- [ ] Long Description 
- [ ] Asking price
- [ ] data should be pushed into database

As an authenticated user I should be able to view my list of ads (My Profile page)
## Acceptance Criteria
[ ] MyAds page 
[ ] this page show list of user’s ads (pulled from database)
[ ] this page should allow the user to edit an ad
[ ] This page should allow the user to delete an ad
As an authenticated user I want to edit my post. (MVP)
## Acceptance Criteria
- [ ]  Pull ad information into inputs on the form
- [ ] Edit Inputs 
- [ ] Edit Title
- [ ] Edit image(s) 
- [ ] Long Description(s)
- [ ] Asking price(s)	
As an authenticated user I want to delete my post. (MVP)
##  Acceptance criteria
- [ ] Each user has a My Ads page which lists the ads the user posted.
- [ ] Each ad on the list has a corresponding delete button.
- [ ] Delete button has a click event handler function which deletes the specific ad from the database.
- [ ] App.js script contains child_added event handler to update list of ads displayed on index.html
As as visitor I want to see the location of the item for sale  (Nice to Have Google Maps API) 
##  Acceptance criteria
- [ ]  Connect to a Google Maps API
- [ ]  Include map on post for all users to view	
As as visitor I want to share post for a friend can buy. (Nice to Have)
##  Acceptance criteria
- [ ]  prepopulated date with share link
- [ ]  social integration with prepopulated link

## Nice to Have
* As as visitor I want to be able to filter/search posts so I can find what I want. (Nice to Have)
* As an authenticated user I want to comment on a post so I can ask questions. (Nice to Have)
* As an authenticated user I want to be able to watch or star a post I like so I can come back to it later.  (Nice to Have)
* As a visitor I want to be able to click a Captcha so i can prove i am not a roboto (Nice to Have - API Integration)
* As a visitor I want to contact the user using a anonymous email so i can protect the user’s privacy (Nice to have - API Integration)
* As an authenticated user I want to be able to privately chat with the poster of the ad. (Wouldn’t it be cool if)

## Prototype 
* Index Page
* Individual Ad Page
* Login Page
* Post an Ad/Edit Ad Page
* Edit Page for post (pre-populated with your post data)
* Users posted ads page (my profile)

