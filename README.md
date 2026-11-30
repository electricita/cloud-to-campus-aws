# Syllabus Mapper — Know Your Lab

> Connecting what engineering students study to equipment already in their college.

Built for Tier-2/3 college students in India who don't know what's available in their own labs.

## Live Demo
https://d72d9yosoougt.cloudfront.net

## Architecture
- **Frontend**: Static HTML/CSS/JS → S3 + CloudFront
- **Backend**: AWS Lambda (Python 3.12) + API Gateway HTTP API
- **Database**: DynamoDB (Subjects + Equipment tables)
- **Region**: ap-southeast-2

## API Endpoints
| Method | Path | Description |
|--------|------|-------------|
| GET | /subjects | List all subjects |
| GET | /plan?subjectId={id} | Get equipment plan for a subject |

## Setup
1. Create DynamoDB tables `Subjects` and `Equipment`, seed with `data/subjects.json` and `data/equipment.json`
2. Deploy `backend/lambda_function.py` as a Lambda function (Python 3.12, handler: `lambda_function.lambda_handler`)
3. Create an API Gateway HTTP API, wire `GET /subjects` and `GET /plan` to the Lambda
4. Upload `frontend/index.html` to an S3 bucket configured for static website hosting
5. Create a CloudFront distribution pointing to the S3 bucket

## Features
- 📚 Maps syllabus topics to real lab equipment
- 🎯 Three learning levels: Survive / Industry-Ready / Go Deep
- 💻 Free home practice tools for every skill
- 🇮🇳 Hindi / English toggle
