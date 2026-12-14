# PayTrace AI

**An extensible, API-first engine for intelligent payment reconciliation.**

PayTrace AI is an open-source project designed to extract payment information from documents, validate payment evidence, detect discrepancies, and automate reconciliation workflows using AI and deterministic business rules.

The project combines .NET, Go, PostgreSQL, and external AI providers to create an extensible foundation for intelligent financial document processing.

## Why PayTrace AI?

Payment reconciliation often involves manually reviewing receipts, comparing transaction references, checking amounts, and identifying inconsistencies.

PayTrace AI aims to simplify this process through:

- AI-powered document extraction.
- Deterministic payment validation.
- Automated discrepancy detection.
- Asynchronous document processing.
- Extensible AI provider integrations.
- Human review workflows.
- Auditable reconciliation results.

## Core Principle

**AI extracts and explains. Deterministic code validates. Humans review uncertain cases.**

A payment receipt is evidence, not proof of bank settlement. Actual settlement confirmation requires a trusted integration with a bank or payment provider.

## Architecture

| Component      | Technology             | Responsibility                        |
| -------------- | ---------------------- | ------------------------------------- |
| API            | ASP.NET Core / .NET 10 | REST API and application workflows    |
| Domain         | C#                     | Financial rules and reconciliation    |
| Infrastructure | C#                     | Persistence and external integrations |
| Worker         | Go                     | Asynchronous document processing      |
| Database       | PostgreSQL             | Persistent data and job coordination  |
| Vector Search  | pgvector               | Semantic retrieval                    |
| AI             | OpenAI API initially   | Structured document extraction        |
| Testing        | xUnit                  | Automated testing                     |
| Containers     | Docker                 | Local development                     |

## Processing Workflow

1. A client registers an expected payment.
2. A user uploads payment evidence.
3. The API stores the document and creates a processing job.
4. The Go worker claims the job.
5. The document is processed using an external AI provider.
6. Structured payment information is returned.
7. The .NET domain validates the extracted information.
8. A reconciliation result is generated.
9. Uncertain cases are sent for human review.

## Repository Structure

```text
paytrace-ai/
├── src/
│   ├── PayTrace.Api/
│   ├── PayTrace.Application/
│   ├── PayTrace.Domain/
│   └── PayTrace.Infrastructure/
├── worker/
│   └── paytrace-worker/
├── tests/
│   ├── PayTrace.Domain.Tests/
│   ├── PayTrace.Application.Tests/
│   └── PayTrace.IntegrationTests/
├── docs/
├── docker-compose.yml
├── .env.example
├── .gitignore
├── LICENSE
└── README.md
```

## Getting Started

### Requirements

- .NET 10 SDK
- Go
- Docker
- PostgreSQL
- An OpenAI API key for AI extraction features

### Configuration

Create a local `.env` file using `.env.example` as a reference.

Example configuration:

```env
ConnectionStrings__Default=Host=localhost;Port=5432;Database=paytrace;Username=postgres;Password=postgres

OpenAI__ApiKey=
OpenAI__Model=

Storage__Path=./storage

Worker__PollInterval=3
```

Never commit secrets or API keys.

### Development Status

- [ ] Solution and project structure
- [ ] Domain models
- [ ] Deterministic reconciliation engine
- [ ] Domain unit tests
- [ ] PostgreSQL integration
- [ ] REST API
- [ ] Document upload and storage
- [ ] AI extraction provider
- [ ] Go background worker
- [ ] Job leasing and retries
- [ ] RAG integration
- [ ] Docker Compose environment
- [ ] CI pipeline
- [ ] Public demo

## Financial Correctness and Safety

PayTrace AI is designed with financial correctness as a priority.

- Monetary values use decimal arithmetic.
- AI output is treated as untrusted input.
- Business validation is deterministic.
- Missing or ambiguous information requires review.
- Processing jobs must be idempotent.
- Every reconciliation decision should be auditable.
- Receipt matching does not imply confirmed bank settlement.

## Roadmap

### Phase 1 — Foundation

Project structure, domain models, and deterministic reconciliation.

### Phase 2 — API and Persistence

REST endpoints, PostgreSQL, and database migrations.

### Phase 3 — Document Processing

Document intake, storage, and metadata validation.

### Phase 4 — AI Extraction

External AI provider integration and structured outputs.

### Phase 5 — Go Worker

Asynchronous processing, leases, retries, and idempotency.

### Phase 6 — RAG

Policy and documentation retrieval using pgvector.

### Phase 7 — Community Release

Documentation, Docker demo, examples, and contribution guidelines.

## Contributing

Contributions, ideas, bug reports, and discussions are welcome.

The goal is to build a useful, extensible, community-driven project.

## License

MIT License — see the LICENSE file for details.

## Project Vision

PayTrace AI aims to provide a reusable foundation for intelligent payment reconciliation, document processing, and financial automation.
