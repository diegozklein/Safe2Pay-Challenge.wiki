Welcome to the Safe2Pay-Challenge wiki!

BDD Scenarios:

### Create a user
- Given I sent a valid HTTP request to /user/create endpoint
- When I receive a response from the API
- Then I receive a status code 200 in the response body

### Delete a user
- Given I sent a valid HTTP request to /user/:id endpoint
 > The request has to be a DELETE
 >> :id is the id of the user I want to delete
- When I receive a response from the API
- Then I receive a status code 200 in the response body