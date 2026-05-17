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

## Deployment status

The previous AWS ECS deployment for this frontend has been retired. This repository no longer
contains the GitHub Actions workflow that built and deployed the app to AWS, and it should be
treated as an application source repository rather than an active infrastructure deployment target.

The GitHub repository variables and secrets that were used by the removed `.github/workflows/deploy-frontend.yml`
workflow (such as `STRAPI_URL`, `AWS_REGION`, `ECR_REPOSITORY`, `ECS_SERVICE`, `ECS_CLUSTER`, and any
associated AWS credentials) have also been removed from the repository settings. There are no orphaned
deployment secrets or variables remaining.

The `Dockerfile` remains available for local container builds or any future platform migration; it
is no longer wired to an active GitHub Actions deployment in this repository.

If a new production deployment is introduced in the future, document that platform and its runtime
configuration here instead of restoring the removed ECS-specific instructions.
