---
name: docker-management
description: Manage Docker containers, images, volumes, and networks using the Docker CLI on the local machine. Use this skill for any Docker-related task: listing containers, starting/stopping/restarting them, viewing logs, inspecting configurations, managing images, checking resource usage, or running commands inside containers.
---

# Docker Management Skill

This skill helps you manage Docker on the local machine using `docker` CLI commands.

## Available Operations

### Containers

**List all containers (running and stopped):**
```bash
docker ps -a
```

**List only running containers:**
```bash
docker ps
```

**Start a container:**
```bash
docker start <container_name_or_id>
```

**Stop a container:**
```bash
docker stop <container_name_or_id>
```

**Restart a container:**
```bash
docker restart <container_name_or_id>
```

**Remove a stopped container:**
```bash
docker rm <container_name_or_id>
```

**Inspect container details (ports, volumes, env vars, network):**
```bash
docker inspect <container_name_or_id>
```

**View container resource usage (CPU, memory):**
```bash
docker stats --no-stream
```

**Execute a command inside a running container:**
```bash
docker exec -it <container_name_or_id> <command>
```

### Logs

**View recent logs:**
```bash
docker logs --tail 100 <container_name_or_id>
```

**Follow logs in real time (use for short monitoring windows):**
```bash
docker logs --tail 50 -f <container_name_or_id>
```

**View logs with timestamps:**
```bash
docker logs --timestamps --tail 100 <container_name_or_id>
```

**Filter logs since a specific time:**
```bash
docker logs --since 1h <container_name_or_id>
```

### Images

**List local images:**
```bash
docker images
```

**Pull an image:**
```bash
docker pull <image_name>:<tag>
```

**Remove an image:**
```bash
docker rmi <image_name_or_id>
```

**Inspect an image:**
```bash
docker image inspect <image_name_or_id>
```

### Networks

**List networks:**
```bash
docker network ls
```

**Inspect a network:**
```bash
docker network inspect <network_name>
```

### Volumes

**List volumes:**
```bash
docker volume ls
```

**Inspect a volume:**
```bash
docker volume inspect <volume_name>
```

### Docker Compose

**View running services:**
```bash
docker compose ps
```

**Start all services:**
```bash
docker compose up -d
```

**Stop all services:**
```bash
docker compose down
```

**View logs for a specific service:**
```bash
docker compose logs --tail 100 <service_name>
```

## Workflow Guidelines

- Always run `docker ps -a` first to identify container names and IDs before acting on them.
- When the user asks about errors or issues, check logs with `docker logs --tail 200 <container>`.
- When stopping containers that may have dependents, check network connections with `docker network inspect` first.
- Prefer container names over IDs in responses — they are more readable.
- If a command requires confirmation or produces interactive output, avoid `-i` flags in non-interactive contexts.
- When showing `docker stats`, always use `--no-stream` to get a single snapshot instead of a live stream.
