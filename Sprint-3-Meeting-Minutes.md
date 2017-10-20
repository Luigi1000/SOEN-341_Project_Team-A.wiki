# The contents of the second sprints meeting minutes.

## [SOEN 341 – Sprint 3, 1st Meeting] Meeting Minutes
Location: 8th floor hall building   
Date: 4/10/17   
Time: 11:20 AM - 11:30 AM   
Attendees: All members of group A.


Items discussed:

1) Discussion of current progress from sprint 2, what was left out and brought over to sprint 3.   
Creation and verification of login, register, listings and other misc. supporting web pages left over from sprint 2 such as the about and contact us pages.

2) Discussion of new features from our individual user stories as well as the estimations of duration, priority, and difficulity and people required for each story.   
Refer to the below e-mail for exact details on the user stories and their division of work. From team leader to other members of group A.

### User story e-mail
So for sprint 3 we have the following 4 user stories to do:  

User story 1: I would like to allow users to be able to upload their own pictures for the listings and users pages and once uploaded the pictures should be stored on the server.    
Requirements: The creation of a php script which can be used on both the specific item listing and user pages to select images, upload them to the server. These pictures MUST be able to be viewed on their respective pages. How the images are stored are up to you. There will be some links included here to get you started on this and I figure one person on their own can do this as we require more people on the other aspects.   
Projected difficulty: Low-Medium   
Projected time required: 2 days   
Priority: High   
Required person: 1   
https://www.w3schools.com/TagS/att_input_accept.asp  
https://www.w3schools.com/php/php_file_upload.asp  

User story 2: I want the system to be able to automatically generate the user’s profile after the user has been registered. These profiles can then be viewed by anyone and edited by the currently logged in user to include information about the user’s location, changing of their password, e-mail and profile picture.   
Requirements: The creation of a user profile right after a user has registered which others can view and the logged in user can edit the information. I see we have some kind of thing for my profile when a user is logged in and if you would like to instead expand off of that it is perfectly fine as long as it is fleshed out (Has user picture, info being pulled from database and overall more being displayed on 1st tab) and has all these abilities. Other users should only be able to see the first 2 tabs if you expand off of it (account details and list of other listings by the same user) and all 3 should be accessible to the logged in user.  
Projected difficulty: Medium   
Projected time required: 4 days   
Priority: Low   
Required people: 2   

User story 3: I want the system to be able to automatically generate a listing page for a specific item after the user has created a listing. This page will display the information entered about the item as well as the picture and the user who is selling the item along with who finally bought the item.   
Requirements: The creation of an item specific pages after a listing has been created, this requires that the create a listing page already be functioning and being able to store information into the database as well as having a php script create a page right after the information is entered into the database. This will require a php script which will be able to generate a general template of the page and also place the required database calls to pull information for that item. I recommend storing these automatically generated pages in a new folder in the root called "listings" and naming the pages by their ID in the database so that you can pull the required information by using the filename instead of a longer name as the ID in the database for listings are unique due to their auto incrementing nature.   
Projected difficulty: Medium-Hard   
Projected time required: 4-5 days   
Priority: Medium   
Required people: 2   
If need by and you are still having  hard time figuring out how to auto generate pages I can help by referencing an older project of mine.  

User story 4: I want the listed items to be able to dynamically filter based on the category which was clicked by the user.  
Requirements: The ability to click on a category or sub category and have the php function which daws the listings be redrawn using the results from the new search depending on what category was clicked. Sounds like a simple enough task but it can possibly require more than one would think. We would also like to tidy up this page so that when the listings link on top page is clicked it will list ALL categories on the left sidebar.   
Projected difficulty: Medium-Hard   
Projected time required: 5 days   
Priority: TOP   
Required people: 3   

I would like to recommend that whoever was working on the listings page and the users profile take up the task to continue working on those assignments as they are the ones who are familiar with them and will have the easiest time expanding on them.   

To those on the backend working on the database I'm sorry but your goanna have to help some more on the web side this time due to what we need to work on. It may also be an issue of editing tables as needed while working on these pages but that's nothing new at this point.   

That all being said my self I will be preforming some refactoring on the past files for the database calls so that we don't use two different methods for connecting to the database and getting information and instead only use one. I would recommend going forward from the feedback I have received from the frontend that we stick with the PDO method of database connection and information querying. I will also be going over other minor pages to correct things which are missing, broken or helping those who may require assistance.



## [SOEN 341 – Sprint 3, 2nd Meeting] Meeting Minutes
Location: 400-2 hall building   
Date: 6/10/17   
Time: 11:45 AM - 12:10 PM   
Attendees: All members of group A.


Items discussed:

1) Use of more labels for distinct features.    
By using more custom labels it gives simple way for others to get an idea of what key items the issue addresses without going into it.   
2) The use of a branch for the development of a feature.   
By developing on a separate branch you can develop aspects in their own branch and hopefully reduce the number of conflicts as well as keep it feature specific for pull requests.   
3) Create extra sprints for the rest of the project.   
Allows for the planning and assigning of backlog to future milestones.
4) Use of travis ci by setup for the .travis.yml file.   
Allows for checking by continuous integration and verification on each pull into the master.
5) Discussion of assignments from the user stories for other members.   
Neelu on userstory 1; Anita and Sirdath user story 2; Yang, Youngtang and Bochang user story 4, Dania user story 4.


## [SOEN 341 – Sprint 3, 3rd Meeting] Meeting Minutes
Location: 8th floor hall building   
Date: 11/10/17   
Time: 11:20 AM - 11:35 AM   
Attendees: All members of group A except Anita.


Items discussed:

1) Discussion of sorting listing items in database with 3 categories.  
The requirement that items in the database must be able to be sorted based on the clicked category which are cascaded from broad to narrow.

2) Discussion of generation of pages automatically for specific listings and user profiles.   
The item listings and user profiles should be created automatically for each unique item and user right after they are created and entered into the database.


## [SOEN 341 – Sprint 3, 4th Meeting] Meeting Minutes
Location: 400-2 hall building   
Date: 13/10/17   
Time: 11:20 AM – 12:10 PM   
Attendees: All members of group A.


Items discussed:

1) Unit testing for continuous integration.    
We decided to change it from java to php because the java was made to support the back end however it never ended up being used.   

2) Creating of priority labels.    
The creation of priority labels allows for better detailing of what issues require immediate attention and which can be put aside at the moment.   
 
3) Development of burndown chats for sprint 4 and the assignment of points.
Burndown charts help illustrate the remaining story points for the sprint vs the ideal burndown time. These also give an idea of when the sprint is ahead/behind progress wise. Since we were just introduced to them we will be including them for sprint 3.   	   

4) Breakdown of user stories into individual issues or tasks which can be assigned to individuals    and assign those priorities.      
User stories should be broken into individual issues and tasks which have priority, ideal time and assigned to each person. This allows for better definition, assignment and tracking of the problem.   

## [SOEN 341 – Sprint 3, 5th Meeting] Meeting Minutes
Location: 8th floor hall building   
Date: 16/10/17   
Time: 1:35 PM – 1:50 PM   
Attendees: All members of group A.


Items discussed:

1) Information on unit testing.     
Unit testing is a vital part to continuous integration of the project. We have Travis setup for php and we require to create unit tests which will be able to test functionality prior to implementation.   

2) Listings dynamic sorting discussion.      
The sorting of items dynamically is complete and there are some features such as searching, cost filtering, and distance filtering which are proposed to be done also.   

3) Discussion of picture upload and listings generation page.   
The picture upload and generation of individual listings pages are going along well. We will be on schedule for its deliverables for this sprint.

## [SOEN 341 – Sprint 3, 6th Meeting] Meeting Minutes
Location: 8th floor hall building   
Date: 18/10/17   
Time: 11:45 AM – 12:00 PM   
Attendees: All members of group A.


Items discussed:

1) Discussion of possible changes to listing and database storage of listing items.  
There are concerns about possibly changing the way to list and store listings to better display them. These will be discussed and possibly implemented.

2) Discussion of presentation for Friday class.
The group has prepared and is getting ready to present a power point which will explain the project up to this point, its functionality, problems, technical background and problems.   

