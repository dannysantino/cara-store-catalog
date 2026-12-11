# Cara Store Catalog: Dynamic configuration

This branch demonstrates how CircleCI dynamic configuration can select package-specific workflows in a JavaScript monorepo. The setup workflow detects changed paths and passes boolean parameters to a continuation configuration. The client is built and tested; the server is tested against MySQL and, after passing, its production image is published to Docker Hub.

This example focuses on change-aware testing and server image publishing. It does not deploy to AWS or Google Cloud.

The accompanying tutorial is [Managing CI/CD pipelines in a JavaScript monorepo with CircleCI's dynamic configuration](https://blog.dannysantino.com/circleci-dynamic-config-javascript-monorepo).

## Pipeline overview

```mermaid
flowchart TD
  push[Pipeline starts]
  filter[Setup workflow<br/>detect changed paths]
  buildClient[Build client]
  testClient[Test client]
  testServer[Test server with MySQL]
  publishServer[Publish server image]

  push --> filter
  filter -->|"client/ changes"| buildClient --> testClient
  filter -->|"server/ changes"| testServer --> publishServer
  filter -->|".circleci/ changes"| buildClient
  filter -->|".circleci/ changes"| testServer
```

The intended routing is package-specific: client changes select the client workflow, server changes select the server workflow, and changes to `.circleci/` select both.

## Setup workflow

The setup configuration in [`.circleci/config.yml`](.circleci/config.yml) enables CircleCI's setup mode and uses `circleci/path-filtering@2.0.1`. It compares changes against the `dynamic_config` branch and maps paths to continuation parameters:

| Changed path | Parameter set to `true` |
| --- | --- |
| `client/` | `run-client-jobs` |
| `server/` | `run-server-jobs` |
| `.circleci/` | Both parameters |

Both parameters default to `false` in the continuation configuration. Paths outside these mappings do not set either parameter.

## Continuation workflows

The continuation configuration in [`.circleci/continue_config.yml`](.circleci/continue_config.yml) defines the jobs selected by those parameters.

### Client: build and test

The client workflow uses Node.js 22. It installs dependencies with `npm ci`, builds the Vite app with `npm run build`, then runs the Vitest suite with `npm test`. It does not publish a client image on this branch.

### Server: test and publish

The server workflow runs on Node.js 22 with a MySQL 8 service container. It waits for MySQL, creates the application database user, loads `server/db/init.sql`, and runs the Mocha integration tests. Only after the tests pass does the workflow build the production target in `server/Dockerfile` and publish the image to Docker Hub.

The image name is `$DOCKERHUB_USERNAME/dynamic-config`. The tag is read from `server/package.json`; the workflow publishes both that version tag and `latest`.

## Configure CircleCI

Connect the repository to CircleCI and configure these project environment variables:

| Variable | Purpose |
| --- | --- |
| `MYSQL_USER` | Database user used by the server tests |
| `MYSQL_PASSWORD` | Password for the database user |
| `MYSQL_DATABASE` | Database name; keep it consistent with `server/db/init.sql` |
| `DOCKERHUB_USERNAME` | Docker Hub account used to publish the server image |
| `DOCKERHUB_PASSWORD` | Docker Hub credential used by the publishing job |

Keep credentials in CircleCI project settings; do not commit them to the repository.

## Run checks locally

The client build and tests can be run with:

```bash
cd client
npm ci
npm run build
npm test -- --run
```

The server integration tests require a reachable MySQL database and the connection variables above. When running outside CircleCI, set `MYSQL_HOST` to the host where that database is reachable. From `server/`, install dependencies and run the test suite:

```bash
npm ci
npm test
```

The root `npm test` script runs the server suite followed by the client suite.
