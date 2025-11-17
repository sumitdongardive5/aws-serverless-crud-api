# AWS Serverless REST API (Lambda + API Gateway + DynamoDB)

## Overview
Simple Serverless project demonstrating a REST API built using AWS Lambda, API Gateway and DynamoDB. Ideal for a GitHub portfolio to show cloud skills and infrastructure-as-code (AWS SAM).

## What this repo contains
- `template.yaml` — AWS SAM template (defines Lambda, API Gateway, DynamoDB)
- `lambda_function.py` — Example Python Lambda handler for CRUD operations
- `requirements.txt` — Python dependencies (if any)
- `sample_event.json` — Example event to test the Lambda locally
- `README.md` — This file

## How to deploy (high level)
1. Install AWS SAM CLI (https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/what-is-sam.html)
2. Build the application:
   ```bash
   sam build
   ```
3. Deploy (guided):
   ```bash
   sam deploy --guided
   ```
4. After deployment you'll get an API endpoint URL. Use it to call the CRUD endpoints.

## Features demonstrated
- AWS SAM (infrastructure as code)
- Lambda function in Python
- API Gateway REST endpoints
- DynamoDB table for persistence
- Local testing with SAM
