
# Engineering Case Study 001

# GTI Performance v1.0

**Catanz Technologies | Engineering Portfolio**

Backend Software Engineering, Cloud Deployment & Release Validation

## Project Information

| Field | Details |
|---|---|
| Developer | Matthew Catania |
| Project | GTI Performance |
| Version | 1.0 |
| Release Date | December 13, 2026 |
| Project Type | Maestro College Backend Engineering Capstone |
| Development Method | AI-Assisted Software Engineering |
| Release Status | Public v1.0 |
| Academic Verification | Final technical checklist accepted by instructor |

---

## 1. Executive Summary

GTI Performance is a publicly released backend software application developed as part of the Maestro College backend engineering capstone.

The project demonstrates the design, implementation, validation and cloud deployment of a secure REST API using AI-assisted software engineering practices.

Development emphasized functional requirements, modular architecture, authentication, authorization, database integrity, reproducible deployment and evidence-based release acceptance.

The final technical checklist was formally accepted by the instructor.

## 2. Engineering Objectives

The project required a backend application supporting:

- Secure user authentication.
- Role-based authorization.
- REST API operations.
- Resource ownership enforcement.
- Persistent database storage.
- Database schema migrations.
- Standardized API error handling.
- Input validation.
- Bounded pagination.
- Reproducible containerized installation.
- Hosted cloud deployment.
- Structured regression and acceptance testing.

## 3. Technical Architecture

```mermaid
flowchart TD
    A[API Client] --> B[Gunicorn / Flask Application]
    B --> C[Application Factory and Blueprints]
    C --> D[Authentication and Authorization]
    D --> E[Input Validation and Error Contracts]
    E --> F[Application Data Operations]
    F --> G[SQLAlchemy ORM]
    G --> H[PostgreSQL]
    G --> I[SQLite]
    J[Alembic Migrations] --> H
    J --> I
    K[Render Cloud Deployment] -.-> B
    L[Docker Compose] -.-> B
```

The diagram represents the conceptual architecture based on documented project capabilities. It is not a source-code-derived component diagram.

## 4. Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Backend Framework | Flask |
| API Architecture | REST |
| Application Structure | Application Factory, Blueprints |
| Database ORM | SQLAlchemy |
| Database Migrations | Alembic |
| Databases | PostgreSQL, SQLite |
| Authentication | JWT |
| Authorization | Role-Based Authorization, Resource Ownership |
| Containerization | Docker, Docker Compose |
| Application Server | Gunicorn |
| Cloud Hosting | Render |
| Managed Database | Neon PostgreSQL |
| Version Control | Git, GitHub |
| AI Development | OpenAI Codex |
| Configuration | Environment-Driven Configuration |

## 5. Engineering Responsibilities

As the developer, I maintained responsibility for the following activities:

| Engineering Activity | Responsibility |
|---|---|
| Requirements Engineering | Define functional and technical expectations |
| Architecture | Establish application structure and technology choices |
| Implementation | Direct AI-assisted software implementation |
| Code Review | Review implementation against requirements |
| Defect Investigation | Identify failures and determine corrective actions |
| Validation | Establish and execute acceptance and regression checks |
| Security | Review authentication, authorization and credential screening |
| Deployment | Verify hosted operation and installation reproducibility |
| Release Management | Establish release readiness and versioned source |

AI-assisted development accelerated implementation while technical decisions and verification remained human-directed.

## 6. Engineering Challenges and Corrective Actions

### 6.1 Hosted Authentication Validation

Three historical hosted authentication assertion failures were identified during verification.

The failures were subsequently resolved, and final hosted acceptance testing passed all 22 checks.

**Final result:** 22/22 hosted acceptance checks passed.

### 6.2 Historical Credential Screening

Historical repository screening was conducted to identify potential committed credentials.

Screening covered:

- 28 historical commits.
- 59 unique historical file versions.
- 18 potential credential findings.

All 18 findings were reviewed. No actual committed credentials were identified by the screening.

This result reflects the scope of the documented screening and does not constitute a comprehensive security certification.

### 6.3 Deployment Reproducibility

The application was independently verified through a clean-clone installation using Docker Compose.

Verification established that the released application could be reproduced without relying solely on the original development environment.

**Final result:** 7/7 independent clean-clone verification checks passed.

### 6.4 Release Configuration Management

The application was prepared for public release through structured verification and release management.

Release outcomes included:

- Public version 1.0 release.
- Synchronized GitHub release tag.
- Independently reproducible installation.
- Zero open release blockers.

## 7. Verified Engineering Results

| Verification Metric | Result |
|---|---:|
| REST API Operations | 12 |
| Successful Formal HTTP Verification Executions | 679 |
| Hosted Acceptance Checks | 22/22 |
| Independent Clean-Clone Verification Checks | 7/7 |
| Historical Commits Screened | 28 |
| Unique Historical File Versions Screened | 59 |
| Potential Credential Findings Reviewed | 18/18 |
| Historical Hosted Authentication Assertion Failures | 3, resolved |
| Open Release Blockers | 0 |

Verification executions include repeated regression testing. The reported total does not represent 679 unique test cases.

## 8. AI-Assisted Engineering Approach

OpenAI Codex was utilized to accelerate software implementation, technical investigation and development workflows.

My responsibilities included:

- Establishing functional requirements.
- Defining application architecture.
- Directing implementation.
- Reviewing generated code.
- Investigating technical failures.
- Establishing acceptance criteria.
- Verifying corrective actions.
- Evaluating release readiness.

AI-generated implementation was not assumed to be correct without verification.

## 9. Engineering Outcome

GTI Performance v1.0 demonstrates the ability to deliver a backend software application through requirements development, architecture, AI-assisted implementation, defect investigation, structured validation, cloud deployment and public release.

The project applies quality assurance principles developed through municipal engineering and technical inspection experience to modern software engineering.

Key demonstrated capabilities include:

- Backend software engineering.
- REST API architecture.
- Authentication and authorization.
- Database integration and migrations.
- Containerized application deployment.
- Cloud deployment.
- Software quality assurance.
- Defect investigation.
- Regression and acceptance testing.
- Release management.
- AI-assisted software development.

## 10. Public Engineering Evidence

- [Public GitHub Repository](https://github.com/Catanz85/gti-performance)
- [Version 1.0 Released Source](https://github.com/Catanz85/gti-performance/tree/v1.0)
- [Live API Health Endpoint](https://gti-performance.onrender.com/health)

## 11. Project Status

**Public v1.0 release completed December 13, 2026.**

The final capstone technical checklist was formally accepted by the instructor.

This project milestone does not represent completion of the entire academic degree program.

Reported verification results reflect documented project testing and release checkpoints.

---

[Return to Engineering Portfolio](../README.md)

**Catanz Technologies**

*Requirements. Architecture. Implementation. Verification.*
