# Repository scan (read-only)

How to find what an existing codebase is built from, with Claude Code's Glob,
Grep and Read tools only. Two turns: **all Glob calls in parallel in one turn**,
then **all project files you found in parallel in the next**. Skip generated
files, build output, caches, folders of code the project didn't write itself,
and anything over ~256 KB.

## 1. Find

Search the whole repository, at any depth, for:

| Look for | Tells you |
|---|---|
| The project file of each language in use that lists its libraries (Node, Python, Golang, Java or Kotlin, C#, Ruby, PHP, Rust) | Languages and libraries (read them) |
| Prisma schema files, migrations folders, versioned SQL files | Database and migration tool |
| OpenAPI or Swagger documents, Protocol Buffers files, GraphQL schemas | API contracts |
| Dockerfiles and Docker Compose files | Containers (count them) |
| Kubernetes chart folders, Kustomize files, YAML files that declare a Kubernetes API version and kind | Kubernetes (count them) |
| Terraform, Bicep, Pulumi, AWS CDK, Serverless Framework and SAM or CloudFormation templates | IaC (for Terraform, search the files for resource blocks to list resource types) |
| GitHub Actions workflows, GitLab CI, Azure Pipelines, Jenkins or Bitbucket Pipelines files | CI/CD tool |
| Runbooks, a code owners file, docs mentioning PagerDuty or Opsgenie | On-call, ownership |

## 2. Sort the libraries by role

From the project files, sort each library the code uses into one of these
roles. Use what you know about the library; if you can't tell its role, say so.

| Role | What to note |
|---|---|
| Web framework | Which framework serves HTTP |
| Data store | Which database engines the code talks to |
| ORM / migrations | How the schema is defined and changed |
| Cache | Which cache, if any |
| Messaging / jobs | Queues, streams, pub/sub and background job runners |
| Object storage | Which object store |
| Cloud | Which cloud provider's client libraries appear (AWS, Azure, GCP) |
| Auth | How users sign in and how requests are authorised |
| Integrations | Email, SMS, payments, chat and other third-party services |
| Observability | Logging, metrics, tracing and error tracking |

## 3. Report

Write a short inventory with the file that shows each item, then confirm the
parts that matter by reading the code (entry points, data access, async work,
auth). Detection by file names and libraries can miss unusual stacks: say what
you couldn't find.

**Team-profile evidence** for team fit, as plain text (no quotes, braces or
colons): containers ← "6 Dockerfiles in the repo"; kubernetes ← "4 Kubernetes
YAML files and 1 Kubernetes chart in the repo"; iac ← "23 Terraform files in the repo".
Counts are evidence; a guess ("they probably use Kubernetes") is not.
