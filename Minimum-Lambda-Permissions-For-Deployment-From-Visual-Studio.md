Deployment needs an execution role and the programmatic user needs certain permissions.

# Execution Role

1. Create a role with the AWSLambdaBasicExecutionRole policy.

# Programmatic User Permissions

1. This is the minimum policy required for deployment from Visual Studio.
    ```
    {
        "Version": "2012-10-17",
        "Statement": [
            {
                "Sid": "VisualEditor0",
                "Effect": "Allow",
                "Action": [
                    "lambda:CreateFunction",
                    "iam:PassRole",
                    "lambda:GetFunctionConfiguration",
                    "lambda:UpdateFunctionCode"
                ],
                "Resource": [
                    "arn:aws:iam::748209819571:role/LambdaFunctionRole",
                    "arn:aws:lambda:ca-central-1:748209819571:function:*"
                ]
            },
            {
                "Sid": "VisualEditor1",
                "Effect": "Allow",
                "Action": "lambda:ListEventSourceMappings",
                "Resource": "*"
            }
        ]
    }
    ```