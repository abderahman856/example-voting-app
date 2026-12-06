# Example Voting App

A simple distributed application running across multiple Docker containers.

## Getting started

Download [Docker Desktop](https://www.docker.com/products/docker-desktop) for Mac or Windows. [Docker Compose](https://docs.docker.com/compose) will be automatically installed. On Linux, make sure you have the latest version of [Compose](https://docs.docker.com/compose/install/).

This solution uses Python, Node.js, .NET, with Redis for messaging and Postgres for storage.

Run in this directory to build and run the app:

```shell
docker compose up
```

The `vote` app will be running at [http://localhost:8080](http://localhost:8080), and the `results` will be at [http://localhost:8081](http://localhost:8081).

Alternately, if you want to run it on a [Docker Swarm](https://docs.docker.com/engine/swarm/), first make sure you have a swarm. If you don't, run:

```shell
docker swarm init
```

Once you have your swarm, in this directory run:

```shell
docker stack deploy --compose-file docker-stack.yml vote
```

## Run the app in Kubernetes

The folder k8s-specifications contains the YAML specifications of the Voting App's services.

Run the following command to create the deployments and services. Note it will create these resources in your current namespace (`default` if you haven't changed it.)

```shell
kubectl create -f k8s-specifications/
```

The `vote` web app is then available on port 31000 on each host of the cluster, the `result` web app is available on port 31001.

To remove them, run:

```shell
kubectl delete -f k8s-specifications/
```

## Architecture

![Architecture diagram](architecture.excalidraw.png)

* A front-end web app in [Python](/vote) which lets you vote between two options
* A [Redis](https://hub.docker.com/_/redis/) which collects new votes
* A [.NET](/worker/) worker which consumes votes and stores them in…
* A [Postgres](https://hub.docker.com/_/postgres/) database backed by a Docker volume
* A [Node.js](/result) web app which shows the results of the voting in real time

## Notes

The voting application only accepts one vote per client browser. It does not register additional votes if a vote has already been submitted from a client.

This isn't an example of a properly architected perfectly designed distributed app... it's just a simple
example of the various types of pieces and languages you might see (queues, persistent data, etc), and how to
deal with them in Docker at a basic level.



## Docker Smoke Test Assessment

### Objective
Implemented a GitHub Actions workflow to build and smoke-test the Vote application Docker image.

### Implementation
- Created a GitHub Actions workflow triggered by `pull_request`.
- Used `ubuntu-24.04` as the runner.
- Built the existing Dockerfile at `./vote/Dockerfile` using `./vote` as the build context.
- Started the Docker container and mapped host port `8080` to container port `80`.
- Used `curl` with a bounded retry loop to verify the application returned HTTP 200.
- Captured container logs on failure.
- Added automatic container cleanup using `if: always()`.

### Verification
- **GitHub Actions result:** Passed (green check).
- **Branch:** `assessment-ci`
- **Commit:** `c59aed5`
- **Workflow:** `.github/workflows/assessment-ci.yml`
- **Pull request:** https://github.com/abderahman856/example-voting-app/pull/1

### Environment
- GitHub Actions runner: `ubuntu-24.04`
- Docker: 28.0.4
- Application: Vote
- Container port: `80`
- Host port: `8080`

### Scope
The assessment was completed using the existing Vote application Dockerfile. No custom Dockerfile, image publishing, deployment, external infrastructure, or secrets were required.