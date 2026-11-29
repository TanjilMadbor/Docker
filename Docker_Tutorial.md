## This is a cheatsheet for docker that I have enhanced  using Generative AI. It will be used for quick look up.

# 🐳 Docker Tutorial: Images, Containers & Everything In Between

A beginner-friendly guide to Docker: what it is, how **images** and **containers** relate, where your packages, build files and environment variables live, and the commands you'll use every day.

---

## 📑 Table of Contents

1. [What is Docker?](#1-what-is-docker)
2. [Images vs Containers](#2-images-vs-containers)
3. [What Lives Where?](#3-what-lives-where)
4. [Image Layers](#4-image-layers)
5. [Writing a Dockerfile](#5-writing-a-dockerfile)
6. [The .dockerignore File](#6-the-dockerignore-file)
7. [Building and Running](#7-building-and-running)
8. [Environment Variables & .env Files](#8-environment-variables--env-files)
9. [Volumes: Keeping Data Safe](#9-volumes-keeping-data-safe)
10. [One Image, Many Containers](#10-one-image-many-containers)
11. [Docker Compose](#11-docker-compose)
12. [Container Lifecycle](#12-container-lifecycle)
13. [Debugging & Troubleshooting](#13-debugging--troubleshooting)
14. [Best Practices](#14-best-practices)
15. [Command Cheat Sheet](#15-command-cheat-sheet)
16. [Glossary](#16-glossary)

---

## 1. What is Docker?

**Docker** is a platform that packages an application together with everything it needs to run (runtime, libraries, system tools, code and config) into a single, portable unit.

**The problem it solves:**

> "It works on my machine!" 🤷

With Docker, if it works in a container on your laptop, it works the same way on your teammate's laptop, a test server or the cloud (Azure, AWS, GCP).

**Why developers use it:**

| Benefit | What it means |
|---|---|
| **Consistency** | Same environment everywhere: dev, test and production |
| **Isolation** | Each app runs in its own sandbox, so there are no dependency clashes |
| **Lightweight** | Containers share the host OS kernel, so they're much smaller and faster than virtual machines |
| **Portability** | Run anywhere Docker is installed |
| **Scalability** | Start 1 or 100 copies of the same app in seconds |

---

## 2. Images vs Containers

These are the two most important concepts in Docker.

### 🖼️ Image

An **image** is a **read-only template** (a blueprint) that contains:
- A base operating system layer (e.g. Alpine Linux, Ubuntu)
- Installed packages and dependencies
- Your application code and build output
- Default settings (working directory, startup command, exposed ports)

An image **does not run**. It just sits there, ready to be used.

### 📦 Container

A **container** is a **running (or stopped) instance of an image**. When you "run" an image, Docker:
1. Takes the read-only image
2. Adds a thin **writable layer** on top
3. Starts a process inside it (your app)

### 🍰 Analogies

| Concept | Analogy 1 | Analogy 2 (Programming) |
|---|---|---|
| **Dockerfile** | Recipe | Source code |
| **Image** | Cake mould / frozen meal | Class |
| **Container** | The actual cake you eat | Object (instance of the class) |

### 🔄 The Relationship

```
┌──────────────┐   docker build   ┌──────────────┐   docker run   ┌──────────────┐
│  Dockerfile  │ ───────────────► │    Image     │ ─────────────► │  Container   │
│  (recipe)    │                  │ (blueprint)  │                │  (running)   │
└──────────────┘                  └──────┬───────┘                └──────────────┘
                                         │
                                         ├──── docker run ────► Container #2
                                         │
                                         └──── docker run ────► Container #3
```

> ✅ **Key rule:** One image → **zero, one, or many** containers.
> Containers are created **from** images. Images don't "contain" containers.

---

## 3. What Lives Where?

A common beginner question is where packages, build files and environment files actually go.

| Thing | Where it lives | Why |
|---|---|---|
| Base OS (Alpine, Debian…) | **Image** | Foundation layer |
| Packages / dependencies (`npm install`, `pip install`, `apt-get`) | **Image** | Installed once at build time and shared by every container |
| Application source code | **Image** | Copied in with `COPY` |
| Build output (compiled JS, binaries, `dist/`) | **Image** | Produced during `docker build` |
| Default config (port, start command) | **Image** | Set with `EXPOSE`, `CMD`, `ENV` |
| Secrets / environment values (`.env`) | **Container (at runtime)** | Passed with `-e` or `--env-file`, never baked into the image |
| Temporary files created while running | **Container's writable layer** | ⚠️ Lost when the container is removed |
| Databases, uploads, logs you want to keep | **Volume** | Survives container deletion |

```
┌─────────────────────────────────────────┐
│          CONTAINER (running)            │
│  ┌───────────────────────────────────┐  │
│  │  Writable layer (temporary data)  │  │  ◄── deleted with container
│  ├───────────────────────────────────┤  │
│  │  Runtime env vars (.env)          │  │  ◄── injected at `docker run`
│  └───────────────────────────────────┘  │
│  ┌───────────────────────────────────┐  │
│  │  IMAGE LAYERS (read-only)         │  │
│  │   • App code + build output       │  │
│  │   • Packages / dependencies       │  │
│  │   • Base OS                       │  │
│  └───────────────────────────────────┘  │
└────────────────────┬────────────────────┘
                     │ mounted
              ┌──────▼──────┐
              │   VOLUME    │  ◄── persistent data, lives outside the container
              └─────────────┘
```

---

## 4. Image Layers

Images are built in **layers**. Each instruction in a Dockerfile (`FROM`, `RUN`, `COPY`…) creates a new layer stacked on the previous one.

```
Layer 5:  CMD ["node", "server.js"]
Layer 4:  COPY . .                    ← your code (changes often)
Layer 3:  RUN npm ci                  ← dependencies (changes sometimes)
Layer 2:  COPY package*.json ./
Layer 1:  FROM node:22-alpine         ← base (rarely changes)
```

**Why layers matter:**
- ⚡ **Caching:** Docker reuses unchanged layers, so rebuilds are fast.
- 💾 **Sharing:** Ten images built on `node:22-alpine` store that base layer only once.
- 🎯 **Order matters:** Put things that change **least** at the top and things that change **most** at the bottom.

See an image's layers:

```bash
docker history my-app:1.0
```

---

## 5. Writing a Dockerfile

A **Dockerfile** is a text file with step-by-step instructions for building an image.

### Example: Node.js / Express app

**Project structure:**
```
my-app/
├── Dockerfile
├── .dockerignore
├── .env
├── package.json
├── package-lock.json
└── server.js
```

**`Dockerfile`:**
```dockerfile
# 1. Start from an official, lightweight base image
FROM node:22-alpine

# 2. Set the working directory inside the image
WORKDIR /app

# 3. Copy only dependency files first (better layer caching)
COPY package*.json ./

# 4. Install production dependencies
RUN npm ci --omit=dev

# 5. Copy the rest of the application code
COPY . .

# 6. Default environment variable (non-secret)
ENV NODE_ENV=production

# 7. Document the port the app listens on
EXPOSE 3000

# 8. Run as a non-root user for security
USER node

# 9. Command that runs when a container starts
CMD ["node", "server.js"]
```

### Common Dockerfile Instructions

| Instruction | Purpose | Example |
|---|---|---|
| `FROM` | Base image (must be first) | `FROM python:3.12-slim` |
| `WORKDIR` | Set the working directory | `WORKDIR /app` |
| `COPY` | Copy files from your machine into the image | `COPY . .` |
| `RUN` | Run a command **at build time** | `RUN npm ci` |
| `ENV` | Set a default environment variable | `ENV PORT=3000` |
| `ARG` | Build-time-only variable | `ARG VERSION=1.0` |
| `EXPOSE` | Document which port the app uses | `EXPOSE 3000` |
| `USER` | Switch to a non-root user | `USER node` |
| `CMD` | Default command **at run time** | `CMD ["node", "server.js"]` |
| `ENTRYPOINT` | Fixed executable (CMD becomes its arguments) | `ENTRYPOINT ["python"]` |

> 💡 **`RUN` vs `CMD`:** `RUN` happens **once, while building** the image. `CMD` happens **every time a container starts**.

### Bonus: Multi-Stage Build (smaller images)

Build in one stage and copy only the final output into a clean image:

```dockerfile
# ---------- Stage 1: Build ----------
FROM node:22-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build          # e.g. compiles TypeScript → dist/

# ---------- Stage 2: Run ----------
FROM node:22-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --omit=dev
COPY --from=builder /app/dist ./dist
USER node
EXPOSE 3000
CMD ["node", "dist/server.js"]
```

The final image contains **no** dev dependencies, source TypeScript or build tools, only what's needed to run.

---

## 6. The .dockerignore File

Like `.gitignore`, this tells Docker which files to **leave out** when copying into the image.

**`.dockerignore`:**
```
node_modules
npm-debug.log
.env
.git
.gitignore
Dockerfile
docker-compose.yml
*.md
dist
coverage
```

**Why it matters:**
- 🔒 Keeps secrets (`.env`) **out** of your image
- ⚡ Makes builds faster (doesn't send huge `node_modules` to Docker)
- 📉 Keeps images smaller

---

## 7. Building and Running

### Build an image

```bash
docker build -t my-app:1.0 .
```

| Part | Meaning |
|---|---|
| `-t my-app:1.0` | Tag (name:version) |
| `.` | Build context: the current folder |

### List images

```bash
docker images
```

### Run a container

```bash
docker run -d -p 3000:3000 --name app1 my-app:1.0
```

| Flag | Meaning |
|---|---|
| `-d` | Detached: run in the background |
| `-p 3000:3000` | Map **host port : container port** |
| `--name app1` | Give the container a friendly name |
| `my-app:1.0` | The image to use |

Now open 👉 `http://localhost:3000`

### Check running containers

```bash
docker ps        # running only
docker ps -a     # all, including stopped
```

---

## 8. Environment Variables & .env Files

Environment variables let you configure **the same image** differently for dev, test and production **without rebuilding**.

### Option A: Pass individually with `-e`

```bash
docker run -d -p 3000:3000 \
  -e PORT=3000 \
  -e DB_HOST=db.example.com \
  my-app:1.0
```

### Option B: Pass a whole `.env` file ✅ (recommended)

**`.env`:**
```env
PORT=3000
DB_HOST=localhost
DB_USER=admin
DB_PASSWORD=supersecret
API_KEY=abc123
```

```bash
docker run -d -p 3000:3000 --env-file .env my-app:1.0
```

### Check the variables inside a running container

```bash
docker exec app1 printenv
```

### ⚠️ Golden Rules for Secrets

| ✅ Do | ❌ Don't |
|---|---|
| Pass secrets at **runtime** (`--env-file`) | Put secrets in the Dockerfile with `ENV` |
| Add `.env` to `.dockerignore` **and** `.gitignore` | `COPY .env` into the image |
| Use a secrets manager in production (Azure Key Vault, Docker secrets) | Push images containing passwords to Docker Hub |
| Commit a `.env.example` with placeholder values | Commit your real `.env` to Git |

> 🧠 **Why?** Anything baked into an image can be extracted by anyone who has the image, even if you "delete" it in a later layer.

---

## 9. Volumes: Keeping Data Safe

Containers are **disposable**. When you remove one, its writable layer (and any data in it) is **gone**.

**Volumes** store data **outside** the container so it survives restarts, removals and upgrades.

### Types of storage

| Type | Syntax | Best for |
|---|---|---|
| **Named volume** | `-v mydata:/app/data` | Databases, persistent app data (managed by Docker) |
| **Bind mount** | `-v $(pwd):/app` | Local development: live-reload your code |
| **tmpfs** | `--tmpfs /tmp` | Temporary in-memory data |

### Named volume example

```bash
# Create a volume
docker volume create mysql-data

# Use it
docker run -d \
  --name mydb \
  -e MYSQL_ROOT_PASSWORD=secret \
  -v mysql-data:/var/lib/mysql \
  mysql:8.4

# Delete the container: the data is still in the volume ✅
docker rm -f mydb
```

### Bind mount for development

```bash
docker run -d -p 3000:3000 -v "$(pwd)":/app my-app:1.0
```

Edit code on your machine and the container sees the changes instantly.

### Manage volumes

```bash
docker volume ls
docker volume inspect mysql-data
docker volume rm mysql-data
```

---

## 10. One Image, Many Containers

The same image can run as many independent containers, each with its own name, port, environment and writable layer.

```bash
docker run -d -p 3001:3000 --name app-dev  --env-file .env.dev  my-app:1.0
docker run -d -p 3002:3000 --name app-test --env-file .env.test my-app:1.0
docker run -d -p 3003:3000 --name app-prod --env-file .env.prod my-app:1.0
```

```
                    ┌──────────────────┐
                    │  my-app:1.0      │
                    │  (one image)     │
                    └────────┬─────────┘
          ┌──────────────────┼──────────────────┐
          ▼                  ▼                  ▼
   ┌────────────┐     ┌────────────┐     ┌────────────┐
   │  app-dev   │     │  app-test  │     │  app-prod  │
   │ port 3001  │     │ port 3002  │     │ port 3003  │
   │ .env.dev   │     │ .env.test  │     │ .env.prod  │
   └────────────┘     └────────────┘     └────────────┘
```

> Changes inside one container **do not** affect the others or the image.

---

## 11. Docker Compose

Real apps usually need several containers (e.g. an API + a database). **Docker Compose** defines them all in **one YAML file** and starts them with **one command**.

**`docker-compose.yml`:**
```yaml
services:
  api:
    build: .
    ports:
      - "3000:3000"
    env_file:
      - .env
    depends_on:
      - db
    restart: unless-stopped

  db:
    image: mysql:8.4
    environment:
      MYSQL_ROOT_PASSWORD: ${DB_PASSWORD}
      MYSQL_DATABASE: appdb
    volumes:
      - db-data:/var/lib/mysql
    restart: unless-stopped

volumes:
  db-data:
```

> 💡 Inside Compose, containers reach each other by **service name**. Your API connects to the database using `DB_HOST=db`, not `localhost`.

### Compose commands

```bash
docker compose up -d          # build (if needed) and start everything
docker compose ps             # list services
docker compose logs -f api    # follow logs of one service
docker compose down           # stop and remove containers + network
docker compose down -v        # ...and remove volumes too ⚠️ deletes data
docker compose up -d --build  # rebuild images after code changes
```

---

## 12. Container Lifecycle

```
            docker create
  Image ─────────────────► Created
                              │ docker start
                              ▼
                ┌──────────► Running ◄──────────┐
   docker start │             │    │            │ docker unpause
                │ docker stop │    │ docker pause
                │             ▼    ▼            │
                └─────── Stopped  Paused ───────┘
                              │
                              │ docker rm
                              ▼
                          Removed 🗑️
```

> `docker run` = `docker create` + `docker start` in a single step.

---

## 13. Debugging & Troubleshooting

### 🔍 Essential debugging commands

| Problem | Command |
|---|---|
| What is the app printing / why did it crash? | `docker logs -f app1` |
| Open a shell inside the container | `docker exec -it app1 sh` (or `bash`) |
| See full config (env, ports, mounts, IP) | `docker inspect app1` |
| Live CPU / memory usage | `docker stats` |
| See exit code of a stopped container | `docker ps -a` |
| Which ports are mapped? | `docker port app1` |

### 🧯 Common problems & fixes

| Symptom | Likely cause | Fix |
|---|---|---|
| `port is already allocated` | Another process or container uses that host port | Use a different host port: `-p 3001:3000` |
| Container exits immediately | App crashed, or `CMD` finished | Check `docker logs app1` |
| `localhost` refused inside container | `localhost` means *the container itself* | Use the service name (Compose) or `host.docker.internal` |
| App can't be reached from browser | App listens on `127.0.0.1` inside the container | Make the app listen on `0.0.0.0` |
| Code changes not showing | Image wasn't rebuilt | `docker build` again, or use a bind mount for dev |
| Data disappeared | Stored in the container, not a volume | Use a named volume |
| Disk filling up | Old images, containers, build cache | `docker system df` then `docker system prune` |

### 🧠 Good debugging habits

1. **Read the logs first.** Most answers are in `docker logs`.
2. **Get inside.** `docker exec -it <name> sh` lets you check files, env vars and network from the container's point of view.
3. **Test one layer at a time.** Does the app run without Docker? Does the container start? Is the port mapped? Can it reach the database?
4. **Check the exit code.** `0` = clean exit, `1` = app error, `137` = killed (often out of memory).
5. **Rebuild without cache** if something seems "stuck": `docker build --no-cache -t my-app:1.0 .`

---

## 14. Best Practices

- ✅ Use **official, slim base images** (`-alpine`, `-slim`)
- ✅ **Pin versions** (`node:22-alpine`, not `node:latest`)
- ✅ **Copy dependency files before source code** to maximise layer caching
- ✅ Use a **`.dockerignore`**
- ✅ Use **multi-stage builds** to keep production images small
- ✅ **Run as a non-root user** (`USER node`)
- ✅ **One main process per container** (API in one, DB in another)
- ✅ Keep **secrets out of images**: inject them at runtime
- ✅ Store persistent data in **volumes**
- ✅ **Tag images meaningfully** (`my-app:1.2.0`, `my-app:2026-11-29`)
- ✅ Combine related `RUN` commands to reduce layers:
  ```dockerfile
  RUN apt-get update && apt-get install -y curl && rm -rf /var/lib/apt/lists/*
  ```
- ❌ Don't treat containers like VMs: don't SSH in to "fix" things; rebuild the image instead
- ❌ Don't store important data in the container's writable layer

---

## 15. Command Cheat Sheet

### 🖼️ Images
```bash
docker build -t name:tag .        # build an image
docker images                     # list images
docker pull nginx:alpine          # download from Docker Hub
docker push user/name:tag         # upload to a registry
docker rmi name:tag               # remove an image
docker history name:tag           # show layers
docker tag src:tag user/name:tag  # add another tag
```

### 📦 Containers
```bash
docker run -d -p 8080:80 --name web nginx   # create + start
docker ps / docker ps -a                    # list running / all
docker stop web                             # stop gracefully
docker start web                            # start a stopped container
docker restart web                          # restart
docker rm web                               # remove (must be stopped)
docker rm -f web                            # force stop + remove
docker logs -f web                          # follow logs
docker exec -it web sh                      # shell inside
docker inspect web                          # detailed JSON info
docker cp web:/path/file ./file             # copy file out of a container
```

### 💾 Volumes
```bash
docker volume create mydata
docker volume ls
docker volume inspect mydata
docker volume rm mydata
```

### 🌐 Networks
```bash
docker network ls
docker network create mynet
docker run -d --network mynet --name api my-app:1.0
docker network inspect mynet
```

### 🧹 Cleanup
```bash
docker system df          # see disk usage
docker container prune    # remove stopped containers
docker image prune        # remove dangling images
docker system prune -a    # remove ALL unused data ⚠️
```

### 🧩 Compose
```bash
docker compose up -d
docker compose down
docker compose logs -f
docker compose ps
docker compose up -d --build
```

---

## 16. Glossary

| Term | Definition |
|---|---|
| **Docker Engine** | The background service that builds and runs containers |
| **Dockerfile** | Text file with instructions to build an image |
| **Image** | Read-only, layered template containing the OS, packages, code and config |
| **Container** | Running (or stopped) instance of an image with its own writable layer |
| **Layer** | One step of an image; cached and shared between images |
| **Tag** | Label for an image version, e.g. `my-app:1.0` |
| **Registry** | Storage for images (Docker Hub, Azure Container Registry, GitHub Container Registry) |
| **Volume** | Persistent storage that lives outside a container |
| **Bind mount** | A folder from your machine mounted into a container |
| **Port mapping** | Connecting a host port to a container port (`-p host:container`) |
| **Network** | Virtual network letting containers talk to each other |
| **Docker Compose** | Tool to define and run multi-container apps from a YAML file |
| **Build context** | The folder sent to Docker during `docker build` (usually `.`) |

---

## 🎯 Summary

> **Dockerfile** ➜ (build) ➜ **Image** ➜ (run) ➜ **Container(s)**

- An **image** is the blueprint: OS + packages + code + build output (read-only).
- A **container** is a running instance of an image. One image can create **many** containers.
- **Environment variables / `.env`** are passed into containers **at runtime**, not baked into images.
- **Volumes** keep your data safe when containers are deleted.
- **Docker Compose** runs multi-container apps with a single command.

Happy containerising! 🐳🚀