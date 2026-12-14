# Challenge: Docker Hub Exploration

This is a light, exploratory challenge to help you get more familiar with Docker Hub and understand how the broader Docker community shares and uses container images.

Since you just pushed your first images to Docker Hub, let's explore what else is out there and practice pulling and running community images.

## Learning Objectives

By completing this challenge, you'll:

- Explore popular Docker images on Docker Hub
- Understand image tags and versioning
- Practice pulling and running different images
- Learn to read image documentation
- Understand the difference between official and community images

## Part 1: Explore Official Images

Docker Hub hosts thousands of **official images** - these are curated by Docker and are considered trusted sources.

### Task 1.1: Browse Official Images

1. Go to [hub.docker.com](https://hub.docker.com)
2. Click on "Explore" → "Containers"
3. Browse the official images (they have a blue "Official Image" badge)
4. Find these popular images and note their download counts:

   - `nginx`
   - `node`
   - `python`
   - `postgres`
   - `redis`

**Question:** Why do you think these images are so popular?

### Task 1.2: Understand Image Tags

Visit the nginx image page on Docker Hub:

1. Click on "Tags" tab
2. You'll see many different versions: `latest`, `alpine`, `1.25`, `1.25-alpine`, etc.

**Tasks:**

- What's the difference between `nginx:latest` and `nginx:alpine`?
- Why would you choose `nginx:1.25-alpine` over `nginx:latest`?
- What does the alpine tag typically mean?

**Hint:** Click on a tag to see its Dockerfile and size!

## Part 2: Pull and Run Different Images

Let's practice pulling images and running them locally.

### Task 2.1: Run a Simple Web Server

```bash
# Pull nginx alpine image
docker pull nginx:alpine

# Run it
docker run -d -p 8080:80 --name test-nginx nginx:alpine

# Visit http://localhost:8080
```

**Task:** Modify the default page

```bash
# Execute a command in the running container
docker exec test-nginx sh -c 'echo "<h1>Hello from Docker!</h1>" > /usr/share/nginx/html/index.html'

# Refresh your browser to see the change
```

**Clean up:**

```bash
docker stop test-nginx
docker rm test-nginx
```

### Task 2.2: Run a Database Container

```bash
# Pull PostgreSQL
docker pull postgres:15-alpine

# Run it with environment variables
docker run -d \
  --name test-db \
  -e POSTGRES_PASSWORD=mysecretpassword \
  -e POSTGRES_DB=testdb \
  -p 5432:5432 \
  postgres:15-alpine

# Wait 5 seconds for it to start, then connect
docker exec -it test-db psql -U postgres -d testdb

# Inside psql:
# CREATE TABLE test (id SERIAL, name VARCHAR(50));
# INSERT INTO test (name) VALUES ('Docker is cool!');
# SELECT * FROM test;
# \q to exit
```

**Clean up:**

```bash
docker stop test-db
docker rm test-db
```

## Part 3: Compare Your Images

Now let's look at your own images compared to official ones.

### Task 3.1: Check Image Sizes

```bash
# List all your local images
docker images

# Compare sizes:
# - Official nginx:alpine
# - Your voice-generator-frontend or simple-react-app
# - Official postgres:15-alpine
```

**Questions:**

- Why is nginx:alpine so much smaller than your React app?
- What makes up the size of your container?
- How could you make your images smaller?

### Task 3.2: View Your Docker Hub Profile

1. Go to [hub.docker.com](https://hub.docker.com)
2. Login and view your repositories
3. Click on one of your images
4. Notice you can:
   - See pull statistics
   - Add a README (description)
   - View tags
   - Share the image URL

**Optional Task:** Add a README to your image explaining what it does!

## Part 4: Search and Discover

### Task 4.1: Find Images for Common Tools

Use Docker Hub search or `docker search` command:

```bash
# Search for Redis images
docker search redis

# The results show:
# NAME - image name
# DESCRIPTION - what it does
# STARS - how popular it is
# OFFICIAL - whether it's an official image
```

**Find images for:**

- Redis (caching)
- MongoDB (NoSQL database)
- Jenkins (CI/CD tool)
- Grafana (monitoring/dashboards)

### Task 4.2: Read Image Documentation

Pick any official image and read its Docker Hub page:

1. Look for the "How to use this image" section
2. Find example `docker run` commands
3. Check what environment variables it supports
4. Look for common use cases

**Example:** Check out the [Node.js official image](https://hub.docker.com/_/node)

**Questions:**

- How does the documentation help you use the image?
- What kind of information is most useful?
- How is this similar to GitHub repositories?

## Part 5: Image Layers (Advanced)

Want to understand what's inside your images?

```bash
# Inspect your image
docker image inspect your-username/voice-generator-frontend:v1

# Or for a simpler view:
docker history your-username/voice-generator-frontend:v1
```

This shows all the layers that make up your image - each line in your Dockerfile creates a layer!

**Challenge Questions:**

- Which layer is the largest in your image?
- Can you identify which Dockerfile command created it?
- Why do multi-stage builds help reduce image size?

## Bonus: Clean Up Your Local Images

After all this exploration, you probably have lots of images:

```bash
# See all images
docker images

# Remove a specific image
docker rmi nginx:alpine

# Remove all unused images (be careful!)
docker image prune

# Remove ALL images (be very careful!)
# docker image prune -a
```

## Reflection Questions

After completing this challenge:

1. **Why is Docker Hub important?**

   - How does it compare to GitHub?
   - What would deployment be like without it?

2. **Official vs Community Images:**

   - When would you trust a community image?
   - What makes official images special?

3. **Image Tags:**

   - Why is `latest` sometimes a bad choice for production?
   - What's your tagging strategy for your images?

4. **Your Images:**
   - What did you learn about your own images?
   - How could you improve them?

## Key Takeaways

- Docker Hub is like GitHub for containers
- Official images are curated and trusted
- Tags help you version and manage images
- Alpine images are small and efficient
- Reading documentation is crucial
- Image size matters for deployment speed

## What's Next?

This afternoon you'll learn about **Auto Scaling and Load Balancing**. The concepts you learned today about pulling images and running containers will be even more important when AWS automatically scales your application!

> [Back to Lab](../labs/lab-1.md) | [Day Overview](../README.md)

## Deliverables

Your pull request should have:

- The artifacts this brief calls for (code, configuration, tests, and documentation) on your working branch.

Provide documentation with proof of the following: any AWS console work, running containers, deployed endpoints, or other infrastructure that cannot be represented as plain repository files alone—include evidence your instructor can review (screenshots, logs, or clear verification steps).
