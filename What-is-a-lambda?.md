A lambda is a building block in the serverless architecture world.
It should be used when the provider has no native way of solving your problem.

A lambda is a nothing more than a function that takes two arguments.

* `event` - The payload which can be processed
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

## Creating a lambda function through CDK

```python
from pathlib import Path

from aws_cdk import Stack
from aws_cdk import aws_lambda as lambda_
from constructs import Construct


class CustomerServiceStack(Stack):
    def __init__(self, scope: Construct, construct_id: str, **kwargs) -> None:
        super().__init__(scope, construct_id, **kwargs)

        fn = lambda_.Function(
            scope=self,
            id="UserFunction",
            code=lambda_.Code.from_asset(str(Path(__file__).parent / "lambdas")),
            handler="user.handler",
            runtime=lambda_.Runtime.PYTHON_3_9,
        )
```

The in the most basic form the lambda takes three arguments besides its default construct arguments.

* `code` - This parameter is the folder which gets zipped up and uploaded to S3 in order to store the code for execution
* `handler` - Tells the lambda which file to use and which function to execute
* `runtime` - Specifies the runtime of the lambda