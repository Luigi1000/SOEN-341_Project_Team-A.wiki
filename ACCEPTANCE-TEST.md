 ## ACCEPTANCE TEST FOR USER STORIES 

### SPRINT 4


 US #4 [Searching of items based on the keywords](https://github.com/Luigi1000/SOEN-341_Project_Team-A/pull/126)


Test description: As a user the system should be able to allow searching of items based on the keywords that user has entered in the search bar, and also based on the main category and city name or province.

In order to pass this acceptance test, 1 unit test must be run first and pass successfully.

unit test (SearchbarTest):
-Test input: $item = ‘dog’, $ads = ‘Pet’, $city = ‘Quebec’

-Expected output: All the items in database which the data either in ProductName or ProductDetail column contains the keyword ‘dog’ and the data in ProductCategory1 column equals to ‘Pet’ and the data in Province column equals to ‘Quebec’ will be displayed on the listings.php page. 

-Actual output: All kinds of dogs that in Quebec province are listed on the listings.php page.
Results: the unit test passed successfully on the local server; however, it can not pass the travis. The reason is that there are some tiny issues on the travis configuration at this point.

