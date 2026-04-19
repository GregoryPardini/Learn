# Learning Taxonomy — Topic Catalog

This document defines the **two-level taxonomy** used to organise the knowledge catalog: **Macro-Areas** (top level) and **Categories** (second level), followed by individual **Topics**.

---

## Taxonomy Overview

```
Macro-Area
  └── Category
        └── Topic  (leaf node — a single learnable unit)
```

Progress is tracked at all three levels, giving users a dashboard that shows both the fine-grained detail ("I've covered 3 / 10 topics in Databases") and the big picture ("I'm 40 % through the Backend Engineering area").

---

## Macro-Areas and Categories

### 1. Computer Science Foundations

| Category | Example Topics |
|---|---|
| Algorithms & Data Structures | Big-O notation, sorting, hash tables, trees, graphs, dynamic programming |
| Computer Architecture | CPU pipeline, memory hierarchy, caching, SIMD |
| Operating Systems | Processes & threads, scheduling, virtual memory, file systems, Linux internals |
| Networking | OSI model, TCP/IP, DNS, HTTP/2, WebSockets, TLS |
| Compilers & Languages | Parsing, AST, type systems, garbage collection, LLVM basics |
| Discrete Mathematics | Logic, sets, combinatorics, graph theory |

### 2. Software Engineering

| Category | Example Topics |
|---|---|
| Design Patterns | SOLID, GoF patterns (Factory, Observer, Strategy…), anti-patterns |
| Architecture Patterns | MVC, Hexagonal, CQRS, Event Sourcing, Saga, BFF |
| System Design | Load balancing, caching strategies, CAP theorem, consistency models |
| Testing | Unit, integration, E2E, TDD, BDD, property-based testing, mocking |
| Clean Code & Refactoring | Naming, functions, code smells, Fowler refactoring catalogue |
| Version Control | Git internals, branching strategies, conventional commits, monorepos |
| Documentation | ADRs, OpenAPI, Storybook, changelog conventions |

### 3. Web Frontend

| Category | Example Topics |
|---|---|
| HTML & CSS Fundamentals | Semantic HTML, CSS Box Model, Flexbox, Grid, accessibility (a11y) |
| JavaScript / TypeScript | ES modules, closures, prototypes, async/await, TypeScript type system |
| Modern Frameworks | React, Vue, Angular, Svelte, signals |
| State Management | Zustand, Redux Toolkit, Jotai, Recoil, TanStack Query |
| Web Performance | Core Web Vitals, lazy loading, bundling, tree shaking, caching headers |
| Browser APIs | Service Workers, Web Workers, WebRTC, WebAssembly, IndexedDB |
| Testing Frontend | Jest, Vitest, Playwright, Testing Library, Cypress |

### 4. Backend Engineering

| Category | Example Topics |
|---|---|
| REST & HTTP APIs | Resource design, status codes, pagination, versioning, OpenAPI |
| GraphQL | Schema, resolvers, mutations, subscriptions, DataLoader |
| gRPC & Protobuf | Service definitions, streaming, Buf toolchain |
| Authentication & Authorization | JWT, OAuth 2.0, OIDC, RBAC, ABAC |
| Background Jobs & Queues | BullMQ, Celery, message brokers (RabbitMQ, Kafka basics) |
| WebSockets & Real-Time | Socket.IO, SSE, long polling, CRDT |
| Server Runtimes | Node.js event loop, Deno, Bun, Go goroutines, Python async |

### 5. Databases

| Category | Example Topics |
|---|---|
| Relational (SQL) | Normalisation, indexes, query planning, transactions, window functions |
| PostgreSQL | JSONB, full-text search, pg_cron, logical replication |
| NoSQL — Document | MongoDB aggregation pipeline, schema design patterns |
| NoSQL — Key-Value | Redis data structures, Pub/Sub, Streams, persistence modes |
| NoSQL — Wide Column | Cassandra data modelling, consistent hashing |
| NoSQL — Graph | Neo4j Cypher, property graphs, use cases |
| Search Engines | Elasticsearch / OpenSearch, relevance tuning, vector search |
| Database Internals | B-trees, LSM trees, WAL, MVCC, isolation levels |

### 6. DevOps & Platform Engineering

| Category | Example Topics |
|---|---|
| Containerisation | Docker, Dockerfile best practices, multi-stage builds, Docker Compose |
| Container Orchestration | Kubernetes (pods, deployments, services, ingress, RBAC), Helm |
| CI/CD | GitHub Actions, GitLab CI, ArgoCD, deployment strategies (blue-green, canary) |
| Infrastructure as Code | Terraform, Pulumi, CDK, Ansible |
| Observability | Prometheus, Grafana, OpenTelemetry, structured logging, distributed tracing |
| Cloud Fundamentals | AWS/GCP/Azure core services, IAM, VPC, object storage, managed databases |
| Secrets Management | Vault, SOPS, external-secrets-operator |

### 7. Artificial Intelligence & Machine Learning

| Category | Example Topics |
|---|---|
| ML Foundations | Supervised/unsupervised learning, bias-variance, cross-validation |
| Deep Learning | Neural networks, backprop, CNNs, RNNs, attention |
| NLP & LLMs | Transformers, tokenisation, fine-tuning, RLHF, prompt engineering |
| AI Agents | ReAct pattern, tool use, memory, LangChain agents, LlamaIndex |
| RAG (Retrieval-Augmented Generation) | Vector databases (Pinecone, Weaviate, pgvector), embedding models, chunking strategies |
| MLOps | Experiment tracking (MLflow), model registry, serving (Triton, vLLM), drift detection |
| AI Safety & Ethics | Alignment basics, red-teaming, responsible AI guidelines |

### 8. Security

| Category | Example Topics |
|---|---|
| Application Security | OWASP Top 10, input validation, CSP, CORS, SQL injection, XSS |
| Cryptography Basics | Symmetric/asymmetric encryption, hashing, TLS handshake |
| Identity & Access | SSO, SAML, LDAP, zero-trust architecture |
| Cloud Security | Shared responsibility model, IAM best practices, misconfiguration scanning |
| Penetration Testing Basics | Threat modelling, STRIDE, basic recon and enumeration |

### 9. Data Engineering & Analytics

| Category | Example Topics |
|---|---|
| Data Pipelines | ETL vs ELT, batch vs streaming, Apache Spark basics, dbt |
| Stream Processing | Apache Kafka in depth, Flink, Kafka Streams |
| Data Warehousing | Snowflake, BigQuery, columnar storage, star schema |
| Data Visualisation | BI tools, D3.js, dashboard design principles |
| Data Quality | Great Expectations, data contracts, lineage |

### 10. Emerging & Cross-Cutting Topics

| Category | Example Topics |
|---|---|
| Edge Computing | Cloudflare Workers, Deno Deploy, edge caching |
| Web3 & Distributed Systems | Consensus algorithms, IPFS basics, smart contracts (conceptual) |
| Platform Engineering | Internal Developer Platforms, backstage, golden paths |
| Developer Experience | Monorepo tooling (Nx, Turborepo), local development environments |
| Software Architecture Trends | Micro-frontends, modular monolith, event-driven microservices |

---

## Topic Metadata Schema

Each topic in the catalog carries the following fields:

```typescript
interface Topic {
  id: string;                    // slug, e.g. "redis-data-structures"
  label: string;                 // human-readable name
  description: string;           // 1-3 sentence summary
  categoryId: string;
  areaId: string;
  difficulty: "beginner" | "intermediate" | "advanced";
  estimatedMinutes: number;      // typical session length
  prerequisites: string[];       // topic IDs that should be completed first
  resources: Resource[];         // optional links (docs, articles, videos)
  tags: string[];                // free-form tags for search
  addedAt: string;               // ISO date
  updatedAt: string;
  isDeprecated: boolean;
}
```

---

## Prerequisite Graph

Topics form a **Directed Acyclic Graph (DAG)** of prerequisites. The Path Planner Agent uses a topological sort to produce an order that respects dependencies. For example:

```
linux-cli
   └── networking-fundamentals
          └── tcp-ip-deep-dive
                 └── http2-and-http3

python-basics
   └── llm-fundamentals
          ├── prompt-engineering
          └── langchain-agents
                 └── rag-fundamentals
```

---

## Catalog Governance

- Any developer can **propose** a new topic via a pull request to `data/catalog.json`.
- The **Catalog Updater Agent** also proposes topics automatically (weekly).
- All proposals are reviewed by a maintainer before merging.
- Deprecated topics are hidden from new users but preserved for users who have already completed them (to avoid breaking progress percentages).
