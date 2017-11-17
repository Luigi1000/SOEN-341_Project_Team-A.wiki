 ## ACCEPTANCE TEST FOR USER STORIES 

### SPRINT 3
**_Acceptance test for the US #4_**
[US Description](https://github.com/Luigi1000/SOEN-341_Project_Team-A/wiki/Sprint-3-Meeting-Minutes)

**Test description:** the listed items are able to dynamically filter based on the category which was clicked by the user.
In order to pass this acceptance test, 3 unit tests must be run first and pass successfully.

1st unit test (categoryTest):

**-Test input:**$category = ‘Pet’

**-Expected output:** All the items in database which the data in ProductCategory1 column equals to ‘Pet’ will be displayed on the listings.php page. 

**-Actual output:** All kinds of pets that under the Pet category are listed on the listings.php page.

Second unit test (subcategoryTest):

**-Test input**: $category = ‘Pet’, $subcategory = ‘Dog’

**-Expected output:** All the items in database which the data in ProductCategory1 column equals to ‘Pet’ and the data in  ProductCategory2 column equals to ‘Dog’ will be displayed on the listings.php page. 

**-Actual output:** All kinds of dogs that under the Pet category are listed on the listings.php page.

Third unit test (ssubcategoryTest):

**-Test input:** $category = ‘Pet’, $subcategory = ‘Dog’, $ssubcategory = ‘pug’

**-Expected output:** All the items in database which the data in ProductCategory1 column equals to ‘Pet’ and the data in  ProductCategory2 column equals to ‘Dog’ and the data in  ProductCategory3 column equals to ‘pug’ will be displayed on the listings.php page. 

**-Actual output:** All pug dogs that under the Pet category are listed on the listings.php page.

**Results:** all 3 unit tests pass successfully on the local server; however, neither can pass the travis. The reason is that there are some tiny issues on the travis configuration at this point.


### SPRINT 4

**_Acceptance test to be able to edit user profile US #1:_**

**Test Description:** To test if the user is able to edit profile correctly. 

**Test input:**	      $userName = 'neel' 
                      $address = '123 St catherine' 
                      $phoneNumber = '5146541232'

**Expected output:**	The input value should match the value getting saved 

**Actual output:**	  The function actually saves the input correctly into database which matches the expected output. 

**Result:** The edit profile function passes the unit test. 

**_Acceptance test for single item page US #3:_**

**Test Description:** To test if the item’s name, description, price, seller, location and picture is displayed along with the seller’s user name and profile picture.

**Test input:** The user first click on the Listings tab from the Home page. Then, the user clicks on an item displayed on that page.

**Expected output:** By clicking on an item form the listings page, the user should be directed to a new page that displays the item’s name, price, seller’s name, seller’s profile picture and location.

**Actual output:** When clicking on a item, the user is directed to a new page that displays the item’s name, price, picture, seller’s name, seller’s profile picture picture and location. 

**Results:** This test passes since the expected output matches the actual output. 


**_Acceptance test for user login:_**  
 
**Test Description:** To test if the login function correctly decides whether the input email address matches the input password and whether the input email address is already registered.

**Test input:**	      $inputName = 'wilsonluyongtang@gmail.com; $inputPwd = 'Abc123456!'

**Expected output:**	The function should return false since the input email address doesn’t exist in the database (i.e. the email address is not registered).

**Actual output:**	  The function actually returned false which matches the expected output.

**Result:**          The login function passes the unit test.   
 

**_Acceptance test for the Search bar US #4_**
[US Description](https://github.com/Luigi1000/SOEN-341_Project_Team-A/wiki/Sprint-4)


**Test description:** As a user the system should be able to allow searching of items based on the keywords that user has entered in the search bar, and also based on the main category and city name or province.

In order to pass this acceptance test, 1 unit test must be run first and pass successfully.

unit test (SearchbarTest):

**-Test input:** $item = ‘dog’, $ads = ‘Pet’, $city = ‘Quebec’

**-Expected output:** All the items in database which the data either in ProductName or ProductDetail column contains the keyword ‘dog’ and the data in ProductCategory1 column equals to ‘Pet’ and the data in Province column equals to ‘Quebec’ will be displayed on the listings.php page. 

**-Actual output:** All kinds of dogs that in Quebec province are listed on the listings.php page.

**-Results:** the unit test passed successfully on the local server; however, it can not pass the travis. The reason is that there are some tiny issues on the travis configuration at this point.

### SPRINT 5

**_Acceptance test for Sorting highest to lowest US#2_**

Test description: 
To test whether a user is able to sort the listings items in descending order in terms of price (from highest to lowest price) on the listings.php page.

In order to pass the acceptance test of this user story, one unit test must be run first and pass successfully.
unit test (SortByTest):

-Test input: $input = ‘priceDesc’ (to call the appropriate method)

-Expected output: All the items output by the method should be displayed in descending order in terms of price (i.e. the price of the following item should be not higher than that of the preceding item).

-Actual output: The price of the first item was not lower than that of the second item, which matched the expected output.

Results: The actual output matched the expected output which means the unit test was passed on the Travis UI. The user should accept this feature (issue #134).

**_Acceptance test for Sorting lowest to higesht US#2_**

Test description: 
To test whether a user is allowed to sort the listings items in ascending order in terms of price (from lowest to highest price) on the listings.php page.
In order to pass the acceptance test of this user story, one unit test must be run first and pass successfully.
unit test (SortByTest):

-Test input: $input = ‘priceAsc’ (to call the appropriate method)

-Expected output: All the items output by the method should be displayed in ascending order in terms of price (i.e. the price of the following item should be not lower than that of the preceding item). 

-Actual output: The price of the first item was not higher than that of the second item, which matched the expected output.

Results: The actual output matched the expected output which means the unit test was passed on the Travis UI. The user should accept this feature (issue #135)

**_Acceptance test for Sorting new to old US#3_**

Test description: 
To test whether a user is able to sort the listings items based on the publish date (the item published latest is displayed first) on the listings.php page.
In order to pass the acceptance test of this user story, one unit test must be run first and pass successfully.
unit test (SortByTest):
-Test input: $input = ‘dateDesc’ (to call the appropriate method)
-Expected output: All the items output by the method should be displayed following the order such that the item published latest is displayed first. 
-Actual output: The publish date of the first item was not earlier than that of the second item, which matched the expected output.
Results: The actual output matched the expected output which means the unit test was passed on the Travis UI. The user should accept this feature (issue #136).

**_Acceptance test for Sorting old to new US#3_**

Test description: 
To test whether a user is able to sort the listings items based on the publish date (the item published earliest is displayed first) on the listings.php page.
In order to pass the acceptance test of this user story, one unit test must be run first and pass successfully.
unit test (SortByTest):
-Test input: $input = ‘dateAsc’ (to call the appropriate method)
-Expected output: All the items output by the method should be displayed following the order such that the item published earliest is displayed first. 
-Actual output: The publish date of the first item was not later than that of the second item, which matched the expected output.
Results: The actual output matched the expected output which means the unit test was passed on the Travis UI. The user should accept this feature (issue #137).






   

