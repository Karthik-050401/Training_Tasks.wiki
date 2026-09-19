# API Gateway
Amazon API Gateway is a fully managed AWS service enabling developers to create, publish, maintain, monitor, and secure APIs at any scale.  
In this service, we can connect the HTTP request to its lambda functions.  
Let's create a new API on this API gateway.  
From the API Gateway, we have an option of creating HTTP API, REST API or WebSocket API.

![API Gateway Options](images/Screenshot%202026-09-20%20at%2004.00.02.png)

Let's create the new API with the name "testingAPI".  

![API Gateway Console](images/Screenshot%202026-09-20%20at%2004.02.41.png)

## CRUD Routes
We can create the routing between REST API request to our existing lambda functions.  
The "Create method" page looks something like this:  
![Create Method Page](images/Screenshot%202026-09-20%20at%2004.06.20.png)

Since we opt for "Lambda Function" to be integrate with our API gateway, we add our existing lambda function.  
Each lambda function a unique identifier known as **ARN**.  
We integrate the lambda function to the API Gateway using this ARN value.  

![API Gateway](images/Screenshot%202026-09-20%20at%2004.14.50.png)

![API Gateway Method](images/Screenshot%202026-09-20%20at%2004.19.25.png)

As the console shows, the client is connected to the given lambda function when called "GET /".  

This is an example of CRUD routes.  
Similarly, we can connect the client with other lambda functions when used other methods like POST, DELETE, etc.  

## Proxy integrations
When the client makes a request with a json body, AWS API Gateway converts that into a form where all the services can easily access.  
Example:  
Lambda function expects the parameter "event" to contain all the information about the invocation.  
So the API gateway generally converts the request json body to a form where other components of the backend can easily understand and access.  
This is the default behaviour of API gateway.  But what if we don't want this behaviour.  
That is called proxy integration. It is to let the request call as it is, and obtaining information from that.  
How do lambda functions use this raw requests?  
In the request, the values sent through the JSON is generally stored under a key called **"Query String Parameter"**.  

The code can go like:
```python
    params = event.get("queryStringParameters") or {}
    length = int(params["length"])
    width = int(params["width"])
```

The lambda function has to obtain information about the request from the raw HTTP request.

## CORS
As we covered separately under HTML Fundamentals and security, CORS is a security mechanism of the mechanism to allow requests from different origins.  
Basically, our API will hold poster outside the door of API on which has the list of origins, acceptable for our API gateway.  

### CORS in API Gateway
How to mention all the origin allowed by our API gateway to have access to our resources?  
We mention those list to our API gateway under "Access-Control-Allow-Origin".

In our "/" section of the API Gateway, press "Enable CORS".

![Enable CORS](images/Screenshot%202026-09-20%20at%2004.41.35.png)

Once we enter the CORS section, we are given the portion where we can include our origins which are allowed to have CORS with.

![CORS Section](images/Screenshot%202026-09-20%20at%2004.42.27.png)