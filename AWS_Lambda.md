# AWS Lambda
AWS is a cloud computer platform from Amazon.

AWS Lambda is a serverless compute service.  
So we don't have to worry about how our program runs on the cloud, but just let it happen and let the AWS take care of resources allocation, performance, dynamic scaling, etc.  

Under AWS Lambda, AWS offers two schemes of compute:
1. AWS Functions:  
Functions runs on the cloud, scales depending on the demands, stays active for 15 minutes till last active.
2. AWS MicroVM:  
A fixed, isolated compute environment, stays active for 8 hours till last active where we can run our programs in it.  
The server scales with generally the memory-to-core ratio being at 2:1. It starts with 2GB-Ram/1vCPU.

AWS Lambda Functions works best for short-lived, event drivern stateless compute like API requests. 

Difference between lambda and EC2?  
The primary difference lambda and EC2 is the persistence nature.  
Though we have 15 minutes/8 hours for our lambda, it is still bound to time where it will take a cold start, if invoked after this time period. But in the case of EC2, we are rented a piece of the computer for us alone. Unless we stop the service, we can use it as we want. No time bound nature.

The difference between lambda and EC2 is more like difference between airbnb and rental house.

## Event/Context

### What is event?
When a lambda function is invoked, **event** is the information about why/how the event is invoked.    
**Context** is the information about the invocation itself.

Event contains the input. Context contains the summary of the invocation.

## CloudWatch
AWS takes care of running our lambda function/code in the cloud when invoked.  
To monitor the traffic, requests, errors, AWS has a monitoring system called **CloudWatch**.

## Configuration
Configuration of AWS lambda code defines how the code should run on the cloud.  
Few configuration settings of AWS lambda are:
1. Runtime: Environment for the code.
2. Memory: Amount of memory the program gets.
3. Timeout: Maximum amount of time a code can run when invoked.
4. Architecture: Choice between x86 or ARM.


## Hands-on
This section is to try out AWS lambda function.
First, we need to sign in to AWS.  
Then go to AWS lambda.

The console of AWS lambda looks like this: 
![AWS Lambda Console](images/Screenshot%202026-09-19%20at%2013.27.24.png)

When pressed "Create a function", we see this page:
![AWS Lambda Function Page](images/Screenshot%202026-09-19%20at%2013.29.01.png)
After giving the function its name and its runtime environment, clicking "Create new function" creates the function on AWS Lambda for us. 

When the function is created, it prompts us if we wants to use VSCode as our editor for the lambda function code.  
Which means, our AWS lambda function runs on AWS lambda, VSCode is our editor and after manipulating the code, we can simply hit "Deploy" on our editor and the changes will be implemented on the cloud.  
This requires programs to install like AWS CLI, etc, to bridge between VSCode and AWS Lambda.  
After this, we can see the IDE setup on our VSCode.

![AWS Lambda on VSCode](/images/Screenshot%202026-09-19%20at%2013.37.09.png)

The AWS Lambda created a template file for us which has a template lambda function in it.

Let's change this and see how it works.  
We can also edit our code on the console itself. This is the example of code on console which has our new code in it.

![AWS Lambda Console Code](/images/Screenshot%202026-09-19%20at%2013.49.23.png)

The python code is:
```python
import json
import logging

logger = logging.getLogger()
logger.setLevel(logging.INFO)

def lambda_handler(event, context):
    
    # Get the length and width parameters from the event object. The 
    # runtime converts the event object to a Python dictionary
    length = event['length']
    width = event['width']
    
    area = calculate_area(length, width)
    print(f"The area is {area}")
        
    logger.info(f"CloudWatch logs group: {context.log_group_name}")
    
    # return the calculated area as a JSON string
    data = {"area": area}
    return json.dumps(data)
    
def calculate_area(length, width):
    return length*width
```

This is an example code which does a simple function of calculating the area for the given length and width.
This code expects the inputs comes in the form of JSON, takes in the values of length and width from the event, displays and returns the area value.

Now we press "Test" to test our lambda function.
![Lambda Test Console](images/Screenshot%202026-09-19%20at%2013.51.12.png)

The test event asks for the input. We enter our desired values, say length as 10, width as 20, we can either save this test event after naming it, or test it right away.

When I hit "Test", the output looks like this:
![AWS Lambda TestRun](images/Screenshot%202026-09-19%20at%2013.53.55.png)

The output shows the status, response, memory used, etc.

Each lambda handler trigger is given a label called "RequestID" where we can track and monitor it.

This is how we can test our lambda handlers.

Say we want to monitor our CloudWatch logs, we can go to "CloudWatch" and under log management, we can track our log of our function.
![AWS CloudWatch Log](images/Screenshot%202026-09-19%20at%2013.59.32.png)

This is how a basic AWS lambda function is created, ran and tested.

