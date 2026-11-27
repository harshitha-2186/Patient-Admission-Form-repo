# Patient Admission Form (Serverless)

A serverless patient admission form built on AWS. The form data goes from the browser to a database without any server to manage.

## Architecture
```
HTML/CSS/JS form → API Gateway → AWS Lambda → DynamoDB
```

## Features
- Simple admission form (HTML, CSS, JavaScript)
- REST API created with Amazon API Gateway
- Lambda function (Python) validates and saves each record
- Records stored in a DynamoDB table

## AWS Services Used
- Amazon API Gateway
- AWS Lambda
- Amazon DynamoDB
- AWS IAM (permissions)

## How It Works
1. The user fills in the form and clicks Submit.
2. JavaScript sends the data to the API Gateway endpoint.
3. API Gateway triggers the Lambda function.
4. Lambda saves the data in DynamoDB and returns a success message.

## Author
**Harshitha KV**, AWS Cloud Computing Intern
