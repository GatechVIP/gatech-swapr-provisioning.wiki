# Docker Compose (development environments)

## General improvements
- Make sure that that `config.json` located in `config/backend-config.json` is correct and can be used for all build configurations, or update environmental compose files to use separate versions of this file.
- Add appropriate environmental variables based on build configurations.
- Set secret key in backend config.json based on environment.

## Environment: Development
- Look into using a `client-watch` container to live build the client in the development environment
    - Make sure files are updated in the container when they are updated on the host -- fs polling may be an issue here depending on Docker's implementation of `ADD` in a Dockerfile
    - In development configure `www` to proxy to `client-watch` for static files

# Docker Stack (deployed environments)

## Environment: Production
- Create `docker-compose.production.yml` stack file for production settings
    - Make sure to use client `dist`
    - Look into using a `client-build` container to build the client in the development environment
    - Use port `80` and `443` for nginx
    - Docker secrets
- Provision SSL certificate for `swapr.vip.gatech.edu` and add to the repo OR to secrets
- After creating the stack file:
    - We need to set the UID and GID of any secrets for the backend service to `1000`
    - Secrets for the db and backend services should be configured, with `{env_var}_FILE` environment variables set to the path of the secret -- use node get-docker-secret package

# Documentation
- Write more technical notes about the way SWAPR works (calibration algo, etc.)
