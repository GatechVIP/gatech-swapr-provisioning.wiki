# Our Docker stack

Our stack uses Docker Compose for provisioning local development environments and Docker Stack for deploying to external Docker hosts.

This document will describe what containers make up the stack, what they do, and how they interact with each other

## Containers

Our stack is currently made up of 3 containers.

### PostgreSQL server (db)

Runs a stock `postgresql` container from Docker. Communicates with `backend` via private networking.

Note that the `db` container does not expose itself to the host machine by default. This will be fixed in a future update to the stack definition so that the database can be accessed locally for testing purposes. 

### nginx proxy (www)

Based on the `nginx` container. Serves our static files, and also proxies relevant requests to the backend. Communicates with `backend` via private networking.

**Development**
- **HTTPS port:** 8443
- **Served at:** swapr-dev.vip.gatech.edu

### backend

This container is built from the `gatech-swapr-server-node` submodule. It is based on a `node` image from Docker for Node 8. This functions as an internal container, as it only communicates with the `db` and `www` containers through private networking.

### test

Defined in `docker-compose.test.yaml`. Built similarly to the backend service, with a few key differences:

- Does not persist the state of the database
- Uses a separate database for testing
- Meant to be run with `docker-compose run` as a one-off container

## Future ideas for containers

### client-watch

A container used to watch the client files and automatically build them when they are updated, so that the development environment does not need to be restarted to apply changes. Would be run as part of the development stack.

### client-build

A container used to build the client with production settings prior to a deploy. Would be run before the `www` container is run, and would put the files into a volume that the `www` container has access to.