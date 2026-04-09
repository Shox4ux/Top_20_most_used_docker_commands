# Top_20_most_used_docker_commands

Start all services in background (detached mode)
``bash
docker compose up -d
``
Rebuild images and start services (most common in development)
docker compose up -d --build
Start services and show logs in terminal (foreground mode)
docker compose up
Stop and remove containers + networks
docker compose down
Stop and remove containers + networks + volumes (⚠ deletes DB data)
docker compose down -v
Restart all services
docker compose restart
Restart only one service
docker compose restart backend
Show running services in docker compose
docker compose ps
View logs from all services
docker compose logs
Follow logs live (real-time logs)
docker compose logs -f
Follow logs live for one service
docker compose logs -f backend
Show only last 100 lines of logs
docker compose logs --tail=100
Build images only (without running containers)
docker compose build
Build images without using cache (clean rebuild)
docker compose build --no-cache
Pull latest images from Docker Hub
docker compose pull
Execute command inside running service container
docker compose exec backend python main.py
Open bash terminal inside running container
docker compose exec backend bash
Open sh terminal (used for Alpine Linux containers)
docker compose exec backend sh
Run one-time container and remove it after exit
docker compose run --rm backend bash
Run database migrations inside container (example: Alembic)
docker compose run --rm backend alembic upgrade head
