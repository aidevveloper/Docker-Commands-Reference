# DevOps & MLOps Blueprint - Docker Commands Reference

## Basic Docker Commands

### Images
```bash
# List images
docker images

# Pull an image
docker pull <image_name>:<tag>

# Remove image
docker rmi <image_name>

# Build image from Dockerfile
docker build -t <image_name> .

# Search for images
docker search <term>
```

### Containers
```bash
# Run container
docker run <image_name>
docker run -d <image_name>                    # Run in background
docker run -it <image_name> bash              # Interactive with shell
docker run -p 8080:80 <image_name>           # Port mapping
docker run --name <container_name> <image>   # Named container
docker run --rm <image_name>                  # Auto-remove after exit

# List containers
docker ps                                     # Running containers
docker ps -a                                 # All containers

# Stop/Start containers
docker stop <container_id>
docker start <container_id>
docker restart <container_id>

# Remove containers
docker rm <container_id>
docker rm $(docker ps -aq)                   # Remove all stopped containers

# Execute commands in running container
docker exec -it <container_id> bash
```

### Container Management
```bash
# View container logs
docker logs <container_id>
docker logs -f <container_id>                # Follow logs

# Copy files
docker cp <container_id>:/path/file /host/path
docker cp /host/path <container_id>:/path/

# View container details
docker inspect <container_id>

# View container resource usage
docker stats
docker stats <container_id>
```

## Docker Compose Commands

### Basic Operations
```bash
# Start services
docker-compose up
docker-compose up -d                         # Run in background
docker-compose up --build                    # Build images before starting

# Stop services
docker-compose down
docker-compose down --volumes                # Also remove volumes
docker-compose down --rmi all                # Also remove images

# View status
docker-compose ps
docker-compose logs
docker-compose logs <service_name>
```

### Service Management
```bash
# Scale services
docker-compose up --scale <service>=<num>

# Restart services
docker-compose restart
docker-compose restart <service_name>

# Execute commands
docker-compose exec <service_name> bash

# Build services
docker-compose build
docker-compose build <service_name>
```

## System Management

### Docker Service Management
```bash
# Check Docker daemon status
systemctl status docker
systemctl start docker
systemctl stop docker
systemctl restart docker

# Check Docker processes
ps aux | grep docker
pgrep docker
pkill docker
```

### Cleanup Commands
```bash
# Remove unused containers
docker container prune
docker container prune -f                    # Force without confirmation

# Remove unused images
docker image prune
docker image prune -a                        # Remove all unused images
docker image prune -a -f                     # Force all unused images

# Remove unused volumes
docker volume prune
docker volume prune -f                       # Force without confirmation

# Remove unused networks
docker network prune
docker network prune -f                      # Force without confirmation

# Clean everything
docker system prune
docker system prune -f                       # Force without confirmation
docker system prune -a                       # Remove all unused data
docker system prune -a -f                    # Force all unused data
docker system prune -a -f --volumes          # Nuclear cleanup
```

### System Information
```bash
# System information
docker info
docker version

# Disk usage
docker system df
docker system df -v                          # Verbose output

# View running processes
docker ps
ps aux | grep docker
```

### Process Management
```bash
# Kill stuck Docker processes
pkill docker
pkill -f "docker-compose"
kill -9 <process_id>

# View Docker daemon logs
journalctl -u docker
journalctl -u docker -f                      # Follow logs
```

## Network Commands
```bash
# List networks
docker network ls

# Create network
docker network create <network_name>

# Remove network
docker network rm <network_name>

# Connect container to network
docker network connect <network_name> <container_id>
```

## Volume Commands
```bash
# List volumes
docker volume ls

# Create volume
docker volume create <volume_name>

# Remove volume
docker volume rm <volume_name>

# Inspect volume
docker volume inspect <volume_name>
```

## Dockerfile Commands
```dockerfile
# Common Dockerfile instructions
FROM <base_image>
WORKDIR /app
COPY . .
RUN <command>
EXPOSE <port>
CMD ["executable", "param1", "param2"]
ENTRYPOINT ["executable", "param1"]
ENV <key>=<value>
```

## Debugging Commands
```bash
# Container debugging
docker logs <container_id>
docker exec -it <container_id> sh
docker inspect <container_id>

# Process monitoring
docker top <container_id>
docker stats <container_id>

# Network debugging
docker network inspect <network_name>
docker port <container_id>
```

## Quick Patterns
```bash
# Remove all containers
docker rm -f $(docker ps -aq)

# Remove all images
docker rmi $(docker images -q)

# Stop all running containers
docker stop $(docker ps -q)

# Follow logs of all compose services
docker-compose logs -f

# Rebuild and restart compose services
docker-compose down && docker-compose up --build

# Enter running compose service
docker-compose exec <service_name> bash
```