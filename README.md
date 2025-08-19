

---

# Step 1 — Dockerize Node.js & React + docker-compose + Nginx reverse proxy


> **Assumptions**: backend listens on `PORT=3000`; frontend is built to static files and served by Nginx; Nginx reverse‑proxies `/api` → backend.

---

## Backend — Multi‑stage Dockerfile (Node.js)

```dockerfile
# repo/backend/Dockerfile
# --- Builder stage ---
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY . .

# --- Runtime stage ---
FROM node:20-alpine
ENV NODE_ENV=production
# Create non-root user
RUN addgroup -S app && adduser -S app -G app
WORKDIR /app
COPY --from=builder /app /app
# Drop privileges
USER app
EXPOSE 3000
HEALTHCHECK --interval=30s --timeout=3s --retries=3 CMD wget -qO- http://localhost:3000/health || exit 1
CMD ["node", "src/index.js"]
```

### Example minimal Express server

```js
// repo/backend/src/index.js
import express from 'express';
const app = express();
app.get('/health', (req,res) => res.json({status:'ok'}));
app.get('/api/hello', (req,res) => res.json({message:'Hello from API'}));
app.listen(process.env.PORT || 3000, () => console.log('API up on 3000'));
```

---

## Frontend — Multi‑stage Dockerfile (React → Nginx static)

> If using Vite (recommended). For CRA, replace build command accordingly.

```dockerfile
# repo/frontend/Dockerfile
# --- Builder ---
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

# --- Nginx Static Runtime ---
FROM nginx:1.27-alpine
# Copy built static assets
COPY --from=builder /app/dist /usr/share/nginx/html
# Optional: default.conf could be added if you want SPA routing
# USER nginx  # (nginx image runs as root by default; keep root if binding to 80 inside container)
EXPOSE 80
HEALTHCHECK --interval=30s --timeout=3s --retries=3 CMD wget -qO- http://localhost/ || exit 1
```

---

## Nginx Reverse Proxy (frontdoor)

* Acts as the single public entrypoint.
* Serves React static site on `/` (from `frontend` container) **OR** you can keep Nginx only as a reverse proxy and keep React inside Nginx (above). To keep things clean, we’ll:

  * Use **one Nginx** as reverse proxy → proxy `/` to `frontend:80` and `/api` to `backend:3000`.

```nginx
# repo/nginx/nginx.conf
worker_processes auto;
error_log /var/log/nginx/error.log warn;
pid /var/run/nginx.pid;

events {
    worker_connections 1024;
}

http {
    include       /etc/nginx/mime.types;
    default_type  application/octet-stream;
    sendfile        on;
    keepalive_timeout  65;
    gzip on;
    gzip_types text/plain application/javascript text/css application/json;

    upstream frontend_upstream {
        server frontend:80;
    }
    upstream backend_upstream {
        server backend:3000;
    }

    server {
        listen 80;
        server_name _;

        # Serve React
        location / {
            proxy_pass http://frontend_upstream;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
        }

        # Proxy API
        location /api/ {
            proxy_pass http://backend_upstream;
            proxy_http_version 1.1;
            proxy_set_header Connection "";
            proxy_set_header Host $host;
        }

        # Health
        location /nginx-health {
            return 200 'ok';
            add_header Content-Type text/plain;
        }
    }
}
```

---

## docker-compose.yml

```yaml
# repo/docker-compose.yml
version: "3.9"
services:
  backend:
    build:
      context: ./backend
      dockerfile: Dockerfile
    image: myorg/backend:latest
    environment:
      - NODE_ENV=production
      - PORT=3000
    expose:
      - "3000"
    restart: unless-stopped

  frontend:
    build:
      context: ./frontend
      dockerfile: Dockerfile
    image: myorg/frontend:latest
    expose:
      - "80"
    restart: unless-stopped

  nginx:
    image: nginx:1.27-alpine
    depends_on:
      - frontend
      - backend
    ports:
      - "80:80"
    volumes:
      - ./nginx/nginx.conf:/etc/nginx/nginx.conf:ro
    restart: unless-stopped

networks:
  default:
    name: appnet
```

### .env (example – do not commit secrets)

```
# repo/.env
NODE_ENV=production
API_BASE_URL=/api
```

---

## Ubuntu 20.04 Setup Commands

```bash
# 1) Install Docker
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER

# 2) Install docker-compose (plugin)
sudo apt-get update && sudo apt-get install -y docker-compose-plugin

# 3) Clone repo and build
cd ~/repo
docker compose build

# 4) Run
docker compose up -d

# 5) Test
curl http://localhost/nginx-health
curl http://localhost/api/hello
```

> **TLS (optional, nice-to-have)**: add a `certbot` container or run Nginx behind a cloud load balancer/Cloudflare and terminate TLS there.

---

# Step 2 — GitLab CI/CD with Self‑Hosted Runner (VM)

## Runner Setup (on your Ubuntu VM)

```bash
# Install & register GitLab Runner
curl -L https://packages.gitlab.com/install/repositories/runner/gitlab-runner/script.deb.sh | sudo bash
sudo apt-get install -y gitlab-runner

# Register the runner (get token from GitLab: Settings > CI/CD > Runners)
sudo gitlab-runner register \
  --non-interactive \
  --url "https://gitlab.com/" \
  --registration-token "<REG_TOKEN>" \
  --executor "shell" \
  --description "vm-shell-runner" \
  --tag-list "vm,shell" \
  --run-untagged="true" \
  --locked="false"

sudo systemctl enable --now gitlab-runner
```

> **Why shell executor?** Simple and fast for VM deployments. For containerized builds, use `docker` executor + `docker:dind`.

---

## Secure Deployment Model

* Runner has **SSH access** to the target server (same VM or another VM).
* GitLab CI pulls code, builds Docker images, pushes to **GitLab Container Registry** (or ECR/GHCR), then **SSH/rsync** the compose files and runs `docker compose pull && up -d` on the server.
* Use **CI/CD variables** for secrets (no plaintext in `.gitlab-ci.yml`).

---

## `.gitlab-ci.yml` (full example)

```yaml
stages: [lint, test, build, containerize, deploy]

variables:
  DOCKER_DRIVER: overlay2
  DOCKER_TLS_CERTDIR: ""
  IMAGE_TAG: $CI_COMMIT_SHORT_SHA

cache:
  key: ${CI_COMMIT_REF_SLUG}
  paths:
    - node_modules/

# 1) Lint & Test (example scripts only)
lint:
  stage: lint
  tags: [vm, shell]
  script:
    - echo "Run linters here (eslint, etc.)"

unit_tests:
  stage: test
  tags: [vm, shell]
  script:
    - echo "Run unit tests here (npm test)"

# 2) Build Docker images and push to registry
containerize:
  stage: containerize
  tags: [vm, shell]
  before_script:
    - echo "$CI_REGISTRY_PASSWORD" | docker login -u "$CI_REGISTRY_USER" --password-stdin $CI_REGISTRY
  script:
    - docker build -t $CI_REGISTRY_IMAGE/backend:$IMAGE_TAG ./backend
    - docker build -t $CI_REGISTRY_IMAGE/frontend:$IMAGE_TAG ./frontend
    - docker push $CI_REGISTRY_IMAGE/backend:$IMAGE_TAG
    - docker push $CI_REGISTRY_IMAGE/frontend:$IMAGE_TAG
  artifacts:
    reports:
      dotenv: deploy.env
  after_script:
    - echo "IMAGE_TAG=$IMAGE_TAG" > deploy.env

# 3) Deploy via SSH to server with docker compose
.deploy_template: &deploy_template
  stage: deploy
  tags: [vm, shell]
  before_script:
    - eval $(ssh-agent -s)
    - echo "$SSH_PRIVATE_KEY" | tr -d '\r' | ssh-add -
    - mkdir -p ~/.ssh && chmod 700 ~/.ssh
    - echo -e "Host *\n\tStrictHostKeyChecking no\n" > ~/.ssh/config

prod_deploy:
  <<: *deploy_template
  script:
    - scp -o StrictHostKeyChecking=no docker-compose.yml ubuntu@$DEPLOY_HOST:~/repo/docker-compose.yml
    - ssh ubuntu@$DEPLOY_HOST "docker login $CI_REGISTRY -u $CI_REGISTRY_USER -p $CI_REGISTRY_PASSWORD && \
        export TAG=$IMAGE_TAG && \
        sed -i 's#myorg/backend:latest#'$CI_REGISTRY_IMAGE'/backend:'$IMAGE_TAG'#' ~/repo/docker-compose.yml && \
        sed -i 's#myorg/frontend:latest#'$CI_REGISTRY_IMAGE'/frontend:'$IMAGE_TAG'#' ~/repo/docker-compose.yml && \
        docker compose -f ~/repo/docker-compose.yml pull && \
        docker compose -f ~/repo/docker-compose.yml up -d --remove-orphans && \
        docker image prune -f"
  environment:
    name: production
  when: manual
  only:
    - main
```

### Required CI/CD Variables (GitLab → Settings → CI/CD → Variables)

* `CI_REGISTRY_USER`, `CI_REGISTRY_PASSWORD` (GitLab registry creds)
* `SSH_PRIVATE_KEY` (PEM for `ubuntu` user on target VM)
* `DEPLOY_HOST` (e.g., `1.2.3.4`)

> **Hardening tips**: Limit runner to your project, use protected variables, rotate keys, and ensure the deploy VM security group/firewall only allows SSH from trusted IPs.

---

# Step 3 — Distributed Hosting Plan for Laravel (Nginx, PHP‑FPM, Redis, MySQL, Elasticsearch)

## Goals

* **Secure**: least privilege, encrypted traffic, secrets management.
* **Scalable**: horizontal app scaling, managed DB/cache, stateless web tier.
* **Cost‑effective**: right-sized instances, autoscaling, managed services where it helps, avoid over‑provisioning.

---

## High‑Level Architecture

```
[Internet]
   |
[CDN/Edge: CloudFront/Cloudflare]
   |
[ALB/Reverse Proxy]
   |
[VPC]
 ┌──────────────────────────────────────────┐
 | Public Subnets:                         |
 |  - ALB                                  |
 |  - Bastion (optional)                   |
 |-----------------------------------------|
 | Private Subnets:                        |
 |  - Nginx + PHP-FPM ASG / ECS / EKS      |
 |  - Redis (ElastiCache)                  |
 |  - Elasticsearch/OpenSearch             |
 |  - RDS MySQL (Multi-AZ)                 |
 |  - SQS workers (queue consumers)        |
 └──────────────────────────────────────────┘
       |            |             |
     Secrets     Metrics        Logs
 (AWS SM/SSM)  (CloudWatch)  (CloudWatch/ELK)
```

### Component Choices

* **Web Server + PHP‑FPM**:

  * Option A (VMs): Auto Scaling Group of EC2 (Amazon Linux 2) running Nginx + PHP‑FPM as separate services. Use **Launch Template** + **User Data** to bootstrap.
  * Option B (Containers): ECS on Fargate (simpler ops) or EKS if you already have k8s skills.
* **MySQL**: Amazon **RDS MySQL** Multi‑AZ (start with `db.t3.medium`, GP3 storage, enable automated backups).
* **Redis**: Amazon **ElastiCache for Redis** (cache + session + queue). Start with single‑node, add replica / cluster mode as traffic grows.
* **Search**: **Amazon OpenSearch Service** (Elasticsearch‑compatible). Choose small instance (e.g., `t3.small.search`) and scale as needed.
* **Queue**: **SQS** (with Laravel Queue workers / Horizon) for async jobs.
* **Static/User uploads**: store in **S3**; serve via **CloudFront** with signed URLs if needed.

---

## Security Design

* **Network segmentation**: Public subnets only for ALB/Bastion; all app and data tiers in **private subnets**.
* **Security Groups**:

  * ALB → allow 80/443 from Internet.
  * App SG → allow 80/9000 (Nginx↔PHP‑FPM) **from ALB SG only**.
  * DB SG → allow 3306 **from App SG only**.
  * Redis SG → allow 6379 **from App SG only**.
  * OpenSearch SG → allow 443 **from App SG/Bastion only**.
* **Secrets**: Store DB creds, app key, Redis URL in **AWS Secrets Manager** / **SSM Parameter Store**; load at runtime (env injection).
* **TLS**: ACM cert on ALB; enforce HTTPS, HSTS at Nginx.
* **Least Privilege IAM**: Separate roles for EC2/ECS tasks with minimal permissions (S3 read/write buckets, SSM read for parameters, CloudWatch logs).
* **Backups & DR**: RDS automated backups + snapshots, S3 versioning, OpenSearch snapshots to S3.

---

## Scalability Plan

* **Stateless app tier**: Store sessions/cache in Redis (not on disk). No local user uploads—use S3.
* **Auto Scaling**:

  * For EC2: target tracking on CPU/RPS; min=2 across 2 AZs.
  * For ECS/Fargate: Service Auto Scaling on metrics (CPU, ALB request count).
* **DB scaling**: start small; monitor with Performance Insights; add read replica(s) if needed.
* **Redis scaling**: enable replicas; use cluster mode for high throughput.
* **Search scaling**: adjust instance size; add dedicated master if needed.
* **Caching strategy**: application‑level caches for heavy queries; CloudFront for static assets.

---

## Cost Optimization

* Right‑size instances (e.g., `t3/t4g` burstables for app, `t4g.small` for small ECS tasks if ARM‑ready).
* **Reserved/Save Plans** for predictable workloads (DB), **Spot** for workers.
* Autoscaling schedules (lower capacity at night/weekends if traffic predictable).
* GP3 storage with tuned IOPS; disable Multi‑AZ in non‑prod.
* Consolidate logs/metrics in CloudWatch (avoid over‑provisioned ELK unless needed).

---

## Laravel Container Example (if containerized)

```yaml
# docker-compose.laravel.yml (pattern for local/prod-like)
version: "3.9"
services:
  nginx:
    image: nginx:1.27-alpine
    ports: ["80:80"]
    volumes:
      - ./nginx.conf:/etc/nginx/conf.d/default.conf:ro
      - ./src:/var/www/html:ro
    depends_on: [php]

  php:
    image: php:8.3-fpm-alpine
    working_dir: /var/www/html
    volumes:
      - ./src:/var/www/html
    environment:
      - APP_ENV=production
      - APP_KEY=${APP_KEY}
      - DB_HOST=mysql
      - DB_DATABASE=app
      - DB_USERNAME=app
      - DB_PASSWORD=${DB_PASSWORD}
      - REDIS_HOST=redis

  redis:
    image: redis:7-alpine

  mysql:
    image: mysql:8
    environment:
      MYSQL_DATABASE: app
      MYSQL_USER: app
      MYSQL_PASSWORD: ${DB_PASSWORD}
      MYSQL_ROOT_PASSWORD: ${DB_ROOT_PASSWORD}
    volumes:
      - dbdata:/var/lib/mysql

  horizon:
    image: php:8.3-cli-alpine
    working_dir: /var/www/html
    command: sh -lc "php artisan horizon"
    depends_on: [php, redis]
    environment:
      - REDIS_HOST=redis
    volumes:
      - ./src:/var/www/html

volumes:
  dbdata:
```

> In production on AWS: replace MySQL with **RDS**, Redis with **ElastiCache**, and mount **no local volumes**; use images built in CI and deploy via ECS/EKS/ASG.

---

## Nginx for Laravel (snippet)

```nginx
server {
    listen 80 default_server;
    server_name _;
    root /var/www/html/public;

    index index.php index.html index.htm;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location ~ \.php$ {
        include fastcgi_params;
        fastcgi_pass php:9000; # or unix:/run/php/php8.3-fpm.sock;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        fastcgi_param PATH_INFO $fastcgi_path_info;
    }

    location ~* \.(jpg|jpeg|png|gif|css|js|ico|svg)$ {
        expires 7d;
        access_log off;
    }
}
```



**Need a repo template zipped with these files?** Say the word and I’ll populate filenames with minimal working examples you can drop into a project.
