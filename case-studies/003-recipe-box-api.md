
# Engineering Case Study 003

# Recipe Box API

**Catanz Technologies | Engineering Portfolio**

Secure Backend Architecture, Asynchronous Programming & Performance Optimization

## Project Information

| Field | Details |
|---|---|
| Developer | Matthew Catania |
| Project | Recipe Box API |
| Project Type | Academic Software Engineering |
| Development Method | AI-Assisted Software Engineering |
| Primary Language | Python |
| Framework | Flask |
| Source Code | Public |
| Engineering Focus | Backend Architecture, Security and Performance |

---

## 1. Executive Summary

Recipe Box API is a backend software engineering project demonstrating secure REST API development, modular application architecture, asynchronous programming, service integration and performance optimization.

The project progressed through multiple development stages, incorporating authentication, authorization, database migrations, caching, rate limiting, service separation and structured software verification.

A major engineering accomplishment was reducing five-ingredient nutrition retrieval time from 5.073 seconds to 1.047 seconds through concurrent request processing.

This represents a 4.84x speedup and approximately 79.4% reduction in retrieval time under controlled testing conditions.

## 2. Engineering Objectives

The project focused on developing a backend application capable of supporting:

- Secure user authentication.
- Recipe creation and management.
- Resource ownership enforcement.
- Persistent database storage.
- Modular application architecture.
- External nutrition service integration.
- Concurrent external API requests.
- Timeout handling and partial-result responses.
- Caching and rate limiting.
- Database migrations and data preservation.
- Structured regression and acceptance testing.
- Service separation and trust boundaries.

## 3. Conceptual Application Architecture

```mermaid
flowchart TD
    A[API Client] --> B[API Gateway]
    B --> C[Users Service]
    B --> D[Recipes Service]
    C --> E[Authentication and User Data]
    D --> F[JWT and Ownership Validation]
    F --> G[Recipe Data Operations]
    G --> H[SQLAlchemy ORM]
    H --> I[Database Storage]
    F --> J[Nutrition Integration]
    J --> K[Asynchronous HTTP Requests]
    K --> L[External Nutrition API]
    J --> M[Caching and Timeout Handling]
```

This diagram represents a conceptual overview of capabilities developed across project stages rather than an exact component diagram of a specific repository revision.

## 4. Technology Stack

| Category | Technologies and Capabilities |
|---|---|
| Programming Language | Python |
| Backend Framework | Flask |
| API Architecture | REST APIs |
| Database ORM | SQLAlchemy |
| Database | SQLite |
| Database Migrations | Flask-Migrate |
| Authentication | JWT |
| Password Security | Password Hashing |
| Authorization | Resource Ownership |
| Asynchronous Programming | asyncio |
| HTTP Integration | HTTPX |
| Performance | Concurrent Requests, Caching |
| Traffic Controls | Rate Limiting |
| Reliability | Timeouts, Partial Responses |
| Architecture | Modular Layers, Service Separation |
| Version Control | Git, GitHub |
| Development Tools | VS Code, AI-Assisted Development Tools |

## 5. Engineering Responsibilities

| Engineering Activity | Responsibility |
|---|---|
| Requirements Engineering | Establish functional and technical requirements |
| Application Architecture | Define routing, service and data layers |
| Security | Implement and verify authentication and ownership controls |
| Performance Engineering | Investigate request latency and optimize execution |
| Service Integration | Integrate external nutrition information |
| Reliability | Establish timeout and partial-response behavior |
| Database Management | Verify migrations and data preservation |
| Software Validation | Conduct acceptance, isolation and cache consistency checks |
| Technical Documentation | Record engineering decisions and verification evidence |

## 6. Engineering Challenge: Asynchronous Performance

### 6.1 Problem

Sequential external nutrition requests introduced cumulative latency when retrieving information for recipes containing multiple ingredients.

Each external request contributed to the total processing time.

The engineering objective was to improve retrieval performance while maintaining functional accuracy and predictable failure handling.

### 6.2 Engineering Approach

The application incorporated asynchronous HTTP requests using Python and HTTPX.

Independent ingredient requests could execute concurrently rather than waiting for each preceding request to finish.

Timeout handling and partial-result responses were incorporated to support predictable behavior when external services were delayed or unavailable.

### 6.3 Execution Model

```mermaid
flowchart LR
    subgraph Sequential
        A[Request 1] --> B[Request 2]
        B --> C[Request 3]
        C --> D[Request 4]
        D --> E[Request 5]
    end

    subgraph Concurrent
        F[Start] --> G[Request 1]
        F --> H[Request 2]
        F --> I[Request 3]
        F --> J[Request 4]
        F --> K[Request 5]
        G --> L[Collect Results]
        H --> L
        I --> L
        J --> L
        K --> L
    end
```

### 6.4 Measured Performance Results

| Metric | Result |
|---|---:|
| Sequential Retrieval Time | 5.073 seconds |
| Concurrent Retrieval Time | 1.047 seconds |
| Absolute Time Reduction | 4.026 seconds |
| Performance Speedup | 4.84x |
| Retrieval Time Reduction | 79.4% |

These results were obtained through controlled five-ingredient retrieval testing.

Actual performance may vary depending on network conditions, external service response times and deployment environment.

## 7. Security and Authorization

The application incorporated security controls intended to protect user accounts and application resources.

Security capabilities included:

- JWT-based authentication.
- Password hashing.
- Resource ownership enforcement.
- Authorization checks.
- Input validation.
- Service-level trust boundaries.
- Rate limiting.
- Structured rejection behavior.

The development process emphasized verifying that users could not improperly access resources belonging to other users.

Security validation was treated as a functional engineering requirement rather than an optional feature.

## 8. Modular Architecture and Service Separation

The project incorporated modular application layers and progressed toward separated service responsibilities.

Development concepts included:

- Routing and request handling.
- Application service responsibilities.
- Data access operations.
- User service ownership.
- Recipe service ownership.
- Gateway composition.
- Internal service authentication.
- External user authentication.
- Timeout handling.
- Degraded service responses.

This work demonstrated the importance of clearly defined service ownership and trust boundaries.

## 9. Database Migration and Data Preservation

Database changes were implemented through structured migration practices.

A key engineering requirement was preserving existing application records during refactoring and schema changes.

### Verified Data Preservation

| Record Type | Records Preserved |
|---|---:|
| Existing Users | 11 |
| Existing Recipes | 7 |

Existing user and recipe records were preserved during the documented migration.

This demonstrated the importance of data integrity when introducing application architecture and database changes.

## 10. Software Quality and Validation

The application underwent structured testing to verify behavior following development and refactoring.

### Verified Engineering Results

| Verification Category | Result |
|---|---:|
| Acceptance Checks | 85/85 |
| Isolation Checks | 24/24 |
| Cache Consistency Checks | 6/6 |
| Existing Users Preserved | 11 |
| Existing Recipes Preserved | 7 |
| Performance Speedup | 4.84x |

Verification focused on:

- Functional API behavior.
- Authentication and authorization.
- Resource isolation.
- Cache consistency.
- Data preservation.
- Performance behavior.
- Regression prevention.

Reported checks reflect documented project verification results. They are not represented as an independently certified security assessment.

## 11. AI-Assisted Engineering Methodology

AI-assisted software development tools supported implementation, technical investigation and iterative refinement.

My engineering responsibilities included:

1. Defining functional requirements.
2. Establishing application architecture.
3. Directing implementation.
4. Reviewing generated code.
5. Investigating performance limitations.
6. Defining acceptance criteria.
7. Verifying application behavior.
8. Reviewing corrective implementation.
9. Documenting technical results.

The development process emphasized evidence-based verification rather than assuming that generated implementation was correct.

## 12. Engineering Lessons

Recipe Box API demonstrated several important software engineering principles:

- Performance improvements should be measured rather than assumed.
- Concurrent processing can reduce cumulative external request latency.
- Authentication and authorization must be verified independently.
- Resource ownership is a fundamental application security requirement.
- External service failures require predictable handling.
- Database migrations must preserve existing application data.
- Modular architecture supports maintainability and service separation.
- Regression testing provides evidence that existing functionality remains intact after changes.

## 13. Engineering Outcome

Recipe Box API demonstrates practical backend engineering capabilities across secure API development, asynchronous programming, modular architecture, database management and structured software validation.

The project provides measurable evidence of performance improvement while maintaining functional requirements.

Key demonstrated capabilities include:

- Python backend development.
- Flask application architecture.
- REST API development.
- Authentication and authorization.
- Asynchronous programming.
- External service integration.
- Performance benchmarking.
- Caching and rate limiting.
- Database migrations.
- Data integrity verification.
- Software quality assurance.
- AI-assisted software engineering.

## 14. Public Engineering Evidence

- [Recipe Box API GitHub Repository](https://github.com/Catanz85/recipe-box-api-matt)
- [Developer GitHub Profile](https://github.com/Catanz85)

## 15. Project Limitations

Performance results reflect a controlled test scenario and should not be interpreted as universal production performance guarantees.

Architecture diagrams represent conceptual capabilities developed across project stages.

Reported verification results are based on documented academic development and testing activities.

---

[Return to Engineering Portfolio](../README.md)

**Catanz Technologies**

*Requirements. Architecture. Implementation. Verification.*
