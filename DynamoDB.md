# DynamoDB
Before talking about DynamoDB, we should talk about relational database, SQL and NoSQL.

### Relational database
A database is an organized collection of structured information or data stored electronically in a computer system.  
**Relational database** is a kind of database where data is stored in structured tables and connections can be established between tables.

## SQL
SQL(Structured Query Language) is a language to communicate with relational databases.  
Example:  
Say we have two tables, user and orders.

Say the User table looks like this:  
```sql
user_id         Name            age  
1               Sachin          30  
2               Virat           40  
3               Dhoni           35   
```

Let Order table looks like this:  
```sql
order_id        user_id         order_product       order_price
432             1               Pizza               300
512             3               Burger              250
123             2               Pasta               200
```

Now these are two different tables. But as you can notice, we can relate these two tables by the user_id.  
So we can say that the two tables are related by user_id.

## NoSQL
SQL means database that doesn't use relational/table model.  
The full form for NoSQL generally means **"Not only SQL"**.  
NoSQL can use other forms of models like document, key-value, etc.

In our case, dynamoDB uses key-value database model.

Example:
```python
{
    "user_id": "123",
    "name": "Gambhir",
    "age": 18,
    "orders": [
        {
            "product": "Keyboard",
            "price": 5000
        },
        {
            "product": "Mouse",
            "price": 2000
        }
    ]
}
```

## NoSQL Modelling
NoSQL modelling is deciding how to structure and store your data in a NoSQL database.  
It is the process of designing how the data is stored, related, and accessed in non-related database so that it performs well at scale.  

A document model might looks like:  

```json
{
  "order_id": "123",
  "customer_id": "u456",
  "order_date": "2025-01-01",
  "items": [
    { "product_id": "p1", "name": "Keyboard", "price": 50, "qty": 1 },
    { "product_id": "p2", "name": "Mouse", "price": 25, "qty": 2 }
  ],
  "total": 100
}
```

## Partition Keys
A partition key in DynamoDB is the attribute DynamoDB uses to identify an item and determine where that item is stored internally.

The reason why its called **"partition keys"** is because dynamoDB distributes data across multiple partitions.

DynamoDB generally hashes them while storing.

When partition key is the only key, the partition key should be unique. This is because DynamoDB refers to a particular item through the partition key.

If partition key isn't unique, we can solve this issue using another key called **sort keys**.

## Sort Keys
If partition key isn't unique, we can introduce sort keys. Now the combination between partition keys and sort keys acts as the primary key for the database.  
(partition key, sort keys) acts as a key.

## Access Patterns
Access patterns is a specific way a application needs to read, write or query data.  
The access patterns determines how the dynamoDB table is designed based on how the data is accessed.

We can list out all the ways we access our data, then start to design the tables according to that.

## Operations
We can perform several operation on the database. The following are the example for it:  

We can use python to perform operation on the database we have.  
The below code is an example of an operation:

```python
import boto3

dynamodb = boto3.resource("dynamodb")

table = dynamodb.Table("Users")

table.put_item(
    Item={
        "user_id": "101",
        "name": "Sachin",
        "age": 30
    }
)
```

Boto3 is AWS's official Software Development Kit (SDK) for Python.  
We create an instance of boto3 for dynamodb, create a table for it and put an item inside using "put_item" function.

We can replace put_item with get_item, update_item and delete_item for get, update and delete operation.

We can use .query() and .scan() for query and scan operation.

This example function can sit inside lambda function to invoke when called and perform on AWS, functioning like a serverless code.

