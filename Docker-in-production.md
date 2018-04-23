The VM provided to us by the VIP IT department is a member of a Docker Swarm, meaning that we can connect to the swarm remotely with any of our machines and inspect the services inside. This allows anyone on our team to interact with the live production stack and communicate with the services deployed to it directly. In the future, we can add new nodes (new physical hosts running Docker) to our Swarm, to have high-availability deployments over multiple machines.

# Getting added to our Docker Hub organization

First, have someone on the team add you to our Docker Hub organization. You'll need a Docker ID to do so, so [create one here], and tell whoever is in charge what your Docker ID is. This will be needed for any deployments, as you'll be pushing images to our private repositories as part of the deployment process.

If you're using a version of Docker on Windows or macOS, you can sign into your Docker ID with the GUI for Docker. In macOS, this lies in your menubar, whereas in Windows, this (probably) lies in your system tray. Then, you'll be able to swap to the `gatechswapr` organization in the same UI, allowing you to open a connection to the Docker swarm.

[create one here]: <https://hub.docker.com/register/>

# Connecting to our Docker swarm

If you want to configure your terminal session to use the Docker swarm, there is a convenient script called `prod-docker.sh` in the root of the provisioning repository. Run:

```bash
source prod-docker.sh
```

This script sets some Docker configuration environment variables to communicate with our production swarm locally. Note that you may not be able to connect off-campus without the use of a VPN.

You'll then be able to use regular `docker` commands to communicate with our swarm. This connection only persists as long as your terminal session is active. To use your local Docker host, you can either start a new terminal session, or unset any environment variables set in `prod-docker.sh`.

# A quick test

To test your connectivity to the swarm, run the following command after connecting, and verify the output. You should see at least one node available in our swarm.

```bash
$ docker node ls

ID                            HOSTNAME            STATUS              AVAILABILITY        MANAGER STATUS
xxxxxxxxxxxxxxxxxxxxxxxxx *   swapr               Ready               Active              Leader
```

# Deploying

## Step 1: Testing

The first step of any deployment is to test, of course! Make sure that any existing tests are passing with new code, and that new tests have been written to cover any new code written.

## Step 2: Building images

Container images should be built from the verified-working release code for all services with updates, and then pushed to their respective repositories in [our Docker Hub organization].

For most purposes, you can use [[swaprcli]] to build and push images without having to memorize Docker commands. Make sure to read the guide on [[swaprcli]] to learn how to install it before using it.

From the provisioning directory:

```bash
python -m swaprcli images build
```

This command will build images for all containers that are not pulled from public Docker Hub repositories. Make sure to read the output and look for any errors that may have occurred when building container images. Troubleshoot any errors before pushing the images.

[our Docker Hub organization]: <https://hub.docker.com/u/gatechswapr/dashboard/>

## Step 3: Pushing images

To push images:

```bash
python -m swaprcli images push
```

This command will push the latest local builds of container images to our Docker Hub repositories.

## Step 4: Deploying

Make sure you're connected to our Docker Swarm as shown at the beginning of this page.

To deploy our stack, run from the provisioning directory:

```bash
python -m swaprcli production deploy
```

Make sure that any database migrations are run immediately after deploying. To do so:

```bash 
docker exec -ti swapr_backend.1.$(docker service ps -f 'name=swapr_backend.1' swapr_backend -q --no-trunc | head -n1) sequelize db:migrate
```

## Step 5: Sanity check

Make sure everything is working. If something is broken, use `docker` commands to view logs and troubleshoot what's going on:

```bash
docker service swapr_www logs backend
```

Good luck!