# Day 23: Automate Tests with GitHub Actions

This guide explains Day 23 of the 45-day AI Platform Engineer plan in simple words. It is made for a 15-year-old learner.

## The big idea

Normally, a developer:

1. changes some code;
2. runs tests by hand;
3. pushes the code to GitHub.

Sometimes people forget to run tests or push broken code.

Today, GitHub will run tests automatically after code is pushed.

GitHub Actions can:

- download the project;
- install Python;
- install dependencies;
- run pytest;
- check whether `main.py` can be imported;
- show a pass or fail result.

This process is called **CI/CD**:

- **CI:** Continuous Integration;
- **CD:** Continuous Delivery or Deployment.

## Simple CI example

```text
Developer changes RAG code
        |
        v
Pushes to GitHub
        |
        v
GitHub Actions starts
        |
        v
Python and dependencies are installed
        |
        v
pytest runs
        |
        v
Pass -> ready for deployment
Fail -> developer receives an error
```

## CI and CD

### Continuous Integration

Continuous Integration means that every code change is checked automatically.

If you change `rag_service.py` and push it:

- GitHub checks out the project;
- dependencies are installed;
- tests run;
- GitHub reports success or failure.

### Continuous Delivery or Deployment

After checks pass, automation may:

- prepare a deployable package;
- build a Docker image;
- upload the image;
- deploy the application.

Continuous Delivery usually means the system is ready to deploy.

Continuous Deployment means deployment happens automatically.

## GitHub Actions vocabulary

| Term | Simple meaning |
|---|---|
| Workflow | The complete automation process |
| Event | An action that starts the workflow |
| Job | A group of related steps |
| Runner | The computer that runs the job |
| Step | One command or reusable action |
| Action | Reusable automation prepared by GitHub or another publisher |

Example event:

```yaml
on:
  push:
    branches: [main]
```

This means: run the workflow when code is pushed to `main`.

## Prepare the project

Your project should look similar to:

```text
AIPlatformGateway/
|-- api/
|-- config/
|-- models/
|-- schemas/
|-- services/
|-- prompts/
|-- tests/
|-- main.py
|-- requirements.txt
|-- .env
|-- Dockerfile
|-- docker-compose.yml
`-- .gitignore
```

Add this workflow folder:

```text
.github/
`-- workflows/
    `-- ci.yml
```

In VS Code:

1. create `.github`;
2. create `workflows` inside it;
3. create `ci.yml` inside `workflows`.

## Update `requirements.txt`

Make sure testing dependencies and imported packages are present:

```text
fastapi
uvicorn[standard]
sqlalchemy
psycopg[binary]
python-dotenv
pydantic
openai
PyJWT
pwdlib[argon2]
python-multipart
chromadb
numpy
pypdf
python-docx
pytest
httpx
```

Keep any other package your project imports.

For production, pin tested package versions instead of leaving every package unpinned.

## Create `.github/workflows/ci.yml`

Use this workflow:

```yaml
name: AI Platform Gateway CI

on:
  push:
    branches:
      - main
      - develop

  pull_request:
    branches:
      - main
      - develop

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

      - name: Run pytest
        run: |
          python -m pytest tests -v

      - name: Validate application
        run: |
          python -c "import main; print('Application imported successfully')"
```

The `ubuntu-latest` runner is a temporary Linux computer provided by GitHub.

It downloads your repository, installs Python and packages, runs tests, and removes the runner afterward.

## Understand the workflow steps

### 1. Checkout

```yaml
- name: Checkout repository
  uses: actions/checkout@v4
```

This downloads the repository files onto the runner.

### 2. Set up Python

```yaml
- name: Set up Python
  uses: actions/setup-python@v5
  with:
    python-version: "3.12"
```

This installs Python 3.12.

Your local Python can be another version, but test compatibility with the version used for deployment.

### 3. Install dependencies

```yaml
- name: Install dependencies
  run: |
    python -m pip install --upgrade pip
    pip install -r requirements.txt
```

This installs FastAPI, SQLAlchemy, ChromaDB, OpenAI, and every other package in `requirements.txt`.

### 4. Run pytest

```yaml
- name: Run pytest
  run: python -m pytest tests -v
```

This runs tests in the `tests` folder.

Example test names:

```text
test_rag_evaluation.py
test_document_processor.py
```

### 5. Import the application

```yaml
- name: Validate application
  run: python -c "import main; print('Application imported successfully')"
```

This smoke test checks whether Python can import `main.py`.

It is not a complete integration test.

It may require test environment variables or database setup.

## Keep CI tests isolated

Automated tests should not call:

- the real OpenAI API;
- production PostgreSQL;
- real ChromaDB data;
- customer information;
- external production systems.

Your Day 21 unit tests should be deterministic and independent.

Run them locally first:

```bash
python -m pytest tests -v
```

The expected result is:

```text
7 passed
```

If tests fail locally, fix them before pushing.

## Import and database startup

Sometimes `main.py` creates database tables during import.

The CI runner has no production database by default, so that may cause a failure.

Good solutions are:

- separate app startup from database import;
- use a test database;
- use dependency overrides;
- mock external services;
- provide safe test environment variables.

Do not connect CI tests directly to a production database.

## Push the workflow

Run these commands from the project root:

```powershell
git status
git add .
git commit -m "Add GitHub Actions CI pipeline"
git push origin main
```

If your branch is named `develop`, push that branch instead.

Before pushing, verify `.gitignore`:

```gitignore
.env
.venv/
__pycache__/
.pytest_cache/
chroma_db/
*.pyc
```

Never commit `.env`.

## Verify the workflow

On GitHub:

1. open the repository;
2. click **Actions**;
3. select **AI Platform Gateway CI**;
4. open the latest run;
5. expand each step.

Each step should have a green check.

If a step fails:

1. expand the failed step;
2. read the first useful error;
3. fix the code or configuration;
4. run tests locally;
5. commit and push again.

## Common CI errors

| Error | Likely reason | What to do |
|---|---|---|
| `ModuleNotFoundError` | Missing package | Add it to `requirements.txt` |
| `No module named main` | Wrong repository folder or file name | Check the project root |
| Database connection refused | App connects during import | Use test setup or separate startup |
| Missing environment variable | CI lacks required configuration | Add safe test variables |
| Pytest finds no tests | Wrong folder or file names | Use `tests/test_*.py` |
| Package install fails | Package and Python incompatibility | Check versions and compatibility |

Never print secrets in workflow logs.

## Use GitHub Actions secrets

Secrets should be used for:

- OpenAI API keys;
- database passwords;
- JWT secrets;
- registry passwords.

In GitHub:

1. open repository **Settings**;
2. open **Secrets and variables**;
3. open **Actions**;
4. add the required secret.

The workflow can read a secret as an environment variable.

Example:

```yaml
env:
  OPENAI_API_KEY: ${{ secrets.OPENAI_API_KEY }}
```

Never write the key directly in YAML.

## GitHub-hosted and self-hosted runners

### GitHub-hosted runner

Provided by GitHub.

Advantages:

- easy setup;
- always clean;
- no server maintenance.

Disadvantages:

- fewer private network capabilities;
- usage limits;
- less custom hardware.

### Self-hosted runner

Installed by your organization on its own machine.

Advantages:

- private network access;
- custom hardware;
- more control.

Disadvantages:

- you must maintain it;
- security updates are your responsibility;
- the runner must be protected.

## CI interview questions

### What is CI/CD?

CI automatically tests code changes.

CD prepares or deploys tested changes.

### What is GitHub Actions?

It is GitHub's automation system for workflows triggered by events such as pushes and pull requests.

### What is a runner?

A runner is the computer that executes workflow jobs.

### Workflow or job?

- A workflow is the complete automation definition.
- A job is a group of steps inside the workflow.

### Why run tests before deployment?

Testing catches broken code, missing dependencies, regressions, and integration errors before users receive a change.

### How would you secure an API key?

- store it in GitHub Actions secrets;
- inject it only into the jobs that need it;
- never print or hardcode it;
- rotate it if it may have leaked.

### How would you deploy an AI platform?

A strong pipeline is:

1. check out the code;
2. install dependencies;
3. run unit tests;
4. run integration tests;
5. build a Docker image;
6. scan the image;
7. push it to a registry;
8. deploy it;
9. run health checks;
10. monitor failures and performance.

## Day 23 completion checklist

- [ ] Created `.github/workflows/ci.yml`.
- [ ] Added required dependencies to `requirements.txt`.
- [ ] Ran pytest locally and resolved failures.
- [ ] Committed and pushed the workflow.
- [ ] Opened the Actions tab.
- [ ] Verified the workflow pass or failure details.
- [ ] Checked that `.env` and API keys are not committed.
- [ ] Can explain CI, CD, workflow, job, runner, and step.

## Final assessment

Answer these questions:

1. What happens when a developer pushes code to GitHub?
2. What does `actions/checkout` do?
3. Why run pytest in CI?
4. What is the difference between a GitHub-hosted runner and a self-hosted runner?
5. Why should `.env` never be committed?
6. How would Docker image building be added?
7. How would deployment be prevented after a failed test?

## Practical challenge

Make one small change to a Python file.

Commit and push it.

Open GitHub Actions and confirm that the workflow starts automatically.

## What comes next: Day 24

Day 24 introduces Docker image registries and deployment automation.

You will learn:

- how GitHub Actions builds Docker images;
- Docker Hub and container registries;
- pushing the AI Platform Gateway image;
- using GitHub Actions secrets;
- creating a repeatable deployment pipeline.

The goal is to move from testing code automatically to distributing deployable AI platform images.
