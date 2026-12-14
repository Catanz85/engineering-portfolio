
# Engineering Case Study 006

# Deployment Engineering Challenge

**Catanz Technologies | Engineering Portfolio**

Deployment Troubleshooting, Root Cause Analysis & Configuration Management

## Project Information

| Field | Details |
|---|---|
| Developer | Matthew Catania |
| Project Type | Academic Deployment Engineering Challenge |
| Engineering Focus | Deployment Troubleshooting and Corrective Verification |
| Development Method | AI-Assisted Software Engineering |
| Environment | Containerized Application |
| Application Server | Gunicorn |
| Database | PostgreSQL |
| Status | Completed |
| Final Acceptance | 5/5 Checks Passed |

---

## 1. Executive Summary

The Deployment Engineering Challenge involved diagnosing and correcting configuration defects within a separate software application.

The application contained three deployment configuration defects affecting authentication, application server accessibility and database connectivity.

The engineering objective was to identify and resolve the underlying deployment problems while preserving existing application logic.

All three configuration defects were successfully corrected.

Final verification resulted in 5/5 acceptance checks passing, with database persistence verified through complete container recreation.

## 2. Engineering Problem

Software applications can fail to operate correctly even when their underlying application logic is functional.

Deployment failures may originate from:

- Missing environment variables.
- Incorrect application server configuration.
- Container networking problems.
- Database connectivity issues.
- Incorrect service configuration.
- Differences between development and deployment environments.

The challenge required identifying the actual source of each failure rather than introducing unnecessary changes to application logic.

## 3. Engineering Objectives

The primary engineering objectives included:

- Investigate application deployment failures.
- Identify underlying configuration defects.
- Distinguish application logic problems from deployment problems.
- Correct authentication configuration.
- Correct application server network binding.
- Correct PostgreSQL connectivity.
- Preserve existing application logic.
- Verify successful application operation.
- Verify persistent database storage.
- Complete all final acceptance checks.

## 4. Conceptual Deployment Architecture

```mermaid
flowchart TD
    A[HTTP Client] --> B[Application Network Binding]
    B --> C[Gunicorn Application Server]
    C --> D[Existing Application Logic]
    E[Environment Configuration] --> D
    D --> F[Database Connection Configuration]
    F --> G[PostgreSQL Container]
    G --> H[Persistent Database Storage]
    I[Container Orchestration] -.-> C
    I -.-> G
    J[Acceptance Verification] -.-> A
    J -.-> H
```

This diagram represents a conceptual deployment architecture illustrating the configuration areas involved in the engineering challenge.

It is not an exact source-code-derived component diagram.

## 5. Technology Stack

| Category | Technologies and Capabilities |
|---|---|
| Application Environment | Python Backend Application |
| Application Server | Gunicorn |
| Database | PostgreSQL |
| Containerization | Docker |
| Container Orchestration | Docker Compose |
| Configuration | Environment Variables |
| Networking | Container Networking and Service Connectivity |
| Verification | HTTP Acceptance Testing |
| Data Management | Persistent Database Storage |
| Engineering Method | Root Cause Analysis |
| Development Support | AI-Assisted Engineering Tools |

## 6. Engineering Responsibilities

| Engineering Activity | Responsibility |
|---|---|
| Defect Investigation | Identify deployment configuration failures |
| Root Cause Analysis | Determine the underlying cause of each failure |
| Configuration Management | Correct environment and service configuration |
| Application Server Configuration | Restore appropriate network accessibility |
| Database Connectivity | Correct database connection configuration |
| Change Control | Preserve existing application logic |
| Acceptance Testing | Verify corrected application behavior |
| Data Integrity | Verify database persistence |
| Technical Documentation | Record defects, corrective actions and results |

## 7. Defect Investigation and Corrective Actions

### 7.1 Defect 001: Missing Authentication Environment Variable

**Problem**

A required authentication environment variable was missing from the deployment configuration.

**Root Cause**

The application environment did not contain a required authentication configuration value.

**Corrective Action**

Corrected the deployment environment configuration to provide the required variable.

**Engineering Principle**

Required application configuration must be available within the intended execution environment.

Authentication configuration problems should be investigated before modifying authentication logic.

**Result**

Authentication configuration corrected without modifying application logic.

---

### 7.2 Defect 002: Incorrect Gunicorn Network Binding

**Problem**

The Gunicorn application server was configured with an incorrect network binding.

**Root Cause**

The application server network configuration prevented the intended application accessibility.

**Corrective Action**

Corrected the Gunicorn network binding configuration.

**Engineering Principle**

Application server accessibility depends on appropriate network binding and deployment configuration.

A running application process does not necessarily indicate that the application is accessible to its intended clients.

**Result**

Application server network binding corrected without modifying application logic.

---

### 7.3 Defect 003: Incorrect PostgreSQL Connection Hostname

**Problem**

The application contained an incorrect PostgreSQL connection hostname in its deployment configuration.

**Root Cause**

The configured database hostname did not correctly identify the intended PostgreSQL service.

**Corrective Action**

Corrected the database connection hostname within the deployment configuration.

**Engineering Principle**

Containerized applications must use connection settings appropriate to their deployment environment and service networking configuration.

Database connection failures do not necessarily indicate defects in database queries, schemas or application data operations.

**Result**

PostgreSQL connectivity restored without modifying application logic.

## 8. Root Cause Analysis Summary

| Defect | Root Cause Category | Corrective Action | Status |
|---|---|---|---|
| Authentication Failure | Environment Configuration | Supply Required Authentication Variable | Resolved |
| Application Accessibility | Network Binding | Correct Gunicorn Configuration | Resolved |
| Database Connectivity | Service Hostname | Correct PostgreSQL Connection Hostname | Resolved |

All three defects were resolved through deployment configuration changes.

Existing application logic was preserved.

## 9. Troubleshooting Methodology

The engineering challenge followed a configuration-focused troubleshooting approach.

```mermaid
flowchart TD
    A[Identify Observed Failure] --> B[Investigate Environment]
    B --> C[Identify Root Cause]
    C --> D[Establish Corrective Action]
    D --> E[Apply Targeted Configuration Change]
    E --> F[Execute Verification]
    F --> G{Acceptance Criteria Met?}
    G -->|No| B
    G -->|Yes| H[Document Verified Result]
    H --> I[Final Acceptance Testing]
```

The troubleshooting methodology emphasizes:

1. Identify the observed failure.
2. Investigate the relevant execution environment.
3. Determine the underlying root cause.
4. Establish a targeted corrective action.
5. Avoid unrelated implementation changes.
6. Verify corrected application behavior.
7. Document the resulting engineering evidence.

## 10. Database Persistence Verification

Successful application connectivity alone does not establish that database records will survive container recreation.

The engineering challenge included verification of persistent database storage.

Database persistence was successfully verified through complete container recreation.

This demonstrated the distinction between temporary container state and persistent application data.

The documented verification confirmed that application data persisted through the tested container recreation procedure.

## 11. Verified Engineering Results

| Verification Metric | Result |
|---|---:|
| Deployment Configuration Defects Identified | 3 |
| Deployment Configuration Defects Corrected | 3/3 |
| Final Acceptance Checks | 5/5 |
| Application Logic Modifications | None |
| Database Persistence Through Container Recreation | Verified |
| Final Acceptance Status | Passed |

All five final acceptance checks were successfully completed.

Combined with GTI Performance v1.0, the two applications recorded 684 successful formal HTTP verification executions.

This combined figure represents execution counts, including repeated verification activities, rather than unique test cases.

## 12. AI-Assisted Engineering Methodology

AI-assisted engineering tools supported technical investigation, troubleshooting and corrective implementation.

My engineering responsibilities included:

- Evaluating the observed deployment failures.
- Investigating possible root causes.
- Directing targeted corrective actions.
- Reviewing configuration changes.
- Preserving existing application logic.
- Establishing acceptance expectations.
- Verifying corrected behavior.
- Reviewing database persistence results.
- Documenting the final engineering outcome.

The use of AI-assisted tools did not replace responsibility for technical decisions or acceptance verification.

## 13. Engineering Lessons

The challenge demonstrated several important deployment engineering principles.

- Application failures may originate outside application source code.
- Configuration defects should be distinguished from implementation defects.
- Environment variables are part of the application deployment contract.
- Network binding affects application accessibility.
- Container networking influences service connectivity.
- Database persistence must be explicitly verified.
- Targeted corrective actions reduce unnecessary changes and regression risk.
- Successful deployment should be established through measurable acceptance criteria.
- A running container is not sufficient evidence of complete application functionality.

## 14. Transferable Engineering Capabilities

| Engineering Capability | Demonstrated Application |
|---|---|
| Root Cause Analysis | Identified Three Configuration Defects |
| Deployment Troubleshooting | Corrected Application Deployment Failures |
| Configuration Management | Corrected Environment and Service Settings |
| Container Networking | Restored Application and Database Connectivity |
| Change Control | Preserved Existing Application Logic |
| Database Management | Verified Persistent Storage |
| Software Quality Assurance | Completed Final Acceptance Testing |
| Technical Judgment | Selected Targeted Corrective Actions |

## 15. Engineering Outcome

The Deployment Engineering Challenge demonstrates practical troubleshooting capabilities across application deployment, environment configuration, container networking, database connectivity and structured software validation.

The project demonstrates the ability to distinguish deployment defects from application logic defects and establish corrective actions without introducing unnecessary software changes.

Key demonstrated capabilities include:

- Deployment engineering.
- Root cause analysis.
- Technical troubleshooting.
- Environment-driven configuration.
- Gunicorn application server configuration.
- Docker containerization.
- Container networking.
- PostgreSQL connectivity.
- Persistent storage verification.
- Corrective action verification.
- Acceptance testing.
- AI-assisted software engineering.

## 16. Project Status and Limitations

**Status: Completed**

All three documented deployment configuration defects were corrected.

All five final acceptance checks passed.

Database persistence was verified through complete container recreation.

Results reflect the documented engineering challenge and its defined acceptance requirements.

No unsupported production scalability, security certification or application availability claims are made.

---

[Return to Engineering Portfolio](../README.md)

**Catanz Technologies**

*Requirements. Architecture. Implementation. Verification.*
