# Day 24: Publish Docker Images Automatically

This guide explains Day 24 of the 45-day AI Platform Engineer plan in simple words. It is made for a 15-year-old learner.

## The big idea

Yesterday, GitHub Actions tested your code automatically.

Today, GitHub Actions will do four additional jobs:

1. build a Docker image;
2. sign in to Docker Hub;
3. upload the image;
4. give every upload a useful version name.

After this lesson, pushing good code to GitHub can publish a deployable AI app image.

## Think of the delivery system

```text
Dockerfile
    |
    | tells Docker how to build
    v
Docker image
    |
    | upload with docker push
    v
Docker registry
    |
    | download with docker pull
    v
Another server
```

Docker:

- builds the application;
- stores it in an image;
- sends it to a registry;
- allows another computer to download it.

## Docker words

| Term | Simple meaning |
|---|---|
| Dockerfile | Instructions for building an image |
| Docker image | Packaged app plus dependencies |
| Container | A running Docker image |
| Registry | Storage for Docker images |
| Repository | Collection of one application's image versions |
| Tag | Name for a particular image version |
| Push | Upload an image |
| Pull | Download an image |

An image is like a frozen lunch.

- The image is frozen and reusable.
- The container is the lunch after it starts cooking.
- Docker Hub is the freezer shelf where lunches are stored.

## Step 1: Create a Docker Hub repository

1. Open Docker Hub.
2. Sign in or create an account.
3. Click **Create Repository**.
4. Name it:

```text
ai-platform-gateway
```

5. Choose Public or Private.
6. Click **Create**.

If your Docker Hub username is `gauravtyagi`, the full image name is:

```text
gauravtyagi/ai-platform-gateway
```

Use your real Docker Hub username.

## Step 2: Build the image locally

Open the AI Platform project folder.

Make sure Docker Desktop is running:

```bash
docker version
```

Build the image:

```bash
docker build -t YOUR_DOCKERHUB_USERNAME/ai-platform-gateway:v1.0 .
```

Replace `YOUR_DOCKERHUB_USERNAME` with your actual username.

Check built images:

```bash
docker images
```

You should see an entry similar to:

```text
REPOSITORY                                  TAG
gauravtyagi/ai-platform-gateway              v1.0
```

### Understand the build command

```bash
docker build -t username/ai-platform-gateway:v1.0 .
```

- `docker build`: creates an image;
- `-t`: assigns a name and tag;
- `username/ai-platform-gateway`: registry repository;
- `v1.0`: image version;
- `.`: use the current folder as the build context.

## Step 3: Run and test the image

Start a test container:

```bash
docker run -d --name ai-platform-test \
  -p 8000:8000 \
  YOUR_DOCKERHUB_USERNAME/ai-platform-gateway:v1.0
```

Check running containers:

```bash
docker ps
```

Check logs:

```bash
docker logs ai-platform-test
```

Open:

```text
http://localhost:8000/docs
```

The standalone container may need:

- PostgreSQL;
- environment variables;
- API keys;
- JWT settings;
- ChromaDB storage.

For the complete app, use the Docker Compose setup from Day 22.

Stop and remove the test container:

```bash
docker stop ai-platform-test
docker rm ai-platform-test
```

## Step 4: Authenticate with Docker Hub

Do not use your Docker Hub password in automation.

Instead, create a **Personal Access Token**:

1. open Docker Hub;
2. open Account Settings;
3. open Personal Access Tokens;
4. generate a token;
5. select appropriate read/write access;
6. copy and store it safely.

Test local login:

```bash
docker login
```

Enter:

- Docker Hub username;
- Docker Hub access token.

Never:

- put the token in Python code;
- put the token in the Dockerfile;
- commit the token to GitHub;
- print the token in logs.

## Step 5: Push the image locally

After login:

```bash
docker push YOUR_DOCKERHUB_USERNAME/ai-platform-gateway:v1.0
```

The image should appear in your Docker Hub repository.

Docker Hub now contains:

```text
ai-platform-gateway
    |
    `-- v1.0
```

Another machine can download it:

```bash
docker pull YOUR_DOCKERHUB_USERNAME/ai-platform-gateway:v1.0
```

This is how container images move between development, testing, and deployment environments.

## Step 6: Add GitHub Secrets

Open the GitHub repository.

Go to:

```text
Settings
  -> Secrets and variables
  -> Actions
  -> New repository secret
```

Create:

| Secret name | Value |
|---|---|
| `DOCKERHUB_USERNAME` | Docker Hub username |
| `DOCKERHUB_TOKEN` | Docker Hub access token |

Do not use the account password as `DOCKERHUB_TOKEN`.

GitHub Secrets are designed for credentials used by workflows.

## Step 7: Update the GitHub Actions workflow

Open:

```text
.github/workflows/ci.yml
```

Replace it with this CI/CD workflow:

```yaml
name: AI Platform Gateway CI CD

on:
  push:
    branches:
      - main

  pull_request:
    branches:
      - main

jobs:
  test:
    name: Run Python Tests
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"
          cache: "pip"

      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt

      - name: Run automated tests
        run: |
          python -m pytest tests -v

  build-and-push:
    name: Build and Push Docker Image
    needs: test
    if: github.event_name == 'push'
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3

      - name: Login to Docker Hub
        uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKERHUB_USERNAME }}
          password: ${{ secrets.DOCKERHUB_TOKEN }}

      - name: Build and push Docker image
        uses: docker/build-push-action@v6
        with:
          context: .
          push: true
          tags: |
            ${{ secrets.DOCKERHUB_USERNAME }}/ai-platform-gateway:latest
            ${{ secrets.DOCKERHUB_USERNAME }}/ai-platform-gateway:${{ github.sha }}
```

## Understand the workflow

The workflow has two jobs.

### Job 1: test

It:

- downloads the code;
- installs Python;
- installs dependencies;
- runs pytest.

### Job 2: build-and-push

It runs after the tests.

```yaml
needs: test
```

This means:

- if tests fail, Docker is not built or pushed;
- if tests pass, Docker publishing may start.

```yaml
if: github.event_name == 'push'
```

This means:

- publish after a push;
- do not publish for pull requests.

The workflow creates two tags:

| Tag | Purpose |
|---|---|
| `latest` | Convenient link to the newest image |
| `${{ github.sha }}` | Exact source commit used to build the image |

Example SHA tag:

```text
ai-platform-gateway:a81d5b7
```

The SHA tag is immutable and useful for:

- debugging;
- rollback;
- proving which source code produced an image.

`latest` is convenient but can change, so production rollback should prefer a commit SHA or version tag.

## Step 8: Push the workflow

Commit and push:

```powershell
git add .
git commit -m "Add automated Docker image build and push"
git push origin main
```

Open GitHub:

1. click **Actions**;
2. open the latest workflow;
3. check the test job;
4. check the build-and-push job.

If both pass, Docker Hub will contain:

```text
ai-platform-gateway
    |
    |-- latest
    `-- <commit-sha>
```

## What Docker Buildx does

```yaml
uses: docker/setup-buildx-action@v3
```

Docker Buildx provides:

- advanced build features;
- build caching;
- multi-platform images;
- improved automation.

A multi-platform image can run on systems using different CPU architectures, such as some ARM and AMD64 servers.

## Production architecture

```text
VS Code
  |
  v
GitHub Repository
  |
  v
GitHub Actions
  | tests
  | builds image
  | pushes image
  v
Docker Hub
  |
  v
Deployment platform
  Render / Cloud / Kubernetes
```

The Docker image contains:

- application code;
- Python;
- dependencies;
- runtime configuration instructions.

The image should not contain:

- `.env`;
- API keys;
- database passwords;
- JWT secrets;
- customer database data;
- local ChromaDB files.

PostgreSQL and ChromaDB data should use:

- persistent volumes;
- managed databases;
- managed vector storage;
- proper backups.

Secrets should be injected when the container starts.

## Docker interview questions

### What is Docker Hub?

Docker Hub is a container registry for storing and sharing Docker images.

### Push or pull?

- Push uploads an image.
- Pull downloads an image.

### What is an image tag?

A tag is a version label, such as `v1.0`, `latest`, or a Git commit SHA.

### Why GitHub Secrets?

They keep sensitive values outside source code and workflow logs.

### What does `needs: test` mean?

The Docker job will run only after the test job succeeds.

### Why use commit SHA tags?

They identify exactly which source commit produced an image.

### What happens if tests fail?

The build-and-push job is skipped.

The broken code does not publish an image.

### How would you roll back?

Deploy an older known-good image using:

- its release tag;
- its commit SHA;
- or the previous tested Docker image.

## Day 24 completion checklist

- [ ] Created a Docker Hub repository named `ai-platform-gateway`.
- [ ] Built the Docker image locally.
- [ ] Ran and inspected the container.
- [ ] Authenticated with Docker Hub.
- [ ] Pushed the `v1.0` image.
- [ ] Created `DOCKERHUB_USERNAME`.
- [ ] Created `DOCKERHUB_TOKEN`.
- [ ] Updated `.github/workflows/ci.yml`.
- [ ] Pushed code and confirmed automated image publishing.
- [ ] Verified `latest` and commit-SHA tags on Docker Hub.

## Final assessment

Answer these questions in your own words:

1. What is a Docker registry?
2. What is the difference between an image and a container?
3. Why use Docker Hub?
4. How does GitHub Actions authenticate with Docker Hub?
5. What does `needs: test` do?
6. Why are commit-SHA tags useful?
7. How would you roll back to an older image?
8. How would you add deployment automatically?

## How to extend deployment

After image publishing, a deployment workflow could:

1. test and publish the image;
2. connect to Render, AWS, Azure, or Kubernetes;
3. deploy the selected image tag;
4. run a health check;
5. switch traffic only if the health check passes;
6. roll back to the previous SHA if it fails;
7. monitor logs and latency.

This pattern is called a deployable and rollback-friendly pipeline.

## What comes next: Day 25

Day 25 introduces Kubernetes fundamentals.

You will learn:

- why Kubernetes is used;
- pods;
- deployments;
- services;
- scaling API workloads;
- load balancing;
- service discovery;
- how Kubernetes keeps AI applications running when traffic increases.
