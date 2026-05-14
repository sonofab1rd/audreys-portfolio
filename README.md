# adierkens-ui

Nuxt 4 frontend for `www.adierkens.com`.

## Local development

Install dependencies and start the app:

```bash
npm install
npm run dev
```

Build or run the production server locally:

```bash
npm run build
npm run start
```

Health endpoint:

```bash
curl http://localhost:3000/api/health
```

## Production deployment

The frontend runs on AWS ECS Fargate behind the shared `adierkens-prod` Application Load Balancer.

### AWS resources

- **ECR repository:** `adierkens-ui-frontend`
- **ECS cluster:** `adierkens-prod`
- **ECS service:** `adierkens-ui-frontend`
- **Task definition family:** `adierkens-ui-frontend`
- **Public hostname:** `https://www.adierkens.com`

### Required runtime configuration

The ECS task expects these runtime values:

- `NODE_ENV=production`
- `HOST=0.0.0.0`
- `PORT=3000`
- `STRAPI_URL=https://api.adierkens.com`
- `STRAPI_TOKEN` from AWS Secrets Manager

### GitHub Actions deployment flow

`.github/workflows/deploy-frontend.yml` runs on pushes to `main` and:

1. installs dependencies
2. builds the Nuxt app
3. builds and pushes the Docker image to ECR
4. registers a new ECS task definition revision
5. updates the ECS service

The workflow uses GitHub OIDC with the `AWS_ROLE_TO_ASSUME` secret instead of long-lived AWS keys.

Repository variables used by the workflow:

- `AWS_REGION`
- `FRONTEND_ECR_REPOSITORY`
- `FRONTEND_ECS_CLUSTER`
- `FRONTEND_ECS_SERVICE`
- `FRONTEND_ECS_TASK_DEFINITION`
- `FRONTEND_CONTAINER_NAME`
- `STRAPI_URL`
- `STRAPI_TOKEN_VALUE_FROM_ARN`

### Rollback

To roll back the frontend:

1. find the last known-good ECS task definition revision
2. update the `adierkens-ui-frontend` service to that revision

Example:

```bash
aws ecs update-service \
  --region us-east-1 \
  --cluster adierkens-prod \
  --service adierkens-ui-frontend \
  --task-definition adierkens-ui-frontend:<revision>
```
