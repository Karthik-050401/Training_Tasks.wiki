# Flask
Flask is an API framework, just like FastAPI.  
Flask is a more minimal API framework compared to FastAPI.  

Example:  
Flask doesn't have models and validation like FastAPI has (pydantic).  

Conceptually, while fastapi is feature rich and easy to implement, the framework is quite fixed.  
On the other hand, flask is minimal, more work to the developer, but gives lower level access to the developer, making it easier to customise for the developer's choice. 

Otherwise, the underlying concept between both Flask and FastAPI is the same.

## Routing
Routing in Flask is similar to routing in FastAPI.  

While routes in FastAPI looks like:
```python
@app.get()
@app.post()
```

Routes in Flask looks like: 
```python
@app.route()
```

Routes in flask is set to get as default.  
If we want other http methods like post or delete, we pass that as argument called **"methods"**.

```python
@app.route("/url", method=["GET"])
```

## Validation
While fastapi have pydantic modules to work together, flask doesn't have modules like that to work with.  
Hence all the validation is done manually by the developer.  
Say if the value named age should exist in the body of the request json and it should be more than 18, it goes something like: 

```python
data = request.get_json()
if not data:
    return jsonify({"error": "JSON Required"}), 400
if age not in data:
    return jsonify({"error": "Age variable not found"}), 400
if not isinstance(data[age], int):
    return jsonify({"error": "Age variable type mismatch"}), 400
if data[age] <= 18:
    return jsonify({"error": "Age variable should be greater than 18"}), 400
```

As you can see, the validation is quite manual. While fastapi had helpful modules like BaseModel to check for the right data, this is more on to the developer.

## Error Handling
Similar to validation, flask doesn't have modules like HTTPException which handles the error handling smoothly for the developer.

The error handling is done using a module called **abort**.

```python
if condition_fails:
    abort(status_code)
```

If we want to customise the way we want to handle the abort, we can edit the errorhandler function. It looks something like this:
```python
@app.errorhandler(status_code)
def handle_status_code(error):
    return {"error": "Error messsage"}, 404
```