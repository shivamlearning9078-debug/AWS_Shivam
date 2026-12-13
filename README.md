# AWS Deployment -- DevOps Assignment

## Project

Flask backend and Express frontend deployed on AWS in three
configurations: 1. Single EC2 instance. 2. Separate frontend and backend
EC2 instances. 3. Docker containers using Amazon ECR, Amazon ECS and VPC
networking.

## Candidate

Shivam

## GitHub repository

https://github.com/shivamlearning9078-debug/AWS_Shivam

## Project components

-   `backend/` -- Flask API application.
-   `frontend/` -- Express frontend and static web page.
-   `screenshots/` -- evidence images supplied for the assignment.
-   `documentation/AWS_Shivam_Assignment_Report.docx` --
    screenshot-based deployment report.

## Local application ports

-   Express frontend: `3000`
-   Flask backend: `5000`

## Environment configuration

The frontend uses `BACKEND_URL` to locate the Flask backend. Set it to
the backend private address for a two-instance deployment, or to the
backend container address appropriate to the ECS task networking design.

Example:

``` bash
export BACKEND_URL=http://BACKEND_PRIVATE_IP:5000
```

Do not commit credentials, `.env` files containing secrets, AWS access
keys, or EC2 private key files.

## Docker build commands

From the repository root:

``` bash
docker build -t shivam-flask-backend:1.0 ./backend
docker build -t shivam-express-frontend:1.0 ./frontend
docker images
```

## Amazon ECR

Create private repositories named: - `shivam-flask-backend` -
`shivam-express-frontend`

Authenticate Docker to ECR using AWS CLI, then tag and push the images.
Replace `AWS_ACCOUNT_ID` and `AWS_REGION` with the actual values from
your account:

``` bash
aws ecr get-login-password --region AWS_REGION | docker login --username AWS --password-stdin AWS_ACCOUNT_ID.dkr.ecr.AWS_REGION.amazonaws.com

docker tag shivam-flask-backend:1.0 AWS_ACCOUNT_ID.dkr.ecr.AWS_REGION.amazonaws.com/shivam-flask-backend:1.0
docker push AWS_ACCOUNT_ID.dkr.ecr.AWS_REGION.amazonaws.com/shivam-flask-backend:1.0

docker tag shivam-express-frontend:1.0 AWS_ACCOUNT_ID.dkr.ecr.AWS_REGION.amazonaws.com/shivam-express-frontend:1.0
docker push AWS_ACCOUNT_ID.dkr.ecr.AWS_REGION.amazonaws.com/shivam-express-frontend:1.0
```

## Evidence included

The supplied screenshot archive contains evidence for: - AWS account
setup, MFA and billing budget. - Single EC2 application and
Flask/Gunicorn health checks. - Two EC2 instances and their
frontend/backend security group rules. - Backend and frontend Docker
image builds. - ECR repositories and image tags. - ECS cluster, task
definition with two containers, and service creation.

## Items to verify before final submission

The screenshots supplied do **not** conclusively prove all final
acceptance criteria. Add genuine evidence for: 1. A successful request
from the frontend EC2 instance to the backend EC2 private IP. 2. Both
systemd services (or Docker Compose) configured and running. 3. ECS
service in steady state with at least one running task. 4. ECS task VPC,
subnet, security group and network configuration. 5. Successful
browser/form test using the ECS public endpoint. 6. Exact, tested
application URLs in the Word report.

Do not describe these items as completed until they have been deployed
and verified.

## Screenshot report

See `AWS_Shivam_Assignment_Report.docx` for the supplied screenshots,
captions, explanations and remaining evidence checklist.

## Security and cost precautions

-   Never include `.pem` private keys, AWS credentials, access keys,
    secret tokens or secret `.env` files in the repository or submission
    ZIP.
-   Exclude `.git`, `node_modules`, virtual environments, temporary
    archives and build caches from the final ZIP unless specifically
    required.
-   Stop EC2 instances and ECS/Fargate tasks when testing is finished.
    Review EBS, public IPv4, ECR and other AWS charges.
