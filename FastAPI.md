# FastAPI
FastAPI is a API framework used to create our own APIs.  
It has the premade tools and framework to build API, making it easier for backend devs to make APIs instead of building one from scratch.

## Routing
One of the functions of API is to receive the requests and send it to the right function/program to run.  
The process of directing the request to the right function/program is called **routing**.

## Models
When data is sent through request/response, we may need to know what we are sharing.  
Basically, we need a definition on the variables and its data types of the data passed during request/response.  
This definition is known as **models**.

## Validation
Once we fix the models, the act of checking if the data fits in the model is known as **validation**.  
Validation happens on:
1. Type
2. Fields
3. Value Constraints
4. Query Parameters

Both models and validation is to make sure the right kind of data comes to the function which processes the requests, so that they don't end up with mismatched kinds.

## Errors
Errors are situations when the request isn't fulfilled.  
On an ideal request/response cycle, the data shared has the right type, right values, falling within the constraints and having all the right variables expected by the function.  
If the request fails in any one of the these, it will end up with an **error**.

## OpenAPI
As we build the API, we would require documentation to keep track of what each functions do and the models of the data shared in the API.  
OpenAI is a standard for describing the HTTP API in a machine-readable way.

Who generates this description?  
FastAPI can automatically generate this description.

## Implementation
Let's implement a simple code on FastAPI to showcase all the above concepts.  
The code is to create and read user's ID and their name.

```python
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel, Field


app = FastAPI()

class User(BaseModel):
    name: str
    age: int = Field(ge=18)


users = {}

@app.post("/users")
def create_user(user: User):
    user_id = len(users) + 1

    users[user_id] = user

    return {
        "id": user_id,
        "user": user
    }

@app.get("/users/{user_id}")
def get_user(user_id: int):

    if user_id not in users:
        raise HTTPException(
            status_code=404,
            detail="User not found"
        )

    return {
        "id": user_id,
        "user": users[user_id]
    }
```

Explanation of the code:  


```python
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel, Field
```
FastAPI and HTTPException are classes of the module "fastapi" where FastAPI handles the api requests and HTTPException handles errors in the requests.  
The classes BaseModel and Field handles models and validation of the data.

```python
app = FastAPI()
```
Now app is an instance of the FastAPI.

```python
@app.post("/users")
def create_user(user: User):
    user_id = len(users) + 1

    users[user_id] = user

    return {
        "id": user_id,
        "user": user
    }
```
The above code is an example of routing.  
It basically means if the requests asks for "POST /users", route it to the function called "create_user()".

@ in python is called a decorator.  
It basically means, it passes the function below the line as an argument to its class.  
In this case, when "POST /users" is requested, the instance "app" takes in the function "create_function" as an argument and passes to the class app.post().  

```python
class User(BaseModel):
    name: str
    age: int = Field(ge=18)
```
This is an example of models.  
This defines the expected data's names, values types and their constraints.  

The above code means that the object User should have a string variable called "name" and a int variable called "age".   
It also adds a constraint on age saying the value of int should be greater than or equal to 18.

```python
@app.get("/users/{user_id}")
def get_user(user_id: int):

    if user_id not in users:
        raise HTTPException(
            status_code=404,
            detail="User not found"
        )

    return {
        "id": user_id,
        "user": users[user_id]
    }
```

The above function runs when the request asks for user details of the user with user's Id as user_id.  
The function checks if the user_id exists inside the users database. If it doesn't exists, it raises an exception stating that the resource doesn't exist.  
Or else, the details of the user is returned in the form of json.

**Now to check for openAPI.**  
To check for the generated openAPI. We should run this fastapi.  
The command to run this python file on dev mode is  
fastapi dev [file name].  

After finding the localhost server running this api file, if we go to the openapi file (located in http://127.0.0.1:8000/openapi.json), we find this.

```json
{
  "openapi": "3.1.0",
  "info": {
    "title": "FastAPI",
    "version": "0.1.0"
  },
  "paths": {
    "/users": {
      "post": {
        "summary": "Create User",
        "operationId": "create_user_users_post",
        "requestBody": {
          "content": {
            "application/json": {
              "schema": {
                "$ref": "#/components/schemas/User"
              }
            }
          },
          "required": true
        },
        "responses": {
          "200": {
            "description": "Successful Response",
            "content": {
              "application/json": {
                "schema": {

                }
              }
            }
          },
          "422": {
            "description": "Validation Error",
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/HTTPValidationError"
                }
              }
            }
          }
        }
      }
    },
    "/users/{user_id}": {
      "get": {
        "summary": "Get User",
        "operationId": "get_user_users__user_id__get",
        "parameters": [
          {
            "name": "user_id",
            "in": "path",
            "required": true,
            "schema": {
              "type": "integer",
              "title": "User Id"
            }
          }
        ],
        "responses": {
          "200": {
            "description": "Successful Response",
            "content": {
              "application/json": {
                "schema": {

                }
              }
            }
          },
          "422": {
            "description": "Validation Error",
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/HTTPValidationError"
                }
              }
            }
          }
        }
      }
    }
  },
  "components": {
    "schemas": {
      "HTTPValidationError": {
        "properties": {
          "detail": {
            "items": {
              "$ref": "#/components/schemas/ValidationError"
            },
            "type": "array",
            "title": "Detail"
          }
        },
        "type": "object",
        "title": "HTTPValidationError"
      },
      "User": {
        "properties": {
          "name": {
            "type": "string",
            "title": "Name"
          },
          "age": {
            "type": "integer",
            "minimum": 18,
            "title": "Age"
          }
        },
        "type": "object",
        "required": [
          "name",
          "age"
        ],
        "title": "User"
      },
      "ValidationError": {
        "properties": {
          "loc": {
            "items": {
              "anyOf": [
                {
                  "type": "string"
                },
                {
                  "type": "integer"
                }
              ]
            },
            "type": "array",
            "title": "Location"
          },
          "msg": {
            "type": "string",
            "title": "Message"
          },
          "type": {
            "type": "string",
            "title": "Error Type"
          },
          "input": {
            "title": "Input"
          },
          "ctx": {
            "type": "object",
            "title": "Context"
          }
        },
        "type": "object",
        "required": [
          "loc",
          "msg",
          "type"
        ],
        "title": "ValidationError"
      }
    }
  }
}
```

This is the automatic description about the api generated by fastapi.

This simple code explains each one of the above concepts clearly. 