# Repository scan (read-only)

How to find what an existing codebase is built from, with Claude Code's Glob,
Grep and Read tools only. Two turns: **all Glob calls in parallel in one turn**,
then **all manifests you found in parallel in the next** (skip generated files
and files that only pin exact versions). Skip folders of third-party code,
Python virtual environments, build output and tool caches, and anything over
~256 KB.

## 1. Find

Search the whole repository, at any depth, for:

| Look for | Tells you |
|---|---|
| The dependency manifest of each language in use: Node, Python, Golang, Java or Kotlin, C#, Ruby, PHP, Rust | Languages and dependencies (read them) |
| Prisma schema files, migrations folders (Rails, Alembic and similar), Flyway-style versioned SQL files | Database and migration tool |
| OpenAPI or Swagger documents, Protocol Buffers files, GraphQL schemas | API contracts |
| Dockerfiles and Docker Compose files | Containers (count them) |
| Kubernetes chart folders (a chart file with templates), Kustomize files, YAML files that declare a Kubernetes API version and kind | Kubernetes (count them) |
| Terraform, Bicep, Pulumi, AWS CDK, Serverless Framework and SAM or CloudFormation templates | IaC (for Terraform, search the files for resource blocks to list resource types) |
| GitHub Actions workflows, GitLab CI, Azure Pipelines, Jenkins or Bitbucket Pipelines files | CI/CD tool |
| Runbooks, a code owners file, docs mentioning PagerDuty or Opsgenie | On-call, ownership |

## 2. Read the dependencies by role

From the manifests, group dependencies by role (examples, not a full list):

| Role | Typical dependencies |
|---|---|
| Web framework | express, fastify, NestJS, next, django, flask, fastapi, spring-boot-starter-web, gin, ASP NET Core (C#), rails, laravel |
| Data store | pg, postgres, psycopg, pgx, npgsql, mysql2, mongodb, mongoose, AWS SDK DynamoDB client, Azure Cosmos DB client, oracledb, ojdbc, elasticsearch |
| ORM / migrations | prisma, typeorm, sequelize, drizzle-orm, knex, sqlalchemy, alembic, hibernate, JPA, Entity Framework, gorm |
| Cache | redis, ioredis, the Golang Redis client, memcached |
| Messaging / jobs | AWS SDK SQS, SNS, EventBridge or Kinesis clients, kafkajs, confluent-kafka, spring-kafka, amqplib, pika, bullmq, celery, Google Cloud Pub/Sub client, Azure Service Bus client, nats |
| Object storage | AWS SDK S3 client, Google Cloud Storage client, Azure Blob Storage client |
| Cloud | any AWS SDK or boto3 → AWS · any Azure SDK → Azure · any Google Cloud client library → GCP |
| Auth | passport, next-auth, jose, auth0, Clerk, Keycloak, Spring Security, Cognito clients |
| Integrations | SES, SendGrid, nodemailer, Postmark, Twilio, Stripe, Slack |
| Observability | OpenTelemetry SDKs, dd-trace, prom-client, Sentry, New Relic, pino, winston |

## 3. Report

Write a short inventory with the file that shows each item, then confirm the
parts that matter by reading the code (entry points, data access, async work,
auth). Detection by file names and dependencies can miss unusual stacks: say
what you couldn't find.

**Team-profile evidence** for team fit, as plain text (no quotes, braces or
colons): containers ← "6 Dockerfiles in the repo"; kubernetes ← "4 Kubernetes
manifests and 1 Kubernetes chart in the repo"; iac ← "23 Terraform files in the repo".
Counts are evidence; a guess ("they probably use Kubernetes") is not.
