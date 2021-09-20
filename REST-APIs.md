# REST API Documentation
## * API Used in the Project
1. FDC (FoodData Central) API
The FDC API provides nutrition results from the scanned product.
2. Firebase Storage API
The Firebase API enables us to save nutrition result data to database and could be retrieved later as customer history search.
3. Firebase Authentication API
## * Guidence for API Usage
1. FDC REST API allows both GET and POST method. The API returns a JSON file with a nested structure (JSON array within JSON file). There are 4 endpoints in the API. 
* /food let you search one single food by providing the FDC ID of the food (only support GET method);
* /foods let you search multiple foods by using FDC IDs (support both GET and POST);
* /foods/list let you retrieve list of foods (no inputs, support both GET and POST);
* /foods/search let you search for a specific food. This endpoint lets you pass product name, FDC ID, GTIN/UPC number, etc. (support both GET and POST)
2. Firebase Storage API & Authentication API
Both of these API are using the same API from firebase web app. By using firebase authentication service and database, we are able to create a UID for each user as his/hers identification in backend and database. User scan history will be saved under their uid.