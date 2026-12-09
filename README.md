# Family Ancestry Tree

![CI](https://github.com/oobed/Family-Ancestry-Tree/actions/workflows/ci.yml/badge.svg)


## Tech stack

- **Backend:** Java 11, Spring Boot 2.7, Spring Data JPA
- **Frontend:** HTML, CSS, JavaScript
- **Database:** MySQL (Amazon RDS in AWS, a container locally)
- **Infrastructure:** Terraform, AWS (VPC, EC2, RDS)
- **DevOps:** Docker, Docker Compose, GitHub Actions

## Architecture

- A custom VPC with public and private subnets, provisioned with Terraform.
- The Spring Boot application runs on EC2 in the public tier.
- MySQL runs on Amazon RDS in a private subnet with public access disabled.
- A security group allows database connections only from the application server's security group.

**Request flow:** Browser → [Controller] → [Service] → [Repository] → MySQL

## Run locally with Docker

Requires Docker Desktop.

```bash
git clone https://github.com/oobed/Family-Ancestry-Tree.git
cd Family-Ancestry-Tree
cp .env.example .env        # on Windows PowerShell: copy .env.example .env
docker compose up --build
```

Then open http://localhost:8081.

To stop and remove the containers and database volume: `docker compose down -v`

## Configuration

Database settings come from environment variables, so the same build can run against a local database or AWS RDS.

| Variable | Purpose |
|---|---|
| `MYSQL_ROOT_PASSWORD` | Password for the local MySQL container (`.env`) |
| `MYSQL_DATABASE` | Database name (`.env`) |
| `DB_URL`, `DB_USERNAME`, `DB_PASSWORD` | Datasource settings used by the app |

Spring profiles: `docker` for the Compose setup, `aws` for the RDS deployment.

## CI

A GitHub Actions workflow (`.github/workflows/ci.yml`) runs on every push to `main` and on pull requests. It sets up Java 11, runs `mvn verify`, and builds the Docker image.

## Roadmap

- [ ] Push images to Amazon ECR from the pipeline (OIDC authentication)
- [ ] Deploy the container to EC2
- [ ] Add unit tests
