# .NET on AWS: containers and serverless

The same kind of .NET 8 service deployed in two AWS architectures: as containers in **Docker Swarm** on EC2, and as a serverless **AWS Lambda** function behind API Gateway. The serverless stack is defined with **AWS SAM**, the container infrastructure is started in **Terraform**, and every push is validated by **GitHub Actions**.

![.NET 8](https://img.shields.io/badge/.NET-8-512BD4) ![AWS](https://img.shields.io/badge/AWS-Lambda%20%7C%20EC2-FF9900) ![Terraform](https://img.shields.io/badge/IaC-Terraform%20%7C%20SAM-7B42BC) ![License: MIT](https://img.shields.io/badge/license-MIT-green)

## Architectures

### Containers (Docker Swarm)

- .NET 8 minimal API with `/` and `/health` endpoints
- Runs as a Swarm service with two replicas behind Swarm's load balancing on an overlay network

```
Client ──> Swarm manager ──> 2 worker nodes ──> Minimal API containers
```

### Serverless (AWS Lambda)

- .NET 8 Lambda function that returns JSON
- Exposed through API Gateway (`GET /`)
- A local runner lets the function be executed and debugged without deploying

```
Client ──> API Gateway ──> AWS Lambda (.NET) ──> JSON response
```

## Infrastructure as code and CI

- **Terraform** (`infra-docker/`): AWS provider setup and the starting point for the VPC, EC2 and security groups of the container setup
- **AWS SAM** (`infra-serverless/`): Lambda function and API Gateway
- **GitHub Actions** (`.github/workflows/ci.yml`): builds both .NET projects, builds the Docker image and validates the Terraform and SAM templates

## Security

- Security groups only open ports 80 and 443
- IAM roles follow least privilege
- Secrets are kept in environment variables and GitHub secrets, never in code

## Tech stack

C# (.NET 8) · Docker and Docker Swarm · AWS (EC2, Lambda, API Gateway, IAM, VPC) · Terraform · AWS SAM · GitHub Actions

## Run locally

Minimal API in Docker:

```bash
cd app-dotnet
docker build -t minimal-api:local .
docker run -p 8080:8080 minimal-api:local
```

Open http://localhost:8080/.

Lambda function with the local runner:

```bash
cd app-lambda-dotnet
dotnet run --project LocalRunner/LocalRunner.csproj
```

Expected output:

```json
{"status":"ok","service":"dotnet-lambda","message":"Hej från Lambda (.NET)!"}
```

## Verification

- **Swarm:** `docker service ls` and `docker service ps` show the replicas, and `GET /health` returns healthy
- **Lambda:** the local runner returns status code 200 with JSON

![GitHub Actions run](docs/Screenshots/github%20actions%20sucess.png)

## Project structure

```
app-dotnet/          Minimal API (.NET 8), Dockerfile, docker-compose, Swarm steps
app-lambda-dotnet/   Lambda function (.NET 8) and local runner
infra-docker/        Terraform for the container infrastructure
infra-serverless/    SAM template for Lambda and API Gateway
scripts/             Build script (PowerShell)
docs/                Report and screenshots
.github/workflows/   CI pipeline
```

A full write-up (in Swedish) is in [docs/rapport.md](docs/rapport.md).
