# Cara Store Catalog: Multi-cloud deployment

This branch demonstrates a path-aware CircleCI pipeline that builds separate client and server images, then deploys the client to Google Cloud Run and the API to AWS ECS on EC2. Infrastructure is provisioned separately from CI; CircleCI publishes images and deploys or updates the application services.

The accompanying articles cover the [dynamic configuration setup](https://blog.dannysantino.com/circleci-dynamic-config-javascript-monorepo) and [multi-cloud deployment](https://blog.dannysantino.com/multi-cloud-deployment-pipeline-circleci).

## Architecture

```mermaid
flowchart TD
  subgraph changes["Change-aware monorepo"]
    direction TB
    clientChanges["Changes in client/"]
    serverChanges["Changes in server/"]
    circleChanges["Changes in .circleci/"]
    pathFilter["Path filtering"]
    clientChanges --> pathFilter
    serverChanges --> pathFilter
    circleChanges --> pathFilter
  end

  subgraph workflows["Independent image workflows"]
    direction TB
    clientTest["Test client"]
    clientImage["Build and publish client image"]
    serverImage["Build and publish server image"]
    serverTest["Test server image<br/>Docker Compose + MySQL"]
    clientTest --> clientImage
    serverImage --> serverTest
  end

  dockerHub[("Docker Hub")]

  subgraph targets["Two deployment models"]
    direction TB
    subgraph cloudRun["Google Cloud Run"]
      clientService["Client container<br/>nginx static files"]
    end
    subgraph ecs["AWS ECS on EC2"]
      alb["Application Load Balancer"]
      api["Express API container"]
      mysql[("MySQL container")]
      alb --> api --> mysql
    end
  end

  browser["Browser running the client"]
  pathFilter -->|"client/ or .circleci/"| clientTest
  pathFilter -->|"server/ or .circleci/"| serverImage
  clientImage --> dockerHub
  serverImage --> dockerHub
  dockerHub -->|"client image"| clientService
  dockerHub -->|"server image to test"| serverTest
  dockerHub -->|"server image to deploy"| api
  serverTest -. "deployment follows passing tests" .-> api
  clientService -->|"serves the app"| browser
  browser -->|"HTTPS /products"| alb
```

The client is a Vite-built static application served by nginx. Its API URL is injected when the container starts. In production, the browser app sends API requests over HTTPS through the load balancer to the Express API; the API and MySQL run as linked ECS containers.

## How CircleCI selects workflows

The setup configuration in [`.circleci/config.yml`](.circleci/config.yml) uses `circleci/path-filtering@2.0.1`. It compares changes against the `dev` branch and passes parameters to the continuation configuration:

| Changed path       | Parameter set to `true` | Intended workflow                                             |
| ------------------ | ----------------------- | ------------------------------------------------------------- |
| `client/`          | `run-client-jobs`       | Test, build and publish the client image; deploy to Cloud Run |
| `server/`          | `run-server-jobs`       | Build and publish the server image; test it; deploy to ECS    |
| `.circleci/`       | Both parameters         | Run both package workflows                                    |
| `deployments/ecs/` | `run-task-job`          | Select the server deployment workflow                         |

Changes under `deployments/cloud-run/` are not mapped to a pipeline parameter. The parameters default to `false` in [`.circleci/continue_config.yml`](.circleci/continue_config.yml).

**ECS task-template changes:** The server workflow condition includes `run-task-job`, but its image-build and test jobs are filtered using `run-server-jobs`, and deployment requires the test job. A change only under `deployments/ecs/` therefore does not set the parameter used by those jobs; verify this path before relying on task-template-only deployments.

## Workflow details

### Client to Cloud Run

For client changes, CircleCI runs the client tests, builds and publishes the nginx image to Docker Hub, then deploys it to Cloud Run. The image tag comes from `client/package.json`; the deployment sets `VITE_API_URL` at container start and verifies that the service URL returns HTTP 200.

### Server to ECS

For server changes, CircleCI builds and publishes the production image to Docker Hub, tagged from `server/package.json` with both a version and `latest`. It then starts the production image alongside MySQL with Docker Compose and runs the server integration tests. If the tests pass, CircleCI registers the ECS task definition and creates or updates the ECS service.

The workflow publishes the server image before testing it; a failed test prevents deployment but does not undo the image push.

## Provision cloud infrastructure

The scripts under `deployments/ecs/` and `deployments/cloud-run/` prepare the resources that the pipeline depends on. ECS provisioning creates an EC2-backed cluster, load balancer, target group, IAM roles and Secrets Manager values. Cloud Run provisioning prepares the Google Cloud project, APIs and service accounts. CircleCI then deploys the application services.

Requirements include Docker, a Docker Hub account, the AWS CLI and an AWS profile, the Google Cloud CLI and an authenticated account, and a Google Cloud billing account.

Create local working copies of the templates if they do not already exist:

```bash
cp -n deployments/.env.circleci.template deployments/.env.circleci
cp -n deployments/ecs/scripts/export-env.template.sh deployments/ecs/scripts/export-env.sh
cp -n deployments/cloud-run/scripts/export-env.template.sh deployments/cloud-run/scripts/export-env.sh
```

Fill in the local environment files, then run the provisioning scripts from the repository root:

```bash
bash deployments/ecs/scripts/setup-ecs.sh
bash deployments/cloud-run/scripts/setup-cloud-run.sh
```

The scripts prepare values in `deployments/.env.circleci`; copy the required values into the CircleCI project environment settings. The scripts do not configure CircleCI remotely. Keep local environment files, generated service-account keys, certificates and secrets out of version control. Provisioning can create billable resources; review the scripts and cleanup procedures before running them.

The ECS setup currently generates a self-signed certificate for the load balancer. Browsers will not trust that certificate for a public client; use a publicly trusted certificate with a matching hostname for a usable production API endpoint.
