# Project Scope and Goals

## Project Overview

**Background:**
Organizations rely heavily on APIs for critical business operations, yet many lack comprehensive monitoring solutions to ensure API reliability across different regions and network conditions. Existing commercial solutions like Datadog Synthetics provide excellent functionality but come with significant licensing costs and vendor lock-in concerns.

**Problem Statement:**
- High costs of commercial synthetic testing solutions limit adoption
- Lack of control over testing infrastructure and data sovereignty
- Limited flexibility to customize testing scenarios for specific organizational needs
- Absence of open-source alternatives that provide enterprise-grade distributed testing capabilities

**Project Purpose:**
Build an open-source alternative to Datadog Synthetics that enables organizations to create, schedule, and execute end-to-end API tests from multiple regions while maintaining full control over their testing infrastructure and data.

## Objectives and Goals

**Primary Goal(s):**
- Deliver a production-ready open-source synthetic API testing platform
- Achieve feature parity with core Datadog Synthetics capabilities (test creation, scheduling, multi-region execution)
- Provide enterprise-grade security with SSO integration and domain restrictions

**Secondary Goal(s):**
- Build an active open-source community around the project
- Create comprehensive documentation and getting-started guides
- Develop integrations with popular alerting and monitoring systems

**Success Criteria:**
- Platform can execute 1000+ concurrent API tests across multiple regions
- Sub-5 second test result reporting from execution to UI display
- 99.9% test runner uptime and reliability

## Scope

**In Scope:**
- Control server with web UI for test management (scenes and frames)
- Distributed test runner architecture with Redis job queue
- Database layer for test definitions, schedules, and results storage
- Cron-based test scheduling system
- HTTP API testing capabilities (GET, POST, PUT, DELETE, etc.)
- Multi-region test execution and result aggregation
- Results dashboard
- Containerized deployment support
- Basic alerting on test failures
- Documentation and deployment guides

## Deliverables

- **Control Server Application** - Complete back-end service with REST APIs
- **Web Dashboard UI** - React frontend for test management and results visualization
- **Test Runner Service** - Distributed worker nodes for test execution
- **Database Schema** - MongoDB schema for all data persistence
- **Container Images** - Docker images for all components published to container registry
- **Deployment Documentation** - Helm charts, k8s manifests, dockerfiles, and deployment guides
- **API Documentation** - OpenAPI/Swagger specifications for all endpoints
- **User Guide** - Comprehensive documentation for setting up and using the platform
- **Developer Guide** - Contributing guidelines, architecture overview, and local development setup
- **Security Documentation** - User setup guide and security best practices

## Risks and Assumptions

**Assumptions:**
- Organizations have container orchestration capabilities (Kubernetes/Docker)
- Users have basic knowledge of API testing concepts
- OAuth providers (Google, Okta, etc.) integration requirements remain stable
- Redis and MongoDB are acceptable infrastructure dependencies
- HTTP-based API testing covers a majority of initial use cases

**Risks / Potential Blockers:**
- **Performance Risk:** Test execution latency may exceed acceptable thresholds under load
  - *Mitigation:* Early performance testing and optimization sprints
- **Security Risk:** OAuth implementation vulnerabilities could expose unauthorized access
  - *Mitigation:* Security review with infosec team and third-party security audit
- **Adoption Risk:** Complex deployment process may hinder user adoption
  - *Mitigation:* Invest heavily in deployment automation and documentation
- **Resource Risk:** Limited development resources may impact timeline
  - *Mitigation:* Prioritize MVP features and consider community contributions
- **Competition Risk:** Commercial vendors may release similar open-source offerings
  - *Mitigation:* Focus on unique value propositions and community building

## References

- [[Datadog Synthetics Documentation](https://docs.datadoghq.com/synthetics/)](https://docs.datadoghq.com/synthetics/) - Feature reference
- [[OAuth 2.0 Security Best Practices](https://tools.ietf.org/html/draft-ietf-oauth-security-topics)](https://tools.ietf.org/html/draft-ietf-oauth-security-topics) - Security implementation guide
- [[Redis Queue Patterns](https://redis.io/topics/streams-intro)](https://redis.io/topics/streams-intro) - Job queue architecture patterns
- [[Container Security Best Practices](https://kubernetes.io/docs/concepts/security/)](https://kubernetes.io/docs/concepts/security/) - Deployment security guidelines

# System Architecture

## System Overview

```mermaid
graph TB
    subgraph "Control Plane"
        UI[Web Dashboard]
        CS[Control Server<br/>Node.js/Go]
    end
    
    subgraph "Region 1"
        TR1[Test Runner]
        TR2[Test Runner]
    end
    
    subgraph "Region 2"
        TR3[Test Runner]
    end
    
    subgraph "Region N"
        TRN[Test Runner...]
    end
    

    DB[(MongoDB)]
    RQ[(Redis Queue)]
    APIs[Target APIs]
    
    UI --> CS
    CS --> DB
    CS --> RQ
    
    RQ --> TR1
    RQ --> TR2  
    RQ --> TR3
    RQ --> TRN
    
    TR1 --> APIs
    TR2 --> APIs
    TR3 --> APIs
    TRN --> APIs
    
    TR1 --> CS
    TR2 --> CS
    TR3 --> CS
    TRN --> CS
```

## Key Design Choices

**MongoDB over PostgreSQL**
- No schema migrations required during deployments
- Flexible document structure for evolving test definitions
- Natural fit for JSON HTTP request/response storage

**Redis Job Queue**  
- Enables horizontal scaling of test runners
- Jobs contain complete test data (runners don't need DB access)
- Built-in persistence and retry mechanisms

**Distributed Test Runners**
- Regional redundancy - tests continue if one region fails
- Network diversity - catch region-specific connectivity issues  
- Performance validation from multiple geographic locations

**Centralized Control Server**
- Single deployment per organization
- OAuth SSO with domain restrictions
- Cron-based scheduling pushes jobs to shared queue

**Stateless Architecture**
- Test runners are stateless workers that can scale horizontally
- All state stored in MongoDB and Redis for high availability
- Simplifies deployment and reduces operational complexity

# Tech Stack

## Core Components
- **Control Server**: Express.js + React
- **Test Runner**: Go
- **Database**: MongoDB
- **Queue**: Redis
- **Deployment**: Docker + Kubernetes

## Libraries & Tools
- **Node.js**: Express, ioredis, MongoDB driver, JWT
- **React**: Standard CRA/Vite setup
- **Go**: net/http, go-redis, MongoDB driver
- **Infrastructure**: Helm charts, Docker Compose

# User Flow & Data Flow Diagrams

## User Flow - Test Creation & Management

```mermaid
flowchart TD
    Start([User accesses platform]) --> Auth{Authenticated?}
    Auth -->|No| OAuth[OAuth Login]
    OAuth --> Domain{Domain allowed?}
    Domain -->|No| Denied[Access Denied]
    Domain -->|Yes| Dashboard[Dashboard]
    Auth -->|Yes| Dashboard
    
    Dashboard --> CreateTest[Create New Scene]
    CreateTest --> AddFrames[Add Test Frames]
    AddFrames --> Configure[Configure HTTP requests]
    Configure --> SetSchedule[Set Cron Schedule]
    SetSchedule --> Save[Save Scene]
    Save --> Enable[Enable Scene]
    
    Dashboard --> ViewResults[View Test Results]
    ViewResults --> FilterRegion[Filter by Region]
    ViewResults --> ViewDetails[View Detailed Results]
    
    Dashboard --> ManageTests[Manage Existing Tests]
    ManageTests --> EditTest[Edit Scene/Frames]
    ManageTests --> DisableTest[Disable Scene]
    ManageTests --> DeleteTest[Delete Scene]
```

## Data Flow - Test Execution

```mermaid
sequenceDiagram
    participant Scheduler as Cron Scheduler
    participant CS as Control Server
    participant DB as MongoDB
    participant Redis as Redis Queue
    participant TR as Test Runner
    participant API as Target API
    participant UI as Dashboard

    Note over Scheduler: Every minute
    Scheduler->>CS: Check due scenes
    CS->>DB: Query scheduled scenes
    DB-->>CS: Return due scenes
    
    CS->>DB: Fetch scene + frames data
    DB-->>CS: Complete test definitions
    CS->>Redis: Enqueue job with full data
    
    TR->>Redis: Poll for jobs
    Redis-->>TR: Job with test data
    
    loop Each frame in scene
        TR->>API: HTTP Request
        API-->>TR: HTTP Response
        TR->>TR: Validate response
    end
    
    TR->>CS: POST /api/v1/results
    CS->>DB: Store results
    CS->>UI: WebSocket update
    UI-->>UI: Refresh dashboard
```

## Data Flow - Authentication

```mermaid
sequenceDiagram
    participant User as User Browser
    participant React as React App
    participant Express as Express Server
    participant OAuth as OAuth Provider
    participant DB as MongoDB

    User->>React: Access dashboard
    React->>Express: GET /api/auth/me
    Express-->>React: 401 Unauthorized
    
    React->>Express: GET /auth/oauth
    Express-->>React: Redirect to OAuth
    React->>OAuth: OAuth authorization
    OAuth-->>React: Callback with code
    
    React->>Express: GET /auth/callback?code=xxx
    Express->>OAuth: Exchange code for token
    OAuth-->>Express: User profile + access token
    
    Express->>Express: Validate domain restrictions
    Express->>DB: Store/update user session
    Express-->>React: JWT token + user info
    
    React->>React: Store JWT in memory
    React->>Express: API calls with Bearer token
```

## User Flow - Test Results Monitoring

```mermaid
flowchart TD
    Monitor([User monitors tests]) --> Dashboard[View Dashboard]
    Dashboard --> Live{Real-time updates?}
    Live -->|Yes| WebSocket[WebSocket connection]
    Live -->|No| Refresh[Manual refresh]
    
    Dashboard --> Filter[Filter by Scene/Region]
    Filter --> Results[View Results List]
    Results --> Details[Click for Details]
    Details --> HTTP[View HTTP Request/Response]
    Details --> Timeline[View Execution Timeline]
    Details --> Errors[View Error Details]
    
    Results --> Failed{Test failed?}
    Failed -->|Yes| Investigate[Investigate Failure]
    Failed -->|No| Continue[Continue Monitoring]
    
    Investigate --> Rerun[Manual Re-run]
    Investigate --> EditTest[Edit Test Configuration]
    Investigate --> Alert[Set up Alerts]
```

# Data Models

## Scene
- _id: ObjectId
- name: String
- description: String
- cronSchedule: String
- enabled: Boolean
- variables: Object (key-value pairs)
- createdAt: Date
- updatedAt: Date

## Frame
- _id: ObjectId
- sceneId: ObjectId
- name: String
- order: Number
- enabled: Boolean
- retries: Number
- request: Object
  - method: String
  - url: String
  - headers: Object
  - body: Object
  - timeout: Number
- extractVariables: Array
  - name: String
  - source: String
  - jsonPath: String
  - required: Boolean
- assertions: Array
  - type: String
  - operator: String
  - expected: Mixed
  - path: String

## Scene Result
- _id: ObjectId
- sceneId: ObjectId
- runId: String
- executedAt: Date
- duration: Number
- region: String
- runnerId: String
- status: String
- totalFrames: Number
- failedFrames: Number
- collectedVariables: Object

## Frame Result
- _id: ObjectId
- sceneId: ObjectId
- frameId: ObjectId
- sceneResultId: ObjectId
- runId: String
- executedAt: Date
- duration: Number
- status: String
- region: String
- runnerId: String
- response: Object
  - statusCode: Number
  - headers: Object
  - body: Mixed
  - responseTime: Number
- extractedVariables: Object
- assertionResults: Array
  - type: String
  - expected: Mixed
  - actual: Mixed
  - passed: Boolean
- error: Object
  - type: String
  - message: String

## User
- _id: ObjectId
- email: String (unique)
- name: String
- role: String ("admin", "user")
- status: String ("invited", "active", "disabled")
- invitedBy: ObjectId
- invitedAt: Date
- lastLoginAt: Date
- createdAt: Date

## Job (Redis Queue)
- jobId: String
- sceneId: String
- runId: String
- scene: Object (complete Scene document)
- frames: Array (complete Frame documents)

# Control Server Enpoints

## Routes
```

// Authentication
POST   /api/v1/auth/oauth        # Initiate OAuth flow
GET    /api/v1/auth/callback     # OAuth callback
POST   /api/v1/auth/logout       # Logout
GET    /api/v1/auth/me           # Current user info

// User Management (Admin)
GET    /api/v1/users             # List all users
POST   /api/v1/users/invite      # Invite new user
PUT    /api/v1/users/:id/role    # Change user role  
PUT    /api/v1/users/:id/status  # Enable/disable user
DELETE /api/v1/users/:id         # Delete user

// Runner Management & Heartbeat
POST   /api/v1/runners/register  # Register a new test runner (admin)
GET    /api/v1/runners           # Get all test runners (admin)
POST   /api/vi/runners/heartbeat # Send test runner heartbeat (HMAC Auth)

// Scene
GET    /api/v1/scenes            # List all scenes
POST   /api/v1/scenes            # Create new scene
GET    /api/v1/scenes/:id        # Get scene details
PUT    /api/v1/scenes/:id        # Update scene
DELETE /api/v1/scenes/:id        # Delete scene
POST   /api/v1/scenes/:id/execute # Trigger manual execution

// Frame
GET    /api/v1/scenes/:id/frames # List frames for scene
POST   /api/v1/scenes/:id/frames # Add frame to scene
GET    /api/v1/frames/:id        # Get frame details
PUT    /api/v1/frames/:id        # Update frame
DELETE /api/v1/frames/:id        # Delete frame
POST   /api/v1/frames/:id/execute # Trigger manual execution of frame

// Results
GET    /api/v1/scenes/:id/results # Get results for scene
GET    /api/v1/results/:runId     # Get all results for specific run
GET    /api/v1/frames/:id/results # Get results for specific frame
POST   /api/v1/results            # Submit test results (test runners)

// Health
GET    /health                   # Health check endpoint
GET    /api/v1/status            # System status and metrics

// Swagger Docs
GET    /api/v1/docs              # API docs

```
