[US #1 ""***Allow user to upload their image in profile***""](https://github.com/Luigi1000/SOEN-341_Project_Team-A/issues/87)
 #### I would like to allow users to be able to upload their own pictures for the listings and users pages and once uploaded the pictures should be stored on the server.
### Descrption : 
The creation of a php script which can be used on both the specific item listing and user pages to select images, upload them to the server. These pictures MUST be able to be viewed on their respective pages. How the images are stored are up to you. There will be some links included here to get you started on this and I figure one person on their own can do this as we require more people on the other aspects.
Notes: The feature is mostly completed just requires some fine tuning to display the images which are uploaded to it.

***Projected difficulty***:  Low-Medium

***Projected time required***: 1 day

***Priority***: High

***Required person***: 1

***Story points***: 8

***Assigned to***: **Neelu**

***Task*** :

1. [Support image upload functionality ](https://github.com/Luigi1000/SOEN-341_Project_Team-A/issues/88)

[US #2  ""***User Profile***""](https://github.com/Luigi1000/SOEN-341_Project_Team-A/issues/99)
#### I want the system to be able to automatically generate the user’s profile after the user has been registered. These profiles can then be viewed by anyone and edited by the currently logged in user to include information about the user’s location, changing of their password, e-mail and profile picture.
### Descrption : 
 The creation of a user profile right after a user has registered which others can view and the logged in user can edit the information. I see we have some kind of thing for my profile when a user is logged in and if you would like to instead expand off of that it is perfectly fine as long as it is fleshed out (Has user picture, info being pulled from database and overall more being displayed on 1st tab) and has all these abilities. Other users should only be able to see the first 2 tabs if you expand off of it (account details and list of other listings by the same user) and all 3 should be accessible to the logged in user.
Notes: Left over from sprint 3, complete the display and editing features of this.

***Projected difficulty***: Medium

***Projected time required***: 2 days

***Priority***: High

***Required people***: 2

***Story points***: 14

***Assigned to***: **Alex, Dania**

***Task***:

1. [Display city and province in each item listing](https://github.com/Luigi1000/SOEN-341_Project_Team-A/issues/111)

2. [Create fields to edit city and province under user profile](https://github.com/Luigi1000/SOEN-341_Project_Team-A/issues/110)

3. [Modify login so that logged out users only access the first two tabs ](https://github.com/Luigi1000/SOEN-341_Project_Team-A/issues/103)

4. [Display profile picture next to each seller's username](https://github.com/Luigi1000/SOEN-341_Project_Team-A/issues/102)

5. [Add profile picture to each user](https://github.com/Luigi1000/SOEN-341_Project_Team-A/issues/101)

6. [Fix database warning when editing user profile](https://github.com/Luigi1000/SOEN-341_Project_Team-A/issues/100)

[US #3  ""***Listing Page***""](https://github.com/Luigi1000/SOEN-341_Project_Team-A/issues/104) 
#### I want the system to be able to automatically generate a listing page for a specific item after the user has created a listing. This page will display the information entered about the item as well as the picture and the user who is selling the item along with who finally bought the item.
### Description:
 The creation of an item specific pages after a listing has been created, this requires that the create a listing page already be functioning and being able to store information into the database as well as having a php script create a page right after the information is entered into the database. This will require a php script which will be able to generate a general template of the page and also place the required database calls to pull information for that item. I recommend storing these automatically generated pages in a new folder in the root called "listings" and naming the pages by their ID in the database so that you can pull the required information by using the filename instead of a longer name as the ID in the database for listings are unique due to their auto incrementing nature.
Notes: Fix issues caused by new “create a listing” page throwing php errors from changes after the deliverable date.

***Projected difficulty***: Medium

***Projected time required***: 2 days

***Priority***: High

***Required people***: 2

***Story points***: 10

***Assigned to***:** Dania, Neelu**
 
***Task***:

1. [Display user's profile picture in item](https://github.com/Luigi1000/SOEN-341_Project_Team-A/issues/107)

2. [Display user's name in item](https://github.com/Luigi1000/SOEN-341_Project_Team-A/issues/106)

3. [Redirect to correct item page after submit](https://github.com/Luigi1000/SOEN-341_Project_Team-A/issues/105)


[US #4 ""***Implement searching bar function***""](https://github.com/Luigi1000/SOEN-341_Project_Team-A/issues/95)
#### As a user the system should be able to allow searching of items using user input from a text box input based on what the user has entered.
### Description:
The ability to use the existing search bar at the top of the listings page to search for listing items based on keywords entered in both title and description of the item.

***Projected difficulty***: Medium-Hard

***Projected time required***: 3 days

***Priority***: TOP

***Required people***: 2

***Story points***: 16

***Assigned to***: **Bochuan, Yang**

***Task***:

1. [Search base on province](https://github.com/Luigi1000/SOEN-341_Project_Team-A/issues/112)

2. [Search based on the keywords that user entered in search bar ](https://github.com/Luigi1000/SOEN-341_Project_Team-A/issues/108)

3. [Search also based on the main category and cityName](https://github.com/Luigi1000/SOEN-341_Project_Team-A/issues/109)


US #5 ""***Search by Province***""
#### As a user the system should be able to filter items based on the distance away from the currently logged in user.
### Description:
 The ability to use the existing search bar at the top of the listings page to search for listing items based on keywords entered in both title and description of the item.

***Projected difficulty***: Medium

***Projected time required***: 2 days

***Priority***: Low

***Required people***: 1

***Story points***: 12

***Assigned to***: **No one yet (May be delayed)**

[US #6 ""***Cost based search***""](https://github.com/Luigi1000/SOEN-341_Project_Team-A/issues/115)
#### As a user the system should be able to filter items based on cost of a maximum budget.

### Description:
 The ability to use the existing search bar at the top of the listings page to search for listing items based on keywords entered in both title and description of the item.

***Projected difficulty***: Medium

***Projected time required***: 2 days

***Priority***: Medium

***Required people***: 1

***Story points***: 10

***Assigned to***: **Youngtaung**


Risks: There exists an issue of risk in that features which were meant to be ready for sprint 4 may be pushed back to sprint 5 as there is a greater focus to create unit and acceptance tests for all new and existing features for the project.