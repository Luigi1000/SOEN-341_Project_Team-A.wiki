# The contents of the fourth sprint meeting minutes.
## [SOEN 341 – Sprint 4, 1st Meeting] Meeting Minutes
Location: Room 400-2 hall building   
Date: 20/10/17   
Time: 11:50 AM - 12:10 PM   
Attendees: All members of group A.


Items discussed:

1) Improvements to be made for testing units.   
The creation, implementation and use of testing units MUST be done for this sprint and each member must create more than at least 1.

2) Creation of system architecture diagram and burndown charts for sprint 4.    
The system architecture and burndown charts are important for sprint 4 and they must be ready for the deliverable date.

## [SOEN 341 – Sprint 4, 2nd Meeting] Meeting Minutes
Location: 400-2 hall building   
Date: 23/10/17    
Time: 11:45 AM - 12:10 PM     
Attendees: All members of group A.   


Items discussed:

1) Discussion of new features for sprint 4 and completion of leftover uncompleted features from sprint 3.   
Sprint  3 uncompleted tasks include the completion of the user profile page (both view and editing), implemented changes to listings page which occurred past deliverable date and small changes to configurations to fix uploaded pictures to be visible. New features for sprint 4 are: the search through listings by key words, searching by value of item, search by distance from logged in user.

2) Discussed feedback from TA.    
Overall project content and development is fine, requires finer breakdown on individual tasks for points, inclusion of burndown chart, more unit tests and architectural diagram.   

User story 1: I would like to allow users to be able to upload their own pictures for the listings and users pages and once uploaded the pictures should be stored on the server.

User story 2: I want the system to be able to automatically generate the user’s profile after the user has been registered. These profiles can then be viewed by anyone and edited by the currently logged in user to include information about the user’s location, changing of their password, e-mail and profile picture.

User story 3: Fix issues caused by new “create a listing” page throwing php errors.

User story 4: As a user the system should be able to allow searching of items using user input from a text box input based on what the user has entered. 

User story 5: As a user the system should be able to filter items based on the distance away from the currently logged in user.

User story 6: As a user the system should be able to filter items based on cost of a maximum budget. 
## [SOEN 341 – Sprint 4, 3rd Meeting] Meeting Minutes
Location: 8th floor hall building   
Date: 25/10/17    
Time: 11:30 AM – 11:40 AM     
Attendees: All members of group A.   


Items discussed:

1) Discussion of assignment of tasks to team members.     
The group discussed the assignment of tasks and their breakdown from the e-mail which was sent earlier and will be posted to the wiki. There were no objections or issues from them just a few clarifications on small details.

2) Discussion of further test units to be developed.     
The test unit for travis ci will be developed by all members so it is able to test the php features before implementation. The creation of these unit test is one of everyone’s highest priority. 

3) Discussion of final report to be handed in at the end of project.    
The final project report was brought to attention and a bit of discussion of what to do for it. Group decision is to take a look at the outline to have an idea for it in preparation but to start working on it when time is closer to the end and the teacher mentions it in class.
### Assigning user stories
User story 1: I would like to allow users to be able to upload their own pictures for the listings and users pages and once uploaded the pictures should be stored on the server.     
Requirements: The creation of a php script which can be used on both the specific item listing and user pages to select images, upload them to the server. These pictures MUST be able to be viewed on their respective pages. How the images are stored are up to you. There will be some links included here to get you started on this and I figure one person on their own can do this as we require more people on the other aspects.   
Notes: The feature is mostly completed just requires some fine tuning to display the images which are uploaded to it.   
Projected difficulty: Low-Medium   
Projected time required: 1 day   
Priority: High   
Required person: 1   
Story points: 8   
Assigned to: Neelu   

User story 2: I want the system to be able to automatically generate the user’s profile after the user has been registered. These profiles can then be viewed by anyone and edited by the currently logged in user to include information about the user’s location, changing of their password, e-mail and profile picture.   
Requirements: The creation of a user profile right after a user has registered which others can view and the logged in user can edit the information. I see we have some kind of thing for my profile when a user is logged in and if you would like to instead expand off of that it is perfectly fine as long as it is fleshed out (Has user picture, info being pulled from database and overall more being displayed on 1st tab) and has all these abilities. Other users should only be able to see the first 2 tabs if you expand off of it (account details and list of other listings by the same user) and all 3 should be accessible to the logged in user.    
Notes: Left over from sprint 3, complete the display and editing features of this.    
Projected difficulty: Medium    
Projected time required: 2 days    
Priority: High    
Required people: 2   
Story points: 14   
Assigned to: Alex, Dania    

User story 3: I want the system to be able to automatically generate a listing page for a specific item after the user has created a listing. This page will display the information entered about the item as well as the picture and the user who is selling the item along with who finally bought the item.     
Requirements: The creation of an item specific pages after a listing has been created, this requires that the create a listing page already be functioning and being able to store information into the database as well as having a php script create a page right after the information is entered into the database. This will require a php script which will be able to generate a general template of the page and also place the required database calls to pull information for that item. I recommend storing these automatically generated pages in a new folder in the root called "listings" and naming the pages by their ID in the database so that you can pull the required information by using the filename instead of a longer name as the ID in the database for listings are unique due to their auto incrementing nature.   
Notes: Fix issues caused by new “create a listing” page throwing php errors from changes after the deliverable date.      
Projected difficulty: Medium      
Projected time required: 2 days    
Priority: High     
Required people: 2     
Story points: 10   
Assigned to: Dania, Neelu     

User story 4: As a user the system should be able to allow searching of items using user input from a text box input based on what the user has entered.     
Requirements: The ability to use the existing search bar at the top of the listings page to search for listing items based on keywords entered in both title and description of the item.     
Projected difficulty: Medium-Hard   
Projected time required: 3 days    
Priority: TOP   
Required people: 2   
Story points: 16     
Assigned to: Bochaun, Yang   

User story 5: As a user the system should be able to filter items based on the distance away from the currently logged in user.   
Requirements: The ability to use the existing search bar at the top of the listings page to search for listing items based on keywords entered in both title and description of the item.   
Projected difficulty: Medium   
Projected time required: 2 days   
Priority: Low   
Required people: 1   
Story points: 12   
Assigned to: Youngtaung   
 
User story 6: As a user the system should be able to filter items based on cost of a maximum budget.   
Requirements: The ability to use the existing search bar at the top of the listings page to search for listing items based on keywords entered in both title and description of the item.   
Projected difficulty: Medium   
Projected time required: 2 days   
Priority: Medium   
Required people: 1   
Story points: 10   
Assigned to: No one yet (May be delayed)




