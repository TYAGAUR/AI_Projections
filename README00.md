# 45-Day AI Platform Engineer Preparation Plan

This guide explains the complete 45-day learning plan in simple words. It is written for a 15-year-old learner.

## The big idea

This plan prepares you to become an **AI Platform Engineer**.

An AI Platform Engineer does more than write prompts. They build the complete system around AI:

- FastAPI services;
- databases;
- authentication;
- document processing;
- embeddings and vector search;
- LLM provider integrations;
- background jobs;
- Docker containers;
- CI/CD;
- monitoring;
- security;
- multi-tenant architecture;
- cost and reliability controls.

This is a learning plan, not a promise that 45 days will make someone a senior engineer.

Junior-to-mid-level AI platform skills are realistic with steady daily practice. Senior roles usually require much more production experience, especially with Kubernetes, cloud infrastructure, and distributed systems.

## 1. Your main project

You will build one central project throughout the plan:

### AI Platform Gateway

Think of it like a secure reception desk for AI services.

Instead of every application calling OpenAI or another provider directly, applications send requests to your gateway.

```text
Client application
       |
       v
FastAPI AI Gateway
       |-- Validate request
       |-- Authenticate user
       |-- Check quota
       |-- Route model
       |-- Search documents
       `-- Monitor usage
       |
       v
LLM provider and vector database
```

The gateway provides one controlled entry point for:

- text generation;
- structured AI responses;
- document question answering;
- embeddings;
- usage limits;
- logging;
- authentication.

## 2. Recommended technology stack

| Area | Technology |
|---|---|
| Language | Python |
| API framework | FastAPI |
| Request validation | Pydantic |
| Relational database | PostgreSQL |
| ORM | SQLAlchemy |
| AI provider | OpenAI-compatible API |
| Retrieval | Embeddings and RAG |
| Vector database | FAISS or ChromaDB |
| Containers | Docker |
| Source control | Git and GitHub |
| CI/CD | GitHub Actions |
| Deployment | A cloud platform |

Learn the core stack first.

Later concepts include:

- Redis;
- Celery;
- Kubernetes;
- secrets managers;
- distributed tracing;
- multi-tenant architecture.

Do not add every advanced technology at once.

The core application should work before adding Kubernetes or a large infrastructure system.

## 3. What you should be able to demonstrate

By Day 45, aim to demonstrate that you can:

- write and debug Python independently;
- build a FastAPI service;
- call an LLM through an API;
- validate structured model output;
- ingest documents;
- create embeddings;
- retrieve relevant chunks;
- return grounded answers with citations;
- use a database;
- add authentication;
- add request quotas;
- run tests;
- manage environment variables securely;
- handle provider failures;
- build and run a Docker image;
- deploy a working service;
- draw and explain an AI platform architecture;
- discuss scaling, security, cost, and reliability.

## 4. How to study

Do not only read or watch tutorials.

For every topic:

1. explain the concept in simple words;
2. type and run the code;
3. break it deliberately;
4. fix the error;
5. write a test;
6. explain one trade-off.

A useful rule is:

> If you cannot explain it and change it, you do not own the skill yet.

## 5. Week 1: Python fundamentals

**Days 1–7**

This week teaches the programming foundation used by the gateway.

| Day | Exercise | Interview concept |
|---|---|---|
| 1 | Create a project and calculator | Basic Python types |
| 2 | Count words with dictionaries | List, tuple, set |
| 3 | Build a login-attempt simulator | Loops and conditions |
| 4 | Sort and filter usage records | Comprehensions and lambda |
| 5 | Parse JSON and handle invalid input | Exceptions |
| 6 | Create an AIProvider class | Inheritance and composition |
| 7 | Solve five problems independently | Time complexity |

Project task:

- create the repository;
- create a Python environment;
- organize the initial application folders.

Weekly check:

- solve five Python problems without a tutorial;
- aim for at least four correct solutions;
- write functions and loops;
- handle exceptions;
- parse JSON;
- explain a basic class;
- explain time complexity.

Do not move forward if you cannot do the basic exercises independently.

## 6. Week 2: Python for APIs

**Days 8–14**

This week turns Python into a backend application.

| Day | Exercise | Interview concept |
|---|---|---|
| 8 | Organize modules and imports | Virtual environments |
| 9 | Call a public API | GET versus POST |
| 10 | Create health and echo endpoints | Request validation |
| 11 | Add Pydantic models | Dependency injection |
| 12 | Create an async mock-provider call | Async versus sync |
| 13 | Use SQLite tables | Indexes and transactions |
| 14 | Build a complete API | HTTP request lifecycle |

Project task:

- build a working FastAPI service;
- add health checks;
- validate requests;
- write tests;
- return correct status codes.

Weekly check:

- build a small API;
- accept a request;
- validate it;
- store data;
- return the correct response;
- explain dependency injection;
- explain async versus synchronous code.

## 7. Week 3: LLM integration

**Days 15–21**

This week introduces AI features.

| Day | Exercise | Interview concept |
|---|---|---|
| 15 | Analyze CSV data | When to use Pandas |
| 16 | Train a classification model | Classification versus regression |
| 17 | Calculate precision and recall | Overfitting |
| 18 | Estimate prompt token usage | Context window |
| 19 | Build an LLM generation endpoint | Structured output validation |
| 20 | Compare text embeddings | Cosine similarity |
| 21 | Connect an LLM to FastAPI | Provider failures |

Project task:

- build a `/generate` endpoint;
- call an LLM;
- validate the response;
- handle provider errors;
- store credentials in environment configuration.

Weekly check:

- call an LLM using environment-based credentials;
- validate structured output;
- explain tokens;
- explain embeddings;
- explain evaluation.

Never commit API keys to Git.

## 8. Week 4: RAG and access control

**Days 22–28**

RAG stands for **Retrieval-Augmented Generation**.

It finds relevant document text and sends that text to an LLM before generating an answer.

| Day | Exercise | Interview concept |
|---|---|---|
| 22 | Extract and chunk PDF text | Why chunk documents |
| 23 | Store embeddings | What is a vector database |
| 24 | Build basic RAG | RAG versus fine-tuning |
| 25 | Add source references | How to reduce hallucinations |
| 26 | Persist users and usage | SQL versus vector databases |
| 27 | Add authentication and quotas | Authentication versus authorization |
| 28 | Test retrieval and isolation | How to prevent data leakage |

Project task:

- upload a document;
- extract and chunk the text;
- generate embeddings;
- retrieve relevant chunks;
- return a grounded answer;
- include source references;
- protect the endpoint.

Weekly check:

- show authentication;
- show tenant or user isolation;
- demonstrate document access tests;
- explain why retrieved text is untrusted.

## 9. Week 5: Platform operations

**Days 29–35**

This week makes the project suitable for deployment.

| Day | Exercise | Interview concept |
|---|---|---|
| 29 | Create a provider interface | Why use abstraction |
| 30 | Add timeouts and retries | When retries worsen outages |
| 31 | Containerize with Docker | Image versus container |
| 32 | Add GitHub Actions | What CI should validate |
| 33 | Add structured logs | Logs versus metrics versus traces |
| 34 | Add caching or a background job | When caching is safe |
| 35 | Deploy and test | Safe deployment |

Project task:

- build a Docker image;
- run automated tests;
- add provider error handling;
- add structured logs;
- deploy the application.

Weekly check:

- demonstrate timeout handling;
- demonstrate a bounded retry;
- run tests through CI;
- explain what happened in a provider failure;
- show deployment instructions.

## 10. Week 6: System design

**Days 36–42**

This week teaches you to explain the complete platform.

| Day | Exercise | Interview concept |
|---|---|---|
| 36 | Draw the gateway architecture | Shared AI platform design |
| 37 | Implement tenant identifiers | Cross-tenant isolation |
| 38 | Study Kubernetes basics | Docker versus Kubernetes |
| 39 | Evaluate quality and cost | AI quality measurement |
| 40 | Threat-model the gateway | AI service security |
| 41 | Load-test an endpoint | High-concurrency handling |
| 42 | Complete a system-design mock | Trade-offs |

Project task:

- complete project documentation;
- add an architecture diagram;
- document API endpoints;
- write deployment instructions;
- provide a demonstration.

Weekly check:

- draw the architecture;
- explain scaling;
- explain security;
- explain cost controls;
- explain API, worker, database, cache, queue, and vector roles.

## 11. Final 3 days

**Days 43–45**

Do not add new frameworks during these final days.

Instead, revise weak areas and practise interviews.

| Day | Focus | Assessment |
|---|---|---|
| 43 | Python, SQL, and debugging | Timed coding test |
| 44 | System design and behavior | Design mock |
| 45 | Full interview simulation | Project and decisions |

The final assessment should test:

- Python;
- FastAPI;
- SQL;
- LLM integration;
- RAG;
- Docker;
- infrastructure;
- security;
- production troubleshooting;
- communication.

## 12. Pass criteria

Do not move to the next week only because you finished the notes.

Move forward only when you can demonstrate the skill.

### Week 1

- [ ] Write functions and loops without notes
- [ ] Handle exceptions
- [ ] Parse JSON
- [ ] Explain basic time complexity

### Week 2

- [ ] Build and test a FastAPI service
- [ ] Validate input
- [ ] Return correct status codes
- [ ] Explain async, SQL, and dependency injection

### Week 3

- [ ] Call an LLM with environment-based credentials
- [ ] Validate structured output
- [ ] Handle provider failures
- [ ] Explain tokens, embeddings, and evaluation

### Week 4

- [ ] Ingest and retrieve document chunks
- [ ] Return answers with source references
- [ ] Demonstrate authentication
- [ ] Demonstrate tenant isolation

### Week 5

- [ ] Build and run the Docker image
- [ ] Run tests in CI
- [ ] Demonstrate logs
- [ ] Demonstrate timeouts and retry behavior

### Week 6

- [ ] Draw an AI gateway architecture
- [ ] Explain scaling
- [ ] Explain security
- [ ] Explain cost controls
- [ ] Complete a mock interview

## 13. Interview-ready behavior

An interviewer may ask:

- "Why did you choose this database?"
- "How does a cache prevent repeated model calls?"
- "What happens if the provider fails?"
- "How do you stop one tenant seeing another tenant's data?"
- "How does your worker recover after a crash?"
- "How would this behave under 1,000 simultaneous users?"

A strong answer follows this pattern:

> **Requirement -> Options -> Decision -> Trade-off -> Test or Measurement**

Example:

> "I separated document processing from the API because extraction and embedding can take much longer than an interactive request. I used a queue and workers so users receive a job ID immediately and long-running work can be retried. The trade-off is more infrastructure and recovery logic. I tested duplicate delivery and worker failures."

## Final takeaway

The 45-day plan builds one complete skill path:

```text
Python
  -> FastAPI
  -> LLM integration
  -> RAG
  -> Databases
  -> Docker
  -> CI/CD
  -> Security
  -> Distributed systems
  -> Mock interviews
```

The final goal is not simply to collect technologies.

The goal is to explain and demonstrate a working AI gateway that:

- is secure;
- is observable;
- can scale;
- handles failures;
- controls cost;
- protects tenant data;
- can be tested;
- can be deployed.
