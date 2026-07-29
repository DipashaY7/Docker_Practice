# Build images and start all containers in detached mode
docker compose up -d --build

# Start containers (without rebuilding)
docker compose up -d

# Stop and remove containers, networks
docker compose down

# Stop and remove containers, networks, AND volumes
docker compose down -v

# List running services from compose file
docker compose ps

# Pull images for all services in compose file
docker compose pull
