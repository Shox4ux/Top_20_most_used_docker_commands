### 🚀 Top 20 Most Used Docker / Docker Compose Commands

**Start all services in background (detached mode)**

```bash
docker compose up -d
```

**Rebuild images and start services (most common in development)**

```bash
docker compose up -d --build
```

**Start services and show logs in terminal (foreground mode)**

```bash
docker compose up
```

**Stop and remove containers + networks**

```bash
docker compose down
```

**Stop and remove containers + networks + volumes (⚠ deletes DB data)**

```bash
docker compose down -v
```

**Restart all services**

```bash
docker compose restart
```

**Restart only one service**

```bash
docker compose restart backend
```

**Show running services in docker compose**

```bash
docker compose ps
```

**View logs from all services**

```bash
docker compose logs
```

**Follow logs live (real-time logs)**

```bash
docker compose logs -f
```

**Follow logs live for one service**

```bash
docker compose logs -f backend
```

**Show only last 100 lines of logs**

```bash
docker compose logs --tail=100
```

**Build images only (without running containers)**

```bash
docker compose build
```

**Build images without using cache (clean rebuild)**

```bash
docker compose build --no-cache
```

**Pull latest images from Docker Hub**

```bash
docker compose pull
```

**Execute command inside running service container**
  *Here {backend} is name of the container
```bash
docker compose exec backend python main.py
```

**Open bash terminal inside running container**
  *Here {backend} is name of the container
```bash
docker compose exec backend bash
```

**Open sh terminal (used for Alpine Linux containers)**
  *Here {backend} is name of the container
```bash
docker compose exec backend sh
```

**Run database migrations inside container (example: Alembic)**
  *Here {backend} is name of the container
```bash
docker compose run --rm backend alembic upgrade head
```

---


