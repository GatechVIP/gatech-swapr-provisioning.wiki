The VM provided to us by the VIP IT department is a member of a swarm created in Docker Cloud, meaning that we can connect to the swarm remotely with any of our machines and inspect the services inside. This allows anyone authorized to our Docker Cloud organization to interact with the live production stack and communicate with the services deployed to it directly.

# Getting started

First, have someone on the team add you to our Docker Cloud account. You'll need a Docker ID to do so, so [create one here], and tell someone what your ID is.

If you're using a version of Docker on Windows or macOS, you can sign into your Docker ID with the GUI for Docker. In macOS, this lies in your menubar, whereas in Windows, this (probably) lies in your system tray. Then, you'll be able to swap to the `gatechswapr` organization in the same UI, allowing you to open a connection to the Docker swarm.

[create one here]: <https://hub.docker.com/register/>

# Connecting manually

If you want to configure your terminal session to use the Docker swarm, you can do so another way. Simply enter the following into your terminal:

```bash
docker run --rm -ti -v /var/run/docker.sock:/var/run/docker.sock -e DOCKER_HOST dockercloud/client gatechswapr/production
```

This command will output a command to set the `DOCKER_HOST` environmental variable to use a proxy container, `dockercloud/client`, which connects to our `gatechswapr/production` swarm as a manager node. Run that command.

Then, you'll be able to use regular `docker` commands to communicate with our swarm.

# A quick test

To test your connectivity to the swarm, run the following command after connecting, and verify the output:

```bash
$ docker node ls

ID                            HOSTNAME            STATUS              AVAILABILITY        MANAGER STATUS
lk14nykugwdah18mnf64csqd6 *   swapr               Ready               Active              Leader
```

If you want to view what containers are running on our production node, affectionately known as `swapr`, you can run `docker node ps swapr`.

# Conclusion

Now, you have the tools needed to connect your terminal session to our production swarm. Documentation on deploying is coming soon.