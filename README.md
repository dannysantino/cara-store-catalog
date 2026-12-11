# Cara Store Catalog

Cara Store Catalog is a product catalog built with React, Express, and MySQL. It demonstrates a practical CI/CD progression rather than a large application: path-aware CircleCI pipelines, separately built client and server images, and deployment to AWS ECS and Google Cloud Run.

The application is intentionally narrow. It manages a list of products and exposes basic create, update, and delete operations. Most of the engineering value is in how the monorepo detects changes, builds and tests containers, publishes images, and rolls out deployments.

## Technical articles

These articles document the pipeline stages end to end:

- **July 24, 2025:** [Managing CI/CD pipelines in a JavaScript monorepo with CircleCI's dynamic configuration](https://blog.dannysantino.com/circleci-dynamic-config-javascript-monorepo) explains path filtering, setup and continuation configurations, and per-package workflows.
- **September 17, 2025:** [Setting up a multi-cloud deployment pipeline with CircleCI, AWS, and Google Cloud](https://blog.dannysantino.com/multi-cloud-deployment-pipeline-circleci) covers image publishing and deployment to ECS and Cloud Run.

## Contents

- [Cara Store Catalog](#cara-store-catalog)
  - [Technical articles](#technical-articles)
  - [Contents](#contents)
  - [Branches](#branches)
  - [Architecture](#architecture)
    - [A change-aware monorepo](#a-change-aware-monorepo)
    - [Independent deployable units](#independent-deployable-units)
    - [Two deployment models](#two-deployment-models)
  - [CircleCI pipelines](#circleci-pipelines)
    - [Dynamic configuration](#dynamic-configuration)
    - [Multi-cloud deployment](#multi-cloud-deployment)
  - [Repository layout](#repository-layout)
  - [Getting started](#getting-started)
    - [Run the API and database](#run-the-api-and-database)
    - [Run the client](#run-the-client)
  - [Testing](#testing)
  - [Deployment](#deployment)
  - [Licence](#licence)

## Branches

The branches separate the clean application baseline from the pipeline examples.

| Branch           | Contents                                                                                                                                                                                                                                |
| ---------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `main`           | Catalog application, Dockerfiles, Compose files, and deployment scripts. It intentionally does not include `.circleci/`, so article readers can implement the CI/CD configuration without the friction of modifying pre-existing files. |
| `dev`            | Local working branch for the multi-cloud implementation. It includes the current CircleCI configuration.                                                                                                                                |
| `dynamic_config` | Earlier CircleCI example using path filtering and separate continuation workflows. This branch targets testing and image publishing rather than cloud deployment.                                                                       |
| `multi_cloud`    | Application and deployment scripts with the pipeline that publishes both images and deploys them to ECS and Cloud Run.                                                                                                                  |

Branch-specific READMEs document the CI/CD configurations in more detail. `main` is the clean starting point for the articles, while `dev` carries the current multi-cloud implementation.

## Architecture

```mermaid
flowchart TD
  subgraph monorepo["A change-aware monorepo"]
    direction TB
    clientPackage["client/"]
    serverPackage["server/"]
    pathFilter["CircleCI path filtering"]
    clientPackage -. "changed paths" .-> pathFilter
    serverPackage -. "changed paths" .-> pathFilter
  end

  subgraph units["Independent deployable units"]
    direction TB
    clientWorkflow["Test client and build image"]
    clientImage["Client image<br/>Vite build served by nginx"]
    serverWorkflow["Build and publish server image"]
    serverTest["Integration test<br/>Docker Compose + MySQL"]
    serverImage["Server image<br/>Express API"]
    clientWorkflow --> clientImage
    serverWorkflow --> serverImage
  end

  dockerHub[("Docker Hub")]

  subgraph deployments["Two deployment models"]
    direction TB
    subgraph cloudRun["Google Cloud Run"]
      clientService["Client service<br/>nginx static files"]
    end
    subgraph ecs["AWS ECS on EC2"]
      alb["Application Load Balancer"]
      api["Express API container"]
      mysql[("MySQL container")]
      alb --> api --> mysql
    end
  end

  pathFilter -->|"client changes"| clientWorkflow
  pathFilter -->|"server changes"| serverWorkflow
  clientImage --> dockerHub
  serverImage --> dockerHub
  dockerHub -->|"client image"| clientService
  dockerHub -->|"image for testing"| serverTest
  dockerHub -->|"image for deployment"| api
  serverTest -. "deployment after passing tests" .-> api
  clientService -->|"HTTPS /products"| alb
```

### A change-aware monorepo

Two packages, lockfiles, Dockerfiles, and deployment targets justify the monorepo but not shared npm workspaces. Path filtering avoids installing and testing unchanged packages. This keeps pipeline behaviour explicit while the repository stays easy to navigate.

### Independent deployable units

The server and client ship as separate images. A server change should not rebuild or redeploy the client, and a client change should not start the MySQL-backed server suite.

The React client calls the Express API over HTTP locally and over HTTPS through the ALB when deployed. The server image is tested against MySQL inside the Docker Compose stack. The client image uses nginx to serve the Vite static build; its API origin is injected at container start so the same image can be used in more than one environment.

### Two deployment models

AWS ECS runs the API and MySQL in linked containers on EC2, with an ALB in front and Secrets Manager for credentials. Google Cloud Run runs the stateless client on demand and verifies the service URL after deployment.

Docker Hub is the hand-off between the pipeline and both clouds. Provisioned infrastructure is intentionally kept outside the pipeline because it is long-lived and, in some cases, interactive.

## CircleCI pipelines

### Dynamic configuration

The `dynamic_config` setup workflow uses `circleci/path-filtering@2.0.1` to identify modified directories and set pipeline parameters. A continuation configuration then decides which workflows run.

```mermaid
flowchart TD
  push[Pipeline starts]
  setup[Setup workflow: detect changed paths]
  cont[Continuation configuration]
  server[Test and publish server image]
  client[Test and publish client image]
  push --> setup --> cont
  cont -->|run-server-jobs| server
  cont -->|run-client-jobs| client
```

Server changes trigger the server workflow; client changes trigger the client workflow. Changes to `.circleci/` trigger both. A change outside the mapped paths triggers neither.

### Multi-cloud deployment

The `multi_cloud` pipeline builds on the same setup and continuation pattern. It adds Docker image publishing, ECS deployment, and Cloud Run deployment.

```mermaid
flowchart TD
  setup[Setup: detect changed paths]
  cont[Continuation configuration]
  clientTest[Test client]
  clientImage[Publish client image]
  cloudRun[Deploy to Cloud Run]
  serverImage[Publish server image]
  serverTest[Test server image]
  ecs[Deploy to ECS]
  setup --> cont
  cont --> clientTest --> clientImage --> cloudRun
  cont --> serverImage --> serverTest --> ecs
```

The pipeline compares changes against `dev`. Changes to `server/` or `client/` select the corresponding workflow. ECS task-template changes trigger the server deployment workflow, but changes to Cloud Run provisioning scripts do not trigger a pipeline parameter.

Infrastructure provisioning remains outside CircleCI: the shell scripts under `deployments/ecs/` and `deployments/cloud-run/` create long-lived cloud resources and configure identities. CircleCI publishes the images, registers the ECS task definition, and deploys or updates the ECS and Cloud Run services.

## Repository layout

```text
cara-store-catalog/
├── client/                  # React, Vite, nginx, and Vitest
├── server/                  # Express, MySQL, Docker, and Compose
├── deployments/
│   ├── ecs/                 # AWS ECS and ALB provisioning
│   └── cloud-run/           # Google Cloud Run provisioning
├── package.json             # Convenience scripts
└── LICENSE
```

On `main`, `.circleci/` is deliberately absent. The pipeline examples live on `dynamic_config`, `multi_cloud`, and `dev`.

## Getting started

Requirements:

- Node.js 22
- npm
- Docker with Compose v2

### Run the API and database

Create `server/.env`:

```bash
MYSQL_USER=carastore_admin
MYSQL_PASSWORD=choose-a-password
MYSQL_ROOT_PASSWORD=choose-a-root-password
MYSQL_DATABASE=carastore_catalog
MYSQL_HOST=mysql-db
PORT=5000
```

Then run:

```bash
cd server
docker compose up --build
```

The API will be available at `http://localhost:5000`. When starting with an empty MySQL volume, Compose mounts `server/db/init.sql` to create the `carastore_catalog` database and `products` table. To run initialisation again, use `docker compose down -v` before starting the stack again; this deletes the stored database. Optional sample data is in `server/seeds/seed.sql` and must be loaded manually.

### Run the client

Create `client/.env`:

```bash
VITE_API_URL=http://localhost:5000
```

Then run:

```bash
cd client
npm ci
npm run dev
```

Vite serves the client at `http://localhost:3000`.

To use the production image:

```bash
cd client
VITE_API_URL=http://localhost:5000 docker compose up --build
```

The nginx container serves the UI at `http://localhost:8080`.

## Testing

The server suite is a Mocha integration test against a live MySQL database. With Compose running and host variables set, run:

```bash
cd server
npm test
```

The client suite uses Vitest and Testing Library. Axios is mocked, so the API does not need to be running:

```bash
cd client
npm test -- --run
```

At the repository root, `npm test` runs the server suite first and then the client suite.

The CircleCI server workflow tests the production image using the same Compose stack. The dynamic-configuration example uses a separate MySQL service container instead. The client test suite runs in a Node container before the nginx image is built and published.

## Deployment

| Approach                 | Branch or location           | Result                                                |
| ------------------------ | ---------------------------- | ----------------------------------------------------- |
| Local Compose            | `main`, `dev`, `multi_cloud` | Runs the application locally                          |
| Dynamic configuration    | `dynamic_config`             | Tests changed packages and publishes their images     |
| Workstation provisioning | `main`, `dev`, `multi_cloud` | Creates AWS and Google Cloud resources from scripts   |
| Pipeline deployment      | `multi_cloud`, `dev`         | Publishes images and updates ECS and Cloud Run        |

Before provisioning or deploying, copy `deployments/.env.circleci.template` to `deployments/.env.circleci` and provide the values required by the scripts and CircleCI project. Keep this file and credentials out of source control.

Provisioning requires AWS and Google Cloud credentials, Docker Hub credentials, and the local CLI tools listed in the article. Before the ECS deployment, provision the cluster and EC2 capacity, load balancer and target group, IAM roles, and Secrets Manager values. CircleCI registers the task definition and creates or updates the ECS service. The Cloud Run deployment creates or updates its service after the project, region, and service account are prepared.

## Licence

[MIT](LICENSE). Copyright (c) 2025 Danny Santino.
