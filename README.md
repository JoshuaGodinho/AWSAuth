# TaskPilot

**Serverless Task Manager on AWS**

A full-stack to-do app with a React front end and a serverless Express API on AWS Lambda, backed by DynamoDB.

## Business problem
Small teams and side projects need simple internal tools, but running and patching servers for an app that's idle most of the day wastes money and time.

## The problem
Build a task manager that supports create, read, update and delete, costs close to nothing when nobody is using it, and scales automatically when people are.

## The solution
- **API:** an Express app (`api/`) wrapped with `serverless-http`, so the same code runs locally and as an **AWS Lambda** function behind **API Gateway**.
- **Storage:** tasks live in a **DynamoDB** `Tasks` table, accessed with the AWS SDK v3 document client (scan, put, update, delete).
- **Front end:** a React app (`amplify-demo-app/`) with Material UI in dark mode, using Axios to call the API, hosted with **AWS Amplify**.

## Impact
- Pay-per-request compute and storage, so idle cost is near zero.
- No servers to patch; Lambda and DynamoDB scale with traffic on their own.
- The same pattern is a reusable template for other small internal tools.

## Tech stack
React, Material UI, Axios, Node.js, Express, serverless-http, AWS Lambda, API Gateway, DynamoDB, AWS Amplify

## How to run locally
```bash
# API (needs AWS credentials with access to a DynamoDB table named "Tasks" in us-west-1)
npm install
DEVELOPMENT=true node api/index.js     # http://localhost:3001

# Front end
cd amplify-demo-app
npm install
npm start
```
Set `API_URL` in `amplify-demo-app/src/utils.js` to your local or deployed API.
