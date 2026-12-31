# Monthly Work & Technical Progress Report

**Role:** DevOps Engineer  
**Training Repository:** `mittapallikishore/Azure-Devops-Training`  
**Working Branch:** `test/pipeline-failure`

## Executive Summary

This report consolidates the technical learning, project analysis, architecture work, repository documentation and DevOps-related activities completed or progressed during the monthly reporting cycle. The key workstreams include DevOps and Azure fundamentals, database indexing, CDN, reverse proxy, service mesh, real-time communication, observability, the BLE-Based Offline Digital Wallet project, the Uber Real-Time Ride Booking System design, Azure DevOps pipeline review and a technical feasibility assessment.

Project analysis, architecture planning, learning exercises and documentation are described as such. This report does not imply that a complete production application was built or deployed where that was not established.

## 1. DevOps, Cloud and Delivery Fundamentals

- **Version control:** Git repository management, branching, commits, merging, rebasing, synchronization, conflict handling and repository hygiene.
- **Azure DevOps:** Organizations, projects, repositories, pipeline definitions, YAML structure, CI/PR triggers, queue permissions and pipeline execution.
- **CI/CD:** Build, test, artifact creation, deployment, validation and rollback concepts.
- **Containers:** Docker fundamentals, image lifecycle and Azure Container Registry concepts.
- **Orchestration:** Kubernetes and AKS fundamentals, deployments and managed cluster concepts.
- **Cloud infrastructure:** Compute, networking, storage, databases, hosting, security and environment planning.
- **Operations:** Availability, backup, disaster recovery, fault tolerance and infrastructure monitoring.

## 2. Database Indexing and Performance

Database indexing was studied through structured technical material and practical SQL-oriented exercises.

- Purpose of primary and secondary indexes and how indexes support data retrieval.
- B-Tree and B+Tree concepts, including search, insertion, deletion, node splitting, borrowing and merging.
- Comparison of important index types and appropriate use cases.
- SQL indexing examples, query execution-plan concepts, query performance and disk I/O considerations.
- Index selection, maintenance, troubleshooting and production-oriented scenarios.
- Organized database indexing learning material in the training repository with explanations, exercises and supporting notes.

## 3. Application Architecture and Real-Time Communication

### Content Delivery Network (CDN)
Studied edge delivery, caching, cache TTL, cache behaviour, latency reduction, security and CDN provider concepts including Azure Front Door and CloudFront.

### Reverse Proxy / NGINX
Covered reverse-proxy purpose, request routing, backend protection, upstream services and relationship with load balancing. Applied the concepts to an e-commerce traffic scenario involving login, product and payment requests.

### Service Mesh
Studied service discovery versus service mesh, service-to-service communication, traffic management, reliability and operational visibility.

### Server-Sent Events (SSE) and WebSockets
Covered SSE for server-to-client streaming and WebSockets for persistent bidirectional communication, including connection lifecycle and real-time application use cases.

### Observability
Covered logs, metrics, traces, dashboards, alerts and SLI/SLO concepts for diagnosing application and infrastructure health.

Supporting training folders and documentation were maintained for these architecture topics, including explanations, examples and practical scenarios.

## 4. BLE-Based Offline Digital Wallet Application

### 4.1 Project Overview

The BLE Wallet is a proposed mobile customer/merchant wallet that supports simulated offline payments between nearby devices using Bluetooth Low Energy (BLE). Payment information is exchanged locally when internet connectivity is unavailable, then synchronized with backend REST APIs and a database when connectivity returns. The project uses simulated balances and transactions; it is not a real-money payment system.

### 4.2 Project Components and Architecture

- **Customer mobile application:** User registration/login, wallet view, simulated balance, offline allocation/limit, payment authorization, transaction history and local transaction records.
- **Merchant mobile application:** Nearby payer discovery, payment request creation, incoming payment-message handling, verification result, receipt and transaction status.
- **BLE communication layer:** Nearby-device advertising and scanning, connection establishment and data exchange using BLE roles and GATT-organized services/characteristics.
- **Backend REST APIs:** User and wallet services, transaction submission, validation, synchronization, status retrieval and history.
- **Database / transaction ledger:** Persistent user, wallet and transaction information, unique transaction identifiers, transaction states and audit/history records.
- **Authentication and transaction security:** Login, PIN/biometric user authorization, authenticated transaction messages and cryptographic signing/verification requirements.
- **Offline storage and synchronization:** Local pending transaction storage, retry/sync handling and reconciliation with backend records.
- **Admin dashboard:** Operational view of users, transactions, statuses and synchronization or exception records.

### 4.3 End-to-End Offline Payment Workflow

1. The user registers or logs in and opens the simulated wallet.
2. The payer receives or configures an offline spending allocation/limit according to the wallet rules.
3. The payer and merchant devices discover one another using BLE advertising and scanning.
4. The merchant creates a payment request containing the requested amount and relevant transaction context.
5. The payer application validates the amount against the available simulated balance and offline allocation.
6. The payer authorizes the transaction using the configured PIN or biometric mechanism.
7. The application prepares a unique transaction message containing transaction ID, payer/receiver references, amount, authorization context and required authenticity data.
8. The payment message is transferred over the BLE connection.
9. The merchant application validates the received message, including transaction identity, authenticity, authorization, duplicate status and transaction details.
10. The devices store the local transaction result and create a receipt or transaction-history entry.
11. When internet connectivity is available, the pending transaction is submitted to backend APIs for server-side validation and synchronization.
12. The backend checks the transaction and duplicate/conflict conditions, persists accepted records and returns an updated synchronization status.

### 4.4 BLE Concepts and Communication Considerations

- Reviewed BLE advertising and scanning as the nearby-device discovery mechanism.
- Covered Central and Peripheral roles and how devices participate in discovery and communication.
- Reviewed GATT services and characteristics as the structure for exchanging application data.
- Considered device permissions, Bluetooth availability, operating-system restrictions, device compatibility, connection range and interrupted connections.
- Recognized that BLE provides local device communication and is not itself a cloud-hosting or backend service.

### 4.5 Transaction Validation, Security and Data Integrity

- Each payment should carry a unique transaction ID to support duplicate detection and reconciliation.
- The receiver should validate message authenticity, transaction details and payer authorization before treating a payment as accepted.
- Cryptographic signing and verification were identified as required design considerations; the exact cryptographic implementation remains a technical decision for the project team.
- An unverified or incomplete payment must not increase the receiver's confirmed wallet balance.
- The system should distinguish locally received, pending synchronization, backend-confirmed, rejected and failed transaction states.
- Backend validation should protect against duplicate submissions, conflicting records and replayed or invalid transaction messages.

### 4.6 Offline Scenarios and Failure Handling

| Scenario | Expected handling considered |
|---|---|
| Insufficient balance or offline allocation | Reject the payment request before transfer or authorization is completed. |
| BLE connection interruption | Mark the attempt appropriately, avoid treating an incomplete transfer as confirmed and allow a controlled retry. |
| Invalid or unauthenticated message | Reject the message and do not credit the merchant's confirmed balance. |
| Duplicate transaction message | Use the unique transaction ID and validation records to detect and prevent duplicate processing. |
| Internet unavailable after BLE payment | Keep the transaction in a pending-sync state and retry backend synchronization when connectivity returns. |
| Backend conflict or rejection | Retain the server response and transaction state for reconciliation; do not silently mark the transaction as confirmed. |
| Device or application restart | Use persisted local transaction records to recover pending status and synchronization work. |

### 4.7 Receipt and Transaction Record

The receipt concept includes a unique transaction ID, payer and receiver references, amount, BLE payment method, local transaction status and backend synchronization status. Local receipt creation is separate from backend confirmation; the user interface should clearly show whether a transaction is pending or confirmed.

### 4.8 DevOps Responsibilities and Operational Considerations

- **Mobile delivery:** Support Android/iOS build pipelines, versioning, release packaging and controlled distribution.
- **Device testing:** Plan testing across supported device models, operating-system versions, BLE permissions and connection behaviours.
- **Backend deployment:** Build and deploy REST API services across development, testing and production environments.
- **Database operations:** Provision and maintain database environments, backups, access controls and recovery procedures.
- **Synchronization monitoring:** Monitor pending transactions, retry queues, API errors, latency, failed synchronization and reconciliation exceptions.
- **Logging and troubleshooting:** Correlate mobile, API and backend logs using transaction identifiers while protecting sensitive information.
- **Security and configuration:** Manage secrets, environment configuration, access permissions and secure release practices.
- **Admin dashboard delivery:** Deploy and monitor the dashboard used to review transaction and operational status.

**BLE project outcome:** The project workflow, components, BLE communication model, offline transaction lifecycle, validation/security requirements, failure cases, synchronization behaviour and DevOps responsibilities were analysed and documented as a project understanding and feasibility/design exercise. This report does not claim that production payment functionality or final cryptographic implementation was completed.

## 5. Uber Real-Time Ride Booking System Design

The Uber-style ride-booking system was used as an end-to-end system-design learning project to understand how a large real-time application is structured, how requests flow between services and what DevOps must consider for deployment and operations.

### Five-Phase Project Coverage

1. **Requirements and problem understanding:** Functional and non-functional requirements, rider/driver roles, use cases, capacity estimation and core design challenges.
2. **High-level design:** Overall architecture, component responsibilities, API Gateway, microservices and end-to-end ride-request flow.
3. **Low-level design:** Detailed service interactions, data models, object-oriented design concepts, SOLID/UML and concurrency considerations.
4. **Data and real-time workflows:** Database design, ride booking and matching, driver acceptance, live location updates, real-time communication and event processing.
5. **Integrated architecture and operations:** Scalability, reliability, security, observability, deployment, failure handling and integrated system view.

### Architecture Elements Considered

- Traffic and entry: DNS, CDN, WAF, load balancer, NGINX/reverse proxy and API Gateway.
- Application services: rider, driver, booking, matching, trip, payment and notification services.
- Communication: service discovery/service mesh and asynchronous event processing using Kafka concepts.
- Real-time and location: Redis Geo concepts and WebSocket-based live updates.
- Data: PostgreSQL, domain data separation, replicas and data-access patterns.
- Operations: Docker/Kubernetes deployment concepts, monitoring, dashboards, alerts, resilience and recovery.

### Deliverables

- Five-phase project documentation and supporting README material.
- Architecture explanations, API/workflow descriptions and capacity-estimation material.
- Editable Draw.io end-to-end architecture diagram.
- PowerPoint architecture presentations and interactive HTML architecture-explorer files.
- Ride request, driver matching/acceptance, live trip, payment, notification and trip-history workflows.

**Status:** System-design documentation and architecture artefacts were prepared as learning deliverables; this should not be represented as a production ride-booking application.

## 6. Azure DevOps Pipeline Review and Audit

- Reviewed Azure DevOps projects: `azure-web-app`, `DevOps-Capstone` and `Testdemo`.
- Recorded an inventory of 35 pipeline definitions and 70 trigger records, consisting of CI and PR trigger records.
- Reviewed repository-to-pipeline relationships, YAML source structure and trigger configuration.
- Reviewed pipeline enabled/disabled status, including a manually disabled Demo-App pipeline.
- Checked queue permission behaviour for selected target pipelines and identities; recorded audit evidence showed 20 out of 20 tested Deny checks passing.
- Prepared pipeline configuration inventory, purpose inventory, duplicate-comparison material and YAML source-review notes.
- Reviewed a Docker/ACR/App Service delivery pipeline, including deployment health validation and conditional rollback concepts.

**Audit scope:** The recorded inventory contained 33 repository references to Azure-Devops-Training and 2 to Demo-App. The permission result reflects the specific identities, pipelines and configuration tested during the review; it is not a guarantee of future access settings.

## 7. GitHub Repository and Documentation Management

**Repository:** `mittapallikishore/Azure-Devops-Training`  
**Branch:** `test/pipeline-failure`

- Maintained topic-wise and day-wise Markdown training documentation.
- Updated README files, folder structures, architecture explanations and supporting materials.
- Included commands, configuration examples, validation steps, troubleshooting notes and outcomes in technical write-ups.
- Performed Git add/commit, branch management, merge, rebase, pull and push workflows.
- Reviewed Git status, staged changes, whitespace checks and remote synchronization.
- Maintained pipeline inventory and audit evidence in CSV and text formats.

### Recorded Repository Milestones

| Commit / milestone | Description |
|---|---|
| `b72a6da` | Database indexing training documentation. |
| `e80191c` | Merge remote training branch updates. |
| `bf2c5da` | SSE and WebSockets training documentation. |
| `69233bc` | Uber real-time ride-booking system design documentation. |
| `f7b8260` | Phase 3 system-design documentation. |

Some pipeline inventory files were recorded as untracked at the last known local status check. Their final commit/push status should be verified before reporting all audit files as uploaded.

## 8. DevOps Technical Feasibility Review

A consolidated technical feasibility feedback document was prepared to review project requirements from a DevOps perspective and identify the technical inputs needed before implementation.

- Infrastructure, hosting and cloud-platform requirements.
- Environment strategy and application deployment approach.
- CI/CD pipeline requirements and release process.
- Containerization and orchestration considerations.
- Database and infrastructure dependencies.
- Security, identity, access control and secrets management.
- Monitoring, logging, alerting and operational support.
- Scalability, availability, backup and recovery considerations.
- Technical risks, assumptions, dependencies and open questions.
- Clarification questions for TL and manager discussion.

**Status:** The feedback document and discussion questions were prepared for stakeholder review. Final project approval or implementation decisions are not assumed.

## 9. Professional Communication and Coordination

- Prepared concise technical progress updates and learning summaries for TL/manager review.
- Prepared project feasibility submission communication and invited feedback or corrections.
- Prepared formal workplace communication relating to work arrangements and acknowledgement of instructions.
- Prepared HR/manager communication about pending company equipment, salary processing, PF account activation and email access issues.
- Prepared formal leave-request communication.
- Prepared project clarification questions to support discussion of technical expectations and dependencies.

## 10. Skills and Knowledge Strengthened

| Area | Strengthened knowledge |
|---|---|
| Git and version control | Branching, merging, rebasing, commits, repository hygiene and documentation history. |
| Azure DevOps and CI/CD | Pipeline structure, YAML, triggers, permissions, audit evidence and delivery stages. |
| Containers and cloud | Docker, ACR, Kubernetes/AKS and Azure infrastructure concepts. |
| Networking and architecture | BLE communication, CDN, reverse proxy, load balancing, API Gateway and service-to-service communication. |
| Database and data integrity | Indexing, B-Tree concepts, transaction records, duplicate prevention and synchronization. |
| Real-time systems | SSE, WebSockets, BLE discovery and local data exchange. |
| Operations and security | Monitoring, logs, metrics, traces, alerts, authentication, authorization and recovery. |
| System design | Requirements, capacity estimation, HLD, LLD, microservices and end-to-end workflows. |
| Technical communication | Structured documentation, feasibility feedback and stakeholder updates. |

## 11. Overall Outcomes and Follow-up

- Expanded DevOps knowledge across source control, CI/CD, cloud infrastructure, containers and operations.
- Prepared architecture learning documentation for database indexing, CDN, reverse proxy, service mesh, SSE, WebSockets and observability.
- Analysed the BLE Wallet project end to end, including offline BLE payment flow, transaction validation, security requirements, synchronization, failure scenarios and DevOps responsibilities.
- Prepared a five-phase Uber-style real-time ride-booking system-design learning project and supporting diagrams/presentations.
- Performed an Azure DevOps pipeline inventory and access/configuration review across three projects.
- Prepared a DevOps technical feasibility feedback document and clarification questions.
- Verify and commit any remaining approved pipeline inventory files and confirm remote repository synchronization.
- Confirm the final completion status of any learning track that remained in progress at the last review.
- Incorporate TL/manager feedback into the feasibility document and related project notes.

## 12. Conclusion

The monthly work strengthened practical DevOps understanding and connected infrastructure, delivery pipelines and application architecture with real-world operational requirements. Important outcomes included detailed architecture learning, BLE Wallet project analysis, the Uber system-design capstone, Azure DevOps pipeline review, GitHub documentation maintenance and a DevOps technical feasibility assessment. The work also reinforced the importance of secure transaction handling, reliable synchronization, monitoring, documentation and clear stakeholder communication.
