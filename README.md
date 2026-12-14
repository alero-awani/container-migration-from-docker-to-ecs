# Docker Compose to AWS ECS Migration

A 3-tier web application that runs locally with Docker Compose and is then migrated to **Amazon ECS (Fargate)**, with an **Amazon RDS MySQL** database, **AWS Secrets Manager** for credentials, and a **CodePipeline / CodeBuild** pipeline for build and deployment.

The same Compose file is used in both places. Production settings are layered on top with override files, so the app is described once and deployed to two very different environments.

## Architecture

```
                 Local (Docker Compose)                          AWS (ECS)
 ┌──────────┐   frontnet   ┌──────────┐  backnet  ┌───────┐
 │ frontend │ ───────────▶ │ backend  │ ────────▶ │  db   │      frontend ─▶ backend ─▶ RDS MySQL
 │  NGINX   │   :3000      │  Flask   │   :5000   │ MySQL │      (ECS services behind a load balancer,
 └──────────┘              └──────────┘           └───────┘       secrets from Secrets Manager)
```

| Tier | Local | On AWS |
|---|---|---|
| Frontend | NGINX reverse proxy on port 3000 | ECS service |
| Backend | Flask API (Python 3.8) | ECS service |
| Database | MySQL 8 container | Amazon RDS for MySQL |
| Secrets | Docker secret from a local file | AWS Secrets Manager |

## Repository layout

| Path | What it does |
|---|---|
| `docker-compose.yaml` | Local stack with two isolated networks (`frontnet`, `backnet`) so the frontend can never reach the database directly, and the DB password passed as a Docker secret |
| `docker-compose.prod.migrate.yaml` | ECS overrides: images pulled from Docker Hub with credentials stored in Secrets Manager, non-blocking logging |
| `docker-compose.prod.rds.yaml` | Points the backend at RDS and reads the DB password from an existing Secrets Manager secret |
| `docker-compose.prod.scaling.yaml` | Extra CloudFormation resources: the RDS instance, its security group and a generated Secrets Manager password |
| `frontend/` | NGINX image and proxy config |
| `backend/` | Flask app that reads the DB password from `/run/secrets/db-password` |
| `operations/buildspec.yaml` | CodeBuild stage that builds both images and pushes them to Docker Hub, tagged with the commit ID |
| `operations/deployspec.yaml` | CodeBuild stage that creates a Docker ECS context and deploys the Compose project to ECS |
| `operations/code-pipeline-cloudformation.yaml` | CloudFormation template for the CodePipeline and its artifact bucket |

## Run it locally

```bash
docker compose up --build
curl http://localhost:3000/        # lists the rows in the blog table
curl http://localhost:3000/test    # health check, returns "Hello World!"
```

`db/password.txt` holds the local development password only. Production never uses it, because the password comes from Secrets Manager.

## Deploy to ECS

The deployment uses the Docker Compose ECS integration, which turns a Compose file into a CloudFormation stack (ECS cluster, task definitions, services, load balancer and security groups).

```bash
docker context create ecs my-ecs-context
docker context use my-ecs-context

DOCKER_HUB_ID=<your-docker-hub-id> \
DOCKER_PULL_SECRETS_MANAGER=<arn-of-pull-credentials-secret> \
docker compose -f docker-compose.yaml -f docker-compose.prod.migrate.yaml -p <project-name> up
```

In the pipeline, the same steps run automatically. `buildspec.yaml` builds and pushes the images, then `deployspec.yaml` deploys them.

## Key Takeaways

- **One application definition, multiple environments.** A base Compose file with environment-specific overrides keeps the local and production configurations consistent and avoids drift.
- **Network segmentation by design.** Separate frontend and backend networks ensure the database is never reachable from the public-facing tier, mirroring the subnet and security group boundaries used on AWS.
- **Managed services for production readiness.** Replacing the containerised database with Amazon RDS and file-based credentials with AWS Secrets Manager adds durability, automated backups and centralised secret management.

## Notes

Docker has since retired the Compose ECS integration (`docker context create ecs`). This project documents that approach. Today the same architecture would be deployed with Terraform, AWS Copilot or the AWS CDK.
