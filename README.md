# Week 4 Day 3 Challenge 2: Docker Hub Exploration

Explore official images on Docker Hub, pull and run community images, compare image sizes, read layers,
and answer the reflection questions. The brief is in [`challenge-2-docker-hub-exploration.md`](challenge-2-docker-hub-exploration.md).
All terminal output is in [`evidence/`](evidence/). For screenshots, see [`SCREENSHOTS.md`](SCREENSHOTS.md).

## Part 1: Official images

### Task 1.1: Download counts (Docker Hub API, 2026-12-14)

| Image | Pulls | Stars |
|---|---|---|
| `nginx` | 13.7 billion | 21,448 |
| `postgres` | 13.2 billion | 15,073 |
| `redis` | 12.0 billion | 13,647 |
| `python` | 9.9 billion | 10,564 |
| `node` | 7.7 billion | 14,216 |

**Why so popular?** They're the building blocks almost every app starts from: a web server, a database,
a cache and the two most common app runtimes. They're official (maintained by Docker together with the upstream projects),
patched for security often, multi-architecture, and well documented, so teams trust them as a `FROM` base.

### Task 1.2: Image tags ([`evidence/part1-nginx-tags.txt`](evidence/part1-nginx-tags.txt))

| Tag | amd64 compressed size |
|---|---|
| `nginx:latest` | 66.9 MB |
| `nginx:alpine` | 28.8 MB |
| `nginx:1.27` | 72.4 MB |
| `nginx:1.27-alpine` | 21.0 MB |

- **`latest` vs `alpine`:** `latest` is built on Debian; `alpine` is built on Alpine Linux, a minimal distro (musl libc, busybox).
  Same nginx, less than half the size.
- **Why `nginx:1.27-alpine` over `latest`:** it's pinned. `latest` moves whenever a new release is pushed
  (it was last pushed 2026-12-09), so the same Dockerfile could build different images on different days. A pinned
  version gives repeatable builds and controlled upgrades, and Alpine keeps it small.
- **What `alpine` means:** the image is built on Alpine Linux: tiny, fast to pull, and fewer packages to patch.

## Part 2: Pull and run

### Task 2.1: nginx web server ([`evidence/part2-nginx.txt`](evidence/part2-nginx.txt))

`docker run -d -p 8080:80 --name test-nginx nginx:alpine`, then I changed the page with `docker exec`:

```text
$ curl -s http://localhost:8080
<h1>Hello from Docker!</h1><p>Week 4 Day 3 Challenge 2 - chardon</p>
```

### Task 2.2: Database container ([`evidence/part2-postgres.txt`](evidence/part2-postgres.txt))

`postgres:15-alpine` with `POSTGRES_PASSWORD` and `POSTGRES_DB=testdb`. I mapped it to host port 5433 because 5432 was
already in use by my Day 1 Postgres container.

```text
CREATE TABLE
INSERT 0 1
 id |      name
----+-----------------
  1 | Docker is cool!
```

## Part 3: Compare image sizes ([`evidence/part3-image-sizes.txt`](evidence/part3-image-sizes.txt))

Local sizes (uncompressed, as Docker Desktop reports them):

| Image | Size | Base |
|---|---|---|
| `nginx:alpine` (official) | 103 MB | Alpine |
| `cjphillips/voice-generator-backend:local` (mine, Day 3 ECS) | 286 MB | `python:3.11-slim` |
| `postgres:15-alpine` (official) | 423 MB | Alpine |
| `my-custom-postgres` (mine, Day 1) | 678 MB | `postgres:15` (Debian) |
| `python-db-client` (mine, Day 1) | **1.67 GB** | `python:3.11` (full Debian) |

- **Why `nginx:alpine` is so much smaller than my app images:** it's a small binary on a minimal OS. My images
  carry a whole Python interpreter, pip packages and a larger Debian base.
- **What makes up an image's size:** the base OS layer, then the language runtime, then dependencies, then app code. The code itself is tiny.
- **How I could make mine smaller:** `python-db-client` uses `python:3.11` (full). Switching to `python:3.11-slim` (as my
  ECS image does) or `-alpine` would cut most of its 1.67 GB. Other options: multi-stage builds (build tools stay in the build stage),
  `pip install --no-cache-dir`, a `.dockerignore`, and fewer layers.

### Task 3.2: My Docker Hub profile

Repository [`cjphillips/voice-generator-backend`](https://hub.docker.com/r/cjphillips/voice-generator-backend), tag `v1`
(linux/amd64 + linux/arm64). The page shows the pull count, tags, a README/description field and a shareable URL.

## Part 4: Search and discover ([`evidence/part4-docker-search.txt`](evidence/part4-docker-search.txt))

| Tool | Image to use | Stars | Official? |
|---|---|---|---|
| Redis (caching) | `redis` | 13,645 | ✅ |
| MongoDB (NoSQL) | `mongo` | 10,759 | ✅ |
| Jenkins (CI/CD) | `jenkins/jenkins:lts`: the old official `jenkins` image says "DEPRECATED" | 5,695 (old) | Publisher-maintained |
| Grafana (dashboards) | `grafana/grafana` ("The official Grafana docker container") | 3,602 | Verified publisher, not a Docker "Official Image" |

**Lesson:** star count alone isn't enough. `jenkins` still has the most stars but is deprecated, and `mcp/redis`
shows up first in search results even though it's a different product.

### Task 4.2: Reading image docs (`node`)

The `node` page's "How to use this image" section shows example Dockerfiles and `docker run` commands, the image variants
(`node:<version>`, `-slim`, `-alpine`, `-bookworm`), and notes such as running as the built-in `node` user. The most useful parts are the variant
explanations and environment variables. Like a GitHub README, it's the first place to learn how to use the project, but it's tied to versioned tags.

## Part 5: Image layers ([`evidence/part5-image-layers.txt`](evidence/part5-image-layers.txt))

`docker history cjphillips/voice-generator-backend:local` (9 layers, arm64):

| Layer (Dockerfile line) | Size |
|---|---|
| Debian base (`python:3.11-slim`'s first layer) | **110 MB** |
| `RUN pip install --no-cache-dir -r requirements.txt` | **52.4 MB** |
| Python runtime install (from the base image) | 52.1 MB |
| `COPY app.py .` | 12 kB |

- **Largest layer:** the Debian base OS from `FROM python:3.11-slim`. The largest one *I* created is `pip install` (boto3 is the bulk).
- **Why multi-stage builds help:** compilers, dev dependencies and build caches stay in the build stage. Only the output
  (e.g. React's `dist/`) is copied into a small runtime image, like `nginx:alpine`.

## Reflection questions

1. **Why is Docker Hub important?** It's GitHub for container images: one place to publish, version and pull images.
   Without it, every server would have to build images from source or copy tarballs around. On Day 3, ECS pulled my image by name straight from Docker Hub.
2. **Official vs community images:** I'd trust a community image if it comes from a verified publisher (like `grafana/grafana`),
   is actively maintained, has a public Dockerfile and many pulls. Official images are reviewed by Docker, scanned for
   vulnerabilities, rebuilt when the base OS is patched, and documented consistently.
3. **Tags:** `latest` is a moving target, so a redeploy or autoscale event could pull a different version than the one you tested.
   My strategy: semantic versions (`v1`, `v1.1`), optionally the git commit SHA, and never deploy `latest` to production.
4. **My images:** my Day 1 images are much bigger than they need to be. Moving `python-db-client` to `-slim` and using multi-stage
   builds would make deploys faster. My Day 3 image already uses `-slim`, a non-root user and gunicorn.

## Cleanup

```bash
docker rm -f test-nginx test-db
docker rmi nginx:alpine postgres:15-alpine
```
