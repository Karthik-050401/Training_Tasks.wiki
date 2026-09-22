# Serverless Integration
This documentation is to explain how the serverless integration between API gateway, lambda function and dynamoDB was constructed.

## The design
The goal of this project is to create a very simple application connecting 
1. API Gateway
2. Lambda function
3. DynamoDB

### API Design
We are going to build a CRUD application.  
The following API calls are all we are interested in.
1. POST /users
2. GET /users/{user_id}
3. PUT /users/{user_id}
4. DELETE /users/{user_id}

API gateway takes care of 
- accepting API requests
- routing it to the lambda function
- handling errors

### Lambda Function Design
I have assigned a lambda function for each API call.
The lambda function takes care of:
1. Reading the JSON body of the API request.
2. According to the method, manipulating the data in our database.
3. Post database query, returning the response of the process back to the client.

### DynamoDB 