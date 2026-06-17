# LitLink

**LitLink** is a microservice-based backend application for managing books, reading lists, ratings, recommendations and user-related features.

The project was developed as a university project for the PRPO course and focuses on backend architecture, REST APIs, containerization and Kubernetes deployment.

## Features

* User management service
* Book catalog service
* Reading list service
* Ratings service
* Recommendation service
* Notification service
* Shared backend module for common code
* PostgreSQL persistence
* REST API design
* Dockerized microservices
* Kubernetes deployment manifests
* GitHub Actions CI/CD pipeline for building and deploying services

## Architecture

The backend is split into independent services:

```text
backend/
├── users/              # User-related functionality
├── books/              # Book catalog functionality
├── lists/              # Reading lists
├── ratings/            # Book ratings
├── recommendations/    # Book recommendations
├── notifications/      # Notification service
├── shared/             # Shared classes and utilities
├── k8s-objects/        # Kubernetes manifests
└── pom.xml             # Parent Maven project
```

Each service is built as a separate module and can be packaged independently. The project is designed to run in a containerized environment, with Kubernetes manifests included for deployment.

## Tech Stack

| Area              | Technology                |
| ----------------- | ------------------------- |
| Language          | Java                      |
| Backend framework | KumuluzEE                 |
| Build tool        | Maven                     |
| Database          | PostgreSQL                |
| API documentation | OpenAPI                   |
| Containers        | Docker                    |
| Orchestration     | Kubernetes                |
| CI/CD             | GitHub Actions            |
| Registry          | GitHub Container Registry |

## Repository Structure

```text
LitLink/
├── .github/workflows/      # CI/CD workflow
├── backend/                # Java microservice backend
│   ├── books/
│   ├── lists/
│   ├── notifications/
│   ├── ratings/
│   ├── recommendations/
│   ├── shared/
│   ├── users/
│   └── k8s-objects/
├── frontend/               # Frontend placeholder / project-related frontend files
└── README.md
```

## Prerequisites

To build and run the project locally, install:

* Java 17
* Maven
* Docker
* PostgreSQL or a PostgreSQL Docker container
* Kubernetes / kubectl, only if deploying the full setup to a cluster

## Build

From the root of the repository, build the backend with:

```bash
mvn clean package --file backend/pom.xml
```

This builds the parent Maven project and all backend service modules.

## Local Database Setup

The services expect a PostgreSQL database named `litlink`.

You can start a local PostgreSQL container with:

```bash
docker run -d \
  --name litlink-postgres \
  -e POSTGRES_USER=postgres \
  -e POSTGRES_PASSWORD=postgres \
  -e POSTGRES_DB=litlink \
  -p 5432:5432 \
  postgres:13
```

## Local Configuration

The project is primarily configured for a Kubernetes environment.
For local execution, update the database connection URL in each service configuration file.

Example:

```yaml
connection-url: jdbc:postgresql://postgres:5432/litlink
```

For local execution, change it to:

```yaml
connection-url: jdbc:postgresql://localhost:5432/litlink
```

Configuration files are located inside the individual service directories, for example:

```text
backend/users/src/main/resources/config.yaml
backend/books/src/main/resources/config.yaml
backend/lists/src/main/resources/config.yaml
backend/ratings/src/main/resources/config.yaml
backend/recommendations/src/main/resources/config.yaml
backend/notifications/src/main/resources/config.yaml
```

## Docker

Each microservice contains its own Dockerfile. After building the backend, Docker images can be built per service.

Example:

```bash
docker build -t litlink-users backend/users
docker build -t litlink-books backend/books
docker build -t litlink-lists backend/lists
docker build -t litlink-ratings backend/ratings
docker build -t litlink-recommendations backend/recommendations
docker build -t litlink-notifications backend/notifications
```

## Kubernetes Deployment

Kubernetes manifests are located in:

```text
backend/k8s-objects/
```

The deployment configuration includes manifests for:

* users service
* books service
* lists service
* ratings service
* recommendations service
* notifications service
* PostgreSQL database
* ingress
* horizontal pod autoscaling

Apply the manifests with:

```bash
kubectl apply -f backend/k8s-objects/
```

## CI/CD

The repository includes a GitHub Actions workflow that:

1. Builds the backend with Maven
2. Builds Docker images for the microservices
3. Pushes images to GitHub Container Registry
4. Deploys the services to a Kubernetes cluster

The workflow is defined in:

```text
.github/workflows/CI-CD.yaml
```

## Project Status

This project was developed as a university backend/microservices project.
The main focus was on service separation, REST communication, database-backed services, containerization and Kubernetes deployment.

## What I Learned

Through this project, I worked with:

* Designing a multi-service backend system
* Structuring a Java Maven multi-module project
* Building REST APIs with KumuluzEE
* Connecting backend services to PostgreSQL
* Containerizing services with Docker
* Writing Kubernetes deployment manifests
* Setting up a CI/CD pipeline with GitHub Actions
* Managing deployment configuration for local and cluster environments
