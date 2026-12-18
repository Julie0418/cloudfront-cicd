# Node.js API on AWS ECS with CI/CD

A Node.js/Express REST API for item management, containerized and deployed to AWS ECS Fargate with a fully automated CI/CD pipeline and infrastructure as code.

## API
CRUD endpoints for items: `GET /items`, `POST /items`, `PUT /items/:id`, `DELETE /items/:id`

## Architecture
- **Application:** Node.js/Express API running as a non-root user in Docker (`node:19.7.0-alpine`, port 3000)
- **Infrastructure (CloudFormation, `khatoon_infra.yml`):** AWS VPC, ECS Fargate service, and the CI/CD pipeline resources
- **CI/CD:** AWS CodePipeline + CodeBuild + CodeDeploy connected to this GitHub repository; `buildspec.yml` builds the image and pushes to Amazon ECR

## Tech Stack
Node.js · Express · Docker · AWS CloudFormation · ECS Fargate · CodePipeline · CodeBuild · CodeDeploy · ECR

## Key Files
| File | Purpose |
|---|---|
| `src/index.js` | Express API |
| `Dockerfile` | Container image definition |
| `khatoon_infra.yml` | CloudFormation infrastructure + pipeline |
| `buildspec.yml` | CodeBuild build specification |

## Deploy
```bash
docker build -t node-api .
docker run -p 3000:3000 node-api

aws cloudformation deploy --template-file khatoon_infra.yml --stack-name node-api-stack --capabilities CAPABILITY_IAM
```

## Author
Julekha Khatoon — Cloud & IT Support, Oshawa, Canada
