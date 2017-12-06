All of the following commands should be run in the root provisioning repository.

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