A lambda is a building block in the serverless architecture world.
It should be used when the provider has no native way of solving your problem.

A lambda is a nothing more than a function that takes two arguments.

* `event` - The payload of which should be processed
* `context` - Information about configuration and metadata of the lambda

In its simplest form a lambda can look like this:
```python
def handler(event, context):
    return True
```

If we want to access the contents of a event that gets passed to a lambda, we have to access the dict accoringly.
Suppose we get an `event` which contains the field `message`. This is how we would access it:
```python
def handler(event, context):
    print(event["message"])
    return True
```