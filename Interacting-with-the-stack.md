Since we use a containerized infrastructure, interacting with various parts of the stack (like running database migrations, or opening a database shell) requires that we "step into" the containers in order to execute commands on them.

This document's goal is to list out common commands that can be used to perform operations within the containers in our stack.

All of the following commands should be run in the root directory of the provisioning repository.

# Running our stack

Docker gives us two options for running our stack: either in the foreground or as a background daemon.

The difference between these two options is negligible.

## Running the stack in the foreground

**Command:** `docker-compose up --build`

Starting the stack in the foreground shows all output from all containers in the terminal window in which it is executed. Stopping the stack can be done by issuing a `Ctrl-C`.

_Note: The `--build` flag ensures that we rebuild any custom containers whenever the stack is started. This is optional unless any Dockerfiles have been changed, so it is recommended that you use the flag anyways._

## Running the stack in the background (as a daemon)

**Command:** `docker-compose up -d --build`

Runs the stack in a background daemon, with no output visible to the terminal. See below for how to access the logs on demand.

## Viewing logs for the stack (running as daemon)

**Command:** `docker-compose logs -f`

Shows and follows the logs interactively for all running containers in the stack.

## Stopping the stack

**Command:** `docker-compose down`

Stops any containers in the stack that are running in the background

# General commands

In order to run a command in a Docker container

```bash
# Start the stack in the foreground
docker-compose up --build

# Start the stack as a daemon
docker-compose up -d --build

# Stop the stack (when in daemon mode)
docker-compose down

# Follow logs for stack running in daemon mode
docker-compose logs -f

# Spawn a shell in the currently-running backend container
docker-compose exec backend bash

# Run database migrations on the backend
docker-compose run backend sequelize db:migrate

# Open a shell to Postgres
docker-compose exec db psql -U swapr -d swapr_dev
```