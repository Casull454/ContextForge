# ContextForge

## Overview

ContextForge is an extensible personal intelligence and automation platform designed to provide unified, conversational access to information, services, and automated workflows.

The platform combines voice-driven commands, workflow orchestration, artificial intelligence, and integration with local and external data sources.

## Project Objectives

- Provide a unified interface for accessing disparate data sources.
- Support voice-driven commands from mobile devices.
- Automate routine personal tasks and information retrieval.
- Integrate cloud-based and locally hosted AI models.
- Maintain a modular, extensible, and maintainable architecture.
- Minimize dependency on individual service providers.

## Architecture

The initial implementation uses n8n as the workflow orchestration engine, with Android Tasker serving as the voice-enabled client.

```mermaid
flowchart TD
    A[Android / Tasker] --> B[ContextForge Orchestrator]
    B --> C[Child Workflows]
    C --> D[Google Sheets]
    C --> E[Plex Media Server]
    C --> F[Local Data Sources]
    C --> G[External APIs]
    C --> H[AI Models]
```

## Workflow Catalog

| ID | Workflow | Purpose | Status |
|---|---|---|---|
| CF-00 | ContextForge Orchestrator | Command routing and execution management | Operational |
| CF-01 | Add Song to CheckOut | Add songs to a Google Sheets discovery list | Operational |
| CF-02 | Plex Movie Lookup | Plex catalog search, OMDb metadata enrichment, and formatted HTML email reporting | Operational |
| CF-UTIL-01 | Resolve Plex Endpoint

## Engineering Standards

ContextForge workflows follow consistent software engineering practices:

- Single responsibility
- Explicit input schemas
- Standardized response contracts
- Input validation
- External dependency failure handling
- Unexpected exception handling
- Machine-readable error codes
- Correlation IDs for execution traceability
- Inline workflow documentation
- Version-controlled workflow definitions
- Secure credential management

## Standard Response Contract

All application-level responses follow a consistent structure.

```json
{
  "success": true,
  "statusCode": 200,
  "errorCode": null,
  "message": "Operation completed successfully.",
  "correlationId": "100"
}
```

Error responses use appropriate HTTP status codes and standardized
error identifiers without exposing internal exception details.

## Repository Structure

```text
ContextForge/
├── README.md
├── .gitignore
├── workflows/
│   ├── CF-00-Orchestrator.json
│   └── CF-01-AddSongToCheckOut.json
│   └── CF-UTIL-01-Resolve Plex Endpoint.json
├── docs/
│   ├── architecture/
│   ├── contracts/
│   └── workflows/
├── tests/
└── src/
```

## Technology Stack

### Current

- n8n
- Android Tasker
- Google Sheets
- JavaScript
- JSON
- Git and GitHub
- REST APIs

### Planned

- ASP.NET Core
- PostgreSQL
- Docker
- Plex API
- Ollama
- Open-weight AI models
- Retrieval-augmented generation (RAG)
- Document indexing and semantic search

## Security

- Credentials and API keys must never be committed.
- Exported workflows must be reviewed for sensitive information.
- Authentication is managed at the orchestrator boundary.
- Internal exception details must not be exposed to clients.
- External services should use least-privilege access wherever possible.

## Development Roadmap

- [x] Voice-command integration
- [x] Central workflow orchestrator
- [x] Initial operational child workflow
- [x] Standardized response contracts
- [x] Input validation
- [x] Dependency failure handling
- [x] Execution traceability
- [x] Unexpected child workflow failure handling
- [x] Git-based workflow version control
- [x] Centralized error code catalog
- [x] Plex media catalog integration
- [x] OMDb movie metadata enrichment
- [x] HTML email report generation
- [x] Gmail integration
- [x] External dependency failure testing
- [ ] Automated regression testing
- [ ] AI-assisted information retrieval
- [ ] Local AI model integration
- [ ] Personal document intelligence
- [ ] Dedicated mobile application
- [ ] Movie title disambiguation
- [ ] AI-powered personalized movie recommendations
- [ ] Dynamic Plex endpoint discovery

## Project Status

Active development.

ContextForge is being developed incrementally, with an emphasis on
architectural quality, practical utility, maintainability, and
long-term extensibility.

## License

Private project. All rights reserved.
