# Complete System Design Roadmap

Every topic and question from the System Design courses on **AlgorithmXlr8**, laid out as tree hierarchies.

1. [HLD (High Level Design)](#1-hld-high-level-design) · 35 sections · 329 topics
2. [LLD (Low Level Design)](#2-lld-low-level-design) · 16 sections · 143 topics
3. [HLD Problems](#3-hld-problems) · 12 categories · 55 problems
4. [LLD Problems](#4-lld-problems) · 8 categories · 35 problems
5. [Frontend System Design](#5-frontend-system-design) · 14 modules · 258 topics
6. [API Design](#6-api-design) · 14 modules · 96 topics
7. [Database Design](#7-database-design) · 15 modules · 81 topics
8. [System Design Patterns](#8-system-design-patterns) · 1 group · 20 patterns
9. [System Design Scenarios: HLD](#9-system-design-scenarios-hld) · 7 categories · 103 questions
10. [System Design Scenarios: LLD](#10-system-design-scenarios-lld) · 9 categories · 101 questions

## 1. HLD (High Level Design)

```text
HLD
├── 1. Introduction to System Design
│   ├── What is System Design?
│   ├── HLD vs LLD vs Machine Coding
│   ├── How System Design is evaluated in interviews
│   ├── Functional vs Non-Functional Requirements
│   ├── What Happens When You Type a URL
│   ├── Building Blocks of System Design
│   ├── Scaling from Zero to a Million Users
│   ├── Reading and Drawing Architecture Diagrams
│   ├── Key System Design Terminology
│   ├── Latency Numbers Every Engineer Should Know
│   ├── Read Heavy vs Write Heavy Systems
│   ├── Data Intensive vs Compute Intensive Systems
│   └── Design Docs and Design Reviews
├── 2. Core System Design Concepts
│   ├── Scalability
│   ├── Availability
│   ├── Reliability
│   ├── Single Point of Failure (SPOF)
│   ├── Latency vs Throughput vs Bandwidth
│   ├── Consistent Hashing
│   ├── CAP Theorem
│   ├── Consistency Models
│   ├── Back-of-the-Envelope Estimation
│   ├── Resilience
│   ├── Maintainability
│   └── Autoscaling
├── 3. Networking Fundamentals
│   ├── OSI Model
│   ├── IP Addressing
│   ├── TCP vs UDP
│   ├── HTTP vs HTTPS
│   ├── Domain Name System (DNS)
│   ├── TLS Handshake Overview
│   ├── Checksums
│   ├── Proxy vs Reverse Proxy
│   ├── NAT and Firewalls
│   ├── HTTP/1.1 vs HTTP/2 vs HTTP/3
│   ├── Keep-Alive Connections
│   ├── HTTP Headers and Security Headers
│   └── CORS
├── 4. API Design
│   ├── What is an API?
│   ├── Data Formats (JSON, Protobuf, Avro)
│   ├── API Architectural Styles
│   ├── REST API Design
│   ├── GraphQL Deep Dive
│   ├── gRPC Deep Dive
│   ├── API Versioning Strategies
│   ├── Idempotency
│   ├── Pagination and Filtering
│   ├── Routing
│   ├── Serialization and Deserialization
│   ├── Request Validation and Transformation
│   ├── CRUD API Design Deep Dive
│   ├── OpenAPI and API Documentation Standards
│   ├── API Composition
│   └── Service Contracts
├── 5. Database Fundamentals
│   ├── Database Types
│   ├── SQL vs NoSQL
│   ├── ACID Transactions
│   ├── Database Internals
│   ├── How Databases Guarantee Durability
│   ├── Elasticsearch and Search Systems
│   ├── Database Schema Design
│   ├── Normalization
│   ├── Keys and Constraints
│   ├── MVCC
│   ├── Optimistic vs Pessimistic Locking
│   └── Database Migrations
├── 6. Caching
│   ├── Caching Fundamentals
│   ├── What is Caching?
│   ├── Read-Through vs Write-Through Cache
│   ├── Cache Eviction Policies
│   ├── Distributed Caching
│   ├── Content Delivery Network (CDN)
│   ├── Distributed Cache Architecture
│   ├── Cache Invalidation
│   ├── Cache Stampede
│   ├── Cache Warming
│   ├── Cache Consistency
│   ├── Negative Caching
│   ├── Hot Keys
│   ├── Multi-Level Caching
│   ├── Browser Caching
│   ├── HTTP Cache-Control
│   └── Request Coalescing
├── 7. Load Balancing
│   ├── What are Load Balancers?
│   ├── Load Balancing Algorithms
│   ├── DNS Load Balancing
│   ├── Anycast Routing
│   ├── Global vs Regional Load Balancers
│   ├── Hardware vs Software Load Balancers
│   ├── Rendezvous Hashing
│   ├── Health Checks (Active vs Passive)
│   ├── Sticky Sessions
│   ├── Load Balancer Failover
│   └── Load Shedding
├── 8. Database Read Scaling
│   ├── Indexing
│   ├── Query Optimization
│   ├── Read Replicas
│   ├── Denormalization
│   ├── Materialized Views
│   ├── Connection Pooling
│   └── N+1 Query Problem
├── 9. Database Write Scaling
│   ├── Vertical Partitioning
│   ├── Sharding
│   ├── Sharding vs Partitioning
│   ├── Data Compression
│   ├── Multi-Region Databases
│   ├── Hot Partitions
│   └── Cross-Shard Queries and Transactions
├── 10. Communication Patterns
│   ├── Synchronous Communication
│   ├── Asynchronous Communication
│   ├── Real-Time Communication
│   ├── Long Polling
│   ├── WebSockets
│   ├── Server-Sent Events (SSE)
│   ├── Webhooks
│   ├── WebRTC
│   ├── Message Queues
│   ├── Publish-Subscribe
│   ├── Dead Letter Queues
│   ├── Change Data Capture (CDC)
│   ├── Message Delivery Semantics
│   ├── Backpressure Handling
│   └── Transactional Emails and Notifications
├── 11. API Security
│   ├── Authentication vs Authorization
│   ├── Session vs Token Based Authentication
│   ├── JWT
│   ├── OAuth / OAuth2
│   ├── Single Sign-On (SSO)
│   ├── OpenID Connect
│   ├── API Keys
│   ├── Multi-Factor Authentication (MFA)
│   └── Service-to-Service Authentication
├── 12. Architectural Patterns
│   ├── Client-Server Architecture
│   ├── Monolithic Architecture
│   ├── Microservices Architecture
│   ├── Layered Architecture
│   ├── Serverless Architecture
│   ├── Event-Driven Architecture
│   ├── CQRS
│   ├── Event Sourcing
│   ├── Peer-to-Peer (P2P) Architecture
│   ├── Hexagonal Architecture
│   ├── The Twelve-Factor App
│   ├── Modular Monolith
│   ├── Space-Based Architecture
│   ├── Pipe-and-Filter Architecture
│   ├── Master-Worker Architecture
│   ├── Cell-Based Architecture
│   ├── Plugin Architecture
│   └── Edge Computing
├── 13. System Design Tradeoffs
│   ├── Vertical vs Horizontal Scaling
│   ├── Concurrency vs Parallelism
│   ├── Long Polling vs WebSockets
│   ├── Stateful vs Stateless Architecture
│   ├── Strong vs Eventual Consistency
│   ├── Push vs Pull Architecture
│   ├── Cost vs Performance Tradeoffs
│   └── Latency vs Consistency Tradeoffs
├── 14. Storage Systems
│   ├── Object Storage
│   ├── File Storage
│   ├── Block Storage
│   ├── Distributed File Systems
│   ├── Data Durability and Replication
│   ├── Data Archiving
│   ├── Content-Addressable Storage
│   ├── Metadata Storage
│   ├── Erasure Coding
│   ├── Data Deduplication
│   ├── Storage Tiering (Hot vs Cold)
│   ├── Data Retention and Lifecycle Policies
│   └── Immutable Storage
├── 15. Messaging Systems
│   ├── Kafka for System Design
│   ├── RabbitMQ vs SQS vs SNS vs Pulsar
│   ├── Message Acknowledgments
│   ├── Message Ordering
│   ├── Message Retention
│   ├── Delayed Messages
│   ├── Message Batching
│   ├── Transactional Outbox Pattern
│   ├── Inbox Pattern
│   ├── Schema Registry and Schema Evolution
│   ├── Fan-Out and Fan-In
│   ├── Scatter-Gather and Aggregator
│   ├── Routing Slip
│   ├── Claim Check Pattern
│   └── Command Message and Message Envelope
├── 16. Microservices Patterns
│   ├── Service Discovery
│   ├── API Gateway Pattern
│   ├── Backend for Frontend (BFF)
│   ├── Sidecar Pattern
│   ├── Circuit Breaker Pattern
│   ├── Bulkhead Pattern
│   ├── Strangler Fig Pattern
│   ├── Service Mesh
│   ├── Distributed Configuration
│   ├── Configuration Management
│   ├── Service Decomposition
│   ├── Database per Service
│   ├── Ambassador Pattern
│   ├── Graceful Degradation
│   └── Microservices Testing
├── 17. API Infrastructure
│   ├── API Gateways
│   ├── Rate Limiting
│   ├── Throttling vs Rate Limiting
│   └── Request Hedging
├── 18. Rate Limiting and Traffic Management
│   ├── API Quotas and Usage-Based Limits
│   ├── Burst Traffic Handling
│   ├── Concurrency Limits
│   ├── Fair Queuing and Priority Queues
│   ├── Admission Control
│   ├── Traffic Shaping
│   └── Distributed Counters
├── 19. Distributed Systems Fundamentals
│   ├── What is a Distributed System?
│   ├── Distributed State
│   └── Anti-Entropy, Read Repair and Hinted Handoff
├── 20. Failure Handling
│   ├── Heartbeats
│   ├── Handling Failures in Distributed Systems
│   ├── Failure Detection Mechanisms
│   └── Graceful Shutdown
├── 21. High Availability and Disaster Recovery
│   ├── Active-Active vs Active-Passive
│   ├── Hot, Warm and Cold Standby
│   ├── Failover Strategies
│   ├── Disaster Recovery
│   ├── RTO and RPO
│   ├── Backup and Point-in-Time Recovery
│   ├── Chaos Engineering and Fault Injection
│   └── Multi-AZ Deployment
├── 22. Distributed Transactions
│   ├── Two-Phase Commit (2PC)
│   ├── Three-Phase Commit (3PC)
│   ├── SAGA Pattern
│   └── ACID vs BASE
├── 23. Coordination and Consensus
│   ├── Consensus Algorithms Overview
│   ├── Leader Election
│   ├── Gossip Protocol
│   ├── Distributed Locking
│   ├── Byzantine Fault Tolerance
│   └── Split-Brain Problem
├── 24. Time and Ordering
│   ├── Clock Skew
│   └── Vector Clocks
├── 25. Indexing and Storage Engines
│   ├── Bloom Filters
│   ├── B-Trees and B+ Trees
│   ├── LSM Trees
│   └── Write-Ahead Logging (WAL)
├── 26. Data Structures for Scale
│   ├── Geohash
│   ├── Quad Trees
│   ├── R-Trees
│   ├── Skip Lists
│   ├── Merkle Trees
│   ├── HyperLogLog
│   └── Count-Min Sketch
├── 27. Observability
│   ├── Three Pillars of Observability
│   ├── Logging Best Practices
│   ├── Log Aggregation
│   ├── Correlation IDs
│   ├── Metrics and Instrumentation
│   ├── Alerting and Monitoring
│   ├── Dashboards and Runbooks
│   ├── Distributed Tracing
│   ├── SLOs, SLIs, SLAs
│   ├── Golden Signals, RED and USE Methods
│   ├── Latency Percentiles and Tail Latency
│   └── Synthetic vs Real User Monitoring
├── 28. Real-Time Systems
│   ├── Presence, Online Status and Typing Indicators
│   ├── Chat Message Storage
│   ├── Offline Message Delivery
│   ├── Connection Management
│   ├── Real-Time Leaderboards
│   ├── Real-Time Collaboration
│   ├── Operational Transformation
│   └── CRDTs (Conflict-Free Replicated Data Types)
├── 29. Search Systems
│   ├── Text Analysis (Tokenization, Stemming, Stop Words)
│   ├── Relevance Scoring (TF-IDF, BM25)
│   ├── Fuzzy Search
│   ├── Autocomplete and Typeahead
│   └── Faceted Search
├── 30. Content Delivery and Media
│   ├── Signed URLs and Signed Cookies
│   ├── Image Optimization
│   └── Video Streaming (Adaptive Bitrate, HLS, DASH)
├── 31. Big Data Processing
│   ├── Batch vs Stream Processing
│   ├── MapReduce
│   ├── ETL Pipelines
│   ├── Data Lakes
│   ├── Data Warehousing
│   ├── Data Lakehouse
│   ├── Lambda Architecture
│   ├── Kappa Architecture
│   ├── Streaming Engines
│   ├── Exactly-Once Processing Semantics
│   ├── OLTP vs OLAP
│   ├── Windowing and Aggregation
│   ├── Data Lineage and Data Quality
│   ├── Event Analytics
│   └── Reservoir Sampling
├── 32. Advanced Security
│   ├── SSL/TLS Deep Dive
│   ├── RBAC
│   ├── Secrets Management
│   ├── SAML
│   ├── Encryption at Rest and in Transit
│   ├── Zero Trust Architecture
│   ├── Principle of Least Privilege
│   ├── Token Rotation and Revocation
│   ├── Common Web Attacks (SQL Injection, XSS, CSRF, SSRF)
│   ├── DDoS Protection and WAF
│   ├── Audit Logging
│   ├── Data Masking and PII Protection
│   └── Threat Modeling
├── 33. Domain-Driven Design
│   ├── What is Domain-Driven Design?
│   ├── Bounded Contexts
│   ├── Aggregates
│   ├── Domain Events
│   └── Anti-Corruption Layer
├── 34. Multi-Tenancy
│   ├── Single-Tenant vs Multi-Tenant
│   ├── Tenancy Data Models
│   ├── Tenant Identification and Context
│   ├── Tenant Isolation
│   ├── Noisy Neighbor Problem
│   ├── Tenant Quotas and Rate Limits
│   ├── Tenant Configuration and Encryption
│   ├── Tenant-Aware Caching and Sharding
│   ├── Tenant Provisioning and Migration
│   ├── Tenant Data Export and Deletion
│   └── Tenant-Level Monitoring
└── 35. System Design Interview Preparation
    ├── How to approach HLD interviews
    ├── Requirement Clarification and Assumptions
    ├── Capacity Estimation
    ├── Bottleneck Identification
    ├── Tradeoff Justification
    ├── Common System Design Mistakes
    └── End-to-End Case Studies
```

## 2. LLD (Low Level Design)

```text
LLD
├── 1. LLD Introduction
│   ├── What is Low Level Design (LLD)?
│   ├── LLD vs HLD
│   ├── LLD vs Machine Coding Round
│   ├── Types of LLD Interviews
│   ├── How LLD is evaluated in interviews
│   ├── Functional Design vs Object-Oriented Design
│   └── When NOT to use OOP
├── 2. OOP Fundamentals
│   ├── Classes
│   ├── Objects
│   ├── Access Modifiers
│   ├── Encapsulation
│   ├── Abstraction
│   ├── Inheritance
│   ├── Polymorphism
│   ├── Interfaces
│   ├── Abstract Classes
│   ├── Enums
│   ├── Constructors and Destructors
│   ├── Static Members
│   ├── Final Keyword
│   ├── Object Lifecycle
│   ├── Immutability
│   ├── Value Objects vs Entities
│   ├── DTOs (Data Transfer Objects)
│   ├── Domain Models
│   └── Anemic vs Rich Domain Model
├── 3. Class Relationships
│   ├── Association
│   ├── Aggregation
│   ├── Composition
│   ├── Dependency
│   ├── Realization
│   └── Inheritance vs Composition (when to use what)
├── 4. Design Principles
│   ├── DRY (Don’t Repeat Yourself)
│   ├── KISS (Keep It Simple, Stupid)
│   ├── YAGNI (You Aren’t Gonna Need It)
│   ├── Separation of Concerns
│   ├── Law of Demeter
│   ├── Coupling and Cohesion
│   ├── Composing Objects Principle
│   ├── Principle of Least Astonishment
│   ├── Fail Fast Principle
│   └── Convention over Configuration
├── 5. SOLID Principles
│   ├── Single Responsibility Principle (SRP)
│   ├── Open/Closed Principle (OCP)
│   ├── Liskov Substitution Principle (LSP)
│   ├── Interface Segregation Principle (ISP)
│   ├── Dependency Inversion Principle (DIP)
│   ├── SOLID Violations (with real examples)
│   ├── Refactoring to SOLID
│   ├── Tradeoffs of SOLID
│   └── Overengineering vs Good Design
├── 6. UML Diagrams
│   ├── UML Overview
│   ├── Class Diagram
│   ├── Use Case Diagram
│   ├── Sequence Diagram
│   ├── Activity Diagram
│   ├── Object Diagram
│   ├── State Diagram
│   ├── Component Diagram
│   └── UML for Interviews (time-bound usage)
├── 7. Design Patterns Introduction
│   ├── What are Design Patterns?
│   ├── Why Design Patterns?
│   ├── When NOT to use Design Patterns
│   ├── Anti-Patterns
│   └── Pattern Selection Guidelines
├── 8. Creational Design Patterns
│   ├── Singleton
│   ├── Thread-safe Singleton
│   ├── Factory Method
│   ├── Abstract Factory
│   ├── Builder
│   ├── Prototype
│   └── Object Pool
├── 9. Structural Design Patterns
│   ├── Adapter
│   ├── Bridge
│   ├── Composite
│   ├── Decorator
│   ├── Facade
│   ├── Flyweight
│   └── Proxy
├── 10. Behavioral Design Patterns
│   ├── Strategy
│   ├── Observer
│   ├── Command
│   ├── Chain of Responsibility
│   ├── State
│   ├── Template Method
│   ├── Iterator
│   ├── Mediator
│   ├── Visitor
│   └── Memento
├── 11. Architectural & Practical Patterns (LLD Scope)
│   ├── MVC Pattern
│   ├── MVVM Pattern
│   ├── Repository Pattern
│   ├── Specification Pattern
│   ├── Layered Architecture
│   ├── Middlewares
│   ├── Request Context and Context Propagation
│   ├── Controllers, Handlers and Services
│   ├── Business Logic Layer (BLL)
│   └── Unit of Work
├── 12. Concurrency & Thread Safety (LLD Level)
│   ├── Concurrency vs Parallelism
│   ├── Thread Safety
│   ├── Synchronization
│   ├── Locks vs Semaphores
│   ├── Deadlock, Livelock, Starvation
│   ├── Immutable Objects in Concurrency
│   ├── Producer Consumer Problem
│   ├── Thread-safe Singleton
│   ├── Concurrent Collections
│   ├── Rate Limiter (Token Bucket / Leaky Bucket)
│   ├── Processes vs Threads
│   ├── Thread Pools and Executors
│   ├── Read-Write Locks
│   ├── Atomic Operations and CAS
│   └── Memory Visibility
├── 13. Error Handling & Reliability
│   ├── Exception Handling Design
│   ├── Checked vs Unchecked Exceptions
│   ├── Retry Mechanisms
│   ├── Idempotency
│   ├── Timeouts
│   ├── Circuit Breaker
│   ├── Logging Design
│   └── Monitoring Hooks
├── 14. Dependency Management & Extensibility
│   ├── Dependency Injection (DI)
│   ├── Constructor vs Setter Injection
│   ├── Manual DI vs Framework DI
│   ├── Inversion of Control (IoC)
│   ├── Designing for Extensibility
│   └── Open for Extension, Closed for Modification
├── 15. Clean Code for LLD
│   ├── Naming Conventions
│   ├── Function Design
│   ├── Class Size and Responsibilities
│   ├── Avoiding God Objects
│   ├── Code Readability
│   ├── Commenting Best Practices
│   └── Unit Testing and Testability
└── 16. LLD Interview Approach
    ├── How to approach LLD problems
    ├── Requirement Clarification
    ├── Identifying Entities
    ├── Identifying Relationships
    ├── Applying Design Principles
    ├── Choosing Design Patterns
    ├── UML First vs Code First
    └── Handling Follow-up Questions
```

## 3. HLD Problems

```text
HLD Problems
├── Social Media Systems
│   ├── Design Instagram
│   ├── Design Facebook News Feed
│   ├── Design TikTok
│   ├── Design Reddit
│   └── Design Tinder
├── Basic Systems
│   ├── Design URL Shortener
│   └── Design Pastebin
├── Location-Based Services
│   ├── Design Airbnb
│   ├── Design Food Delivery Service
│   ├── Design Uber
│   └── Design Google Maps
├── E-commerce & Marketplace
│   ├── Design Amazon
│   ├── Design Shopify
│   ├── Design Flash Sale
│   ├── Design Online Auction System
│   └── Design Movie Booking System
├── Distributed Infrastructure
│   ├── Design Load Balancer
│   ├── Design API Gateway
│   ├── Design Rate Limiter
│   ├── Design Key-Value Store
│   ├── Design Distributed Cache
│   ├── Design CDN
│   ├── Design Object Storage like S3
│   ├── Design Messaging Queue
│   ├── Design Time Series Database
│   └── Design Locking Service
├── Payment & Financial Systems
│   ├── Design Payment System
│   ├── Design Digital Wallet
│   └── Design Stock Exchange
├── Specialized Systems
│   ├── Design LeetCode
│   ├── Design Calendar System
│   └── Design Online Chess
├── Media Streaming & Delivery
│   ├── Design Spotify
│   ├── Design YouTube
│   ├── Design Netflix
│   ├── Design Google Drive
│   ├── Design Gmail
│   └── Design Twitch
├── Counting & Ranking Systems
│   ├── Design Likes Counting System
│   ├── Design Real Time Leaderboard
│   └── Design Top K
├── Search & Aggregation Systems
│   ├── Design Search Autocomplete
│   ├── Design News Aggregator
│   ├── Design Web Crawler
│   ├── Design Google Search
│   └── Design Ad Click Aggregator
├── Asynchronous Systems
│   ├── Design Notification Service
│   ├── Design Job Scheduler
│   ├── Design CI/CD Pipeline
│   └── Design Monitoring and Alerting System
└── Real-Time Communication
    ├── Design WhatsApp
    ├── Design Slack
    ├── Design Live Comments
    ├── Design Google Docs
    └── Design Zoom
```

## 4. LLD Problems

```text
LLD Problems
├── OOD Interview Guide
│   ├── Object-Oriented Design Interview
│   └── Framework for the OOD Interview
├── E-commerce & Financial Systems
│   ├── Online Shopping Service
│   ├── Online Auction System
│   ├── Online Stock Brokerage System
│   ├── Digital Wallet System
│   └── Splitwise
├── Infrastructure & Design Patterns
│   ├── Logging Framework
│   └── Pub-Sub System
├── Streaming & On-demand Services
│   ├── Music Streaming Service
│   ├── Food Delivery Service
│   └── Ride Sharing Service
├── Booking & Management Systems
│   ├── Movie Ticket Booking System
│   ├── Concert Ticketing System
│   ├── Hotel Management System
│   ├── Car Rental System
│   ├── Airline Management System
│   ├── Course Registration System
│   ├── Library Management System
│   ├── Restaurant Management System
│   └── Task Management System
├── Classic Machine Coding
│   ├── Parking Lot
│   ├── ATM
│   ├── Elevator System
│   ├── Vending Machine
│   ├── Coffee Vending Machine
│   ├── Traffic Signal
│   └── LRU Cache
├── Game Design
│   ├── Chess Game
│   ├── Snake and Ladder
│   └── Tic-Tac-Toe
└── Social & Content Platforms
    ├── LinkedIn
    ├── Social Networking Service
    ├── Stack Overflow
    └── Cricinfo
```

## 5. Frontend System Design

```text
Frontend System Design
├── Module 1: Foundations
│   ├── What Is Frontend System Design
│   ├── Frontend vs Backend System Design Interviews
│   ├── How Frontend System Design Interviews Are Evaluated
│   ├── The RADIO Framework
│   ├── Clarifying Questions to Ask First
│   ├── Defining the Scope of a UI Feature
│   ├── Functional and Non Functional Requirements for UI
│   ├── Device, Network and Browser Constraints
│   ├── Drawing Component Trees and Data Flow
│   ├── Client vs Server Responsibilities
│   ├── Choosing Between SPA and MPA
│   ├── Designing the Client Data Model
│   ├── Designing the Interface Between Client and Server
│   ├── Estimating Data Size and Payloads on the Client
│   ├── Thinking in Trade Offs on the Frontend
│   ├── Common Mistakes in Frontend Design Rounds
│   └── Time Management in a 45 Minute Round
├── Module 2: Browser Internals
│   ├── How a Browser Loads a Page
│   ├── Browser Process Model and Site Isolation
│   ├── HTML Parsing and the Preload Scanner
│   ├── CSSOM and Render Blocking CSS
│   ├── Parser Blocking Scripts, async and defer
│   ├── Critical Rendering Path
│   ├── Reflow vs Repaint and Layout Thrashing
│   ├── GPU Compositing Layers
│   ├── The JavaScript Engine, JIT and Hidden Classes
│   ├── Event Loop, Microtasks and requestAnimationFrame
│   ├── The Main Thread and Long Tasks
│   ├── requestIdleCallback and Scheduling Work
│   ├── Web Workers and OffscreenCanvas
│   ├── Shadow DOM and Custom Elements
│   ├── Memory Leaks and Garbage Collection in SPAs
│   ├── Back Forward Cache
│   └── Browser DevTools Performance Panel
├── Module 3: Rendering Patterns
│   ├── How Client Side Rendering Works
│   ├── How Server Side Rendering Works
│   ├── Static Site Generation at Build Time
│   ├── Incremental Static Regeneration
│   ├── CSR vs SSR vs SSG vs ISR
│   ├── Virtual DOM and Reconciliation
│   ├── Fine Grained Reactivity and Signals
│   ├── Hydration, Partial and Progressive Hydration
│   ├── Hydration Mismatch and How to Avoid It
│   ├── Streaming SSR and Suspense
│   ├── Islands Architecture
│   ├── React Server Components
│   ├── Server Actions and Form Mutations
│   ├── Resumability
│   ├── Edge Rendering
│   ├── Prerendering and Speculation Rules
│   ├── SEO and Rendering Choices
│   ├── Rendering Above the Fold First
│   ├── Skeletons, Placeholders and Loading States
│   └── Choosing a Rendering Pattern per Page
├── Module 4: Component Architecture
│   ├── Thinking in Components
│   ├── Props vs State vs Context
│   ├── Component API Design
│   ├── Composition over Inheritance in UI
│   ├── Controlled vs Uncontrolled Components
│   ├── Lifting State and Prop Drilling
│   ├── Container, Presentational and Hooks Patterns
│   ├── Custom Hooks for Shared Logic
│   ├── Render Props and Higher Order Components
│   ├── Compound and Headless Components
│   ├── Slots and Children Patterns
│   ├── Polymorphic Components
│   ├── Error Boundaries
│   ├── Portals for Modals and Tooltips
│   ├── Building Reusable Form Components
│   ├── Dependency Injection in Frontend
│   ├── Plugin Architecture for UI
│   ├── Layered Frontend Architecture
│   ├── Folder Structure and Feature Sliced Design
│   └── Frontend Monorepos
├── Module 5: State Management
│   ├── Local, Global, Server, URL and Form State
│   ├── Choosing a State Management Approach
│   ├── Avoiding Unnecessary Global State
│   ├── Flux and Unidirectional Data Flow
│   ├── Redux Store Design
│   ├── Normalized Client Store
│   ├── Derived State and Selectors
│   ├── Immutable Updates
│   ├── Atomic State Management
│   ├── Proxy Based Reactive State
│   ├── State Machines for UI
│   ├── Server State Caching and Stale While Revalidate
│   ├── Query Keys and Cache Invalidation
│   ├── Optimistic Updates and Rollback
│   ├── URL as State
│   ├── Form State and Validation
│   ├── Undo and Redo
│   ├── Persisting State Across Reloads
│   ├── State Hydration from the Server
│   └── Cross Tab State Sync
├── Module 6: Client Side Data Fetching
│   ├── Fetch API vs Axios
│   ├── Designing a Client API Layer
│   ├── Typed API Contracts on the Client
│   ├── REST vs GraphQL from the Client
│   ├── GraphQL Client Caching
│   ├── Fragments and Colocated Queries
│   ├── Backend for Frontend
│   ├── Loading, Error and Empty States
│   ├── Parallel and Dependent Requests
│   ├── Request Waterfalls
│   ├── Request Deduplication, Cancellation and Retry
│   ├── Batching Requests
│   ├── Offset vs Cursor Pagination and Infinite Scroll
│   ├── Route and Data Prefetching
│   ├── Handling Slow and Flaky Networks
│   └── Working with Blobs and Streams
├── Module 7: Browser Storage and Offline
│   ├── Cookies vs localStorage vs IndexedDB vs Cache API
│   ├── Cookies in Depth
│   ├── localStorage and sessionStorage Limits
│   ├── IndexedDB Design and Transactions
│   ├── Origin Private File System
│   ├── Storage Quotas and Eviction
│   ├── Service Worker Lifecycle
│   ├── Service Worker Routing and Precaching
│   ├── Cache API in Practice
│   ├── Caching Strategies
│   ├── Progressive Web Apps
│   ├── Web App Manifest and Installability
│   ├── Web Push Notifications
│   ├── Background Sync
│   ├── Detecting Online and Offline State
│   ├── Queueing Actions While Offline
│   └── Offline First and Sync Conflicts
├── Module 8: Performance
│   ├── Core Web Vitals
│   ├── Measuring Performance with Lighthouse
│   ├── Time to First Byte and First Contentful Paint
│   ├── Largest Contentful Paint Optimization
│   ├── Interaction to Next Paint Optimization
│   ├── Cumulative Layout Shift Fixes
│   ├── Perceived Performance
│   ├── Performance Budgets
│   ├── Bundle Analysis and Reducing JavaScript
│   ├── Code Splitting, Lazy Loading and Tree Shaking
│   ├── Resource Hints
│   ├── Critical CSS
│   ├── Image Optimization
│   ├── Lazy Loading Images and Iframes
│   ├── Video and Media Optimization
│   ├── Font Loading
│   ├── Third Party Script Impact
│   ├── Breaking Up Long Tasks
│   ├── Debounce and Throttle
│   ├── List Virtualization
│   ├── Memoization and Avoiding Re-renders
│   ├── React Profiler and Render Performance
│   ├── Animation Performance
│   └── Performance on Low End Devices
├── Module 9: Build and Asset Delivery
│   ├── How Bundlers Work
│   ├── ES Modules vs CommonJS
│   ├── Module Resolution and Path Aliases
│   ├── Transpiling with Babel and SWC
│   ├── Polyfills and Browser Targets
│   ├── Differential Loading for Modern Browsers
│   ├── Minification and Dead Code Elimination
│   ├── Vite and Native ESM Dev Servers
│   ├── Asset Pipelines for CSS and Images
│   ├── Environment Variables in Frontend Builds
│   ├── Content Hashing and Cache Busting
│   ├── Caching Immutable Assets vs HTML
│   ├── Compression with Gzip and Brotli
│   ├── Source Maps
│   ├── Build Performance and Caching
│   ├── Deploying a Static Frontend
│   └── Preview Deployments
├── Module 10: Micro Frontends
│   ├── Micro Frontends vs Monolith Frontend
│   ├── When to Use Micro Frontends
│   ├── Splitting a Frontend by Domain
│   ├── Build Time Integration
│   ├── Runtime Integration with Module Federation
│   ├── Iframe Based Integration
│   ├── Web Components as Integration Layer
│   ├── Server Side Composition
│   ├── App Shell for Micro Frontends
│   ├── Shared Dependencies and Routing
│   ├── Communication Between Micro Frontends
│   ├── Shared Design System Across Teams
│   ├── Shared Authentication and Session
│   ├── Independent Deployments and Versioning
│   ├── Performance Cost of Micro Frontends
│   ├── Testing Micro Frontends
│   └── Migrating a Monolith to Micro Frontends
├── Module 11: Design Systems and Styling
│   ├── What Is a Design System
│   ├── Design Tokens, Theming and Dark Mode
│   ├── Spacing, Typography and Layout Scales
│   ├── Building a Component Library
│   ├── Documenting Components with Storybook
│   ├── Component Library Versioning
│   ├── Adopting a Design System Across Teams
│   ├── CSS Architecture
│   ├── CSS Specificity and the Cascade
│   ├── Cascade Layers and Scoping
│   ├── BEM and Naming Conventions
│   ├── CSS Modules
│   ├── CSS in JS and Its Runtime Cost
│   ├── Utility First CSS
│   ├── Flexbox and Grid Layout Systems
│   ├── Responsive Design and Container Queries
│   ├── Icons, SVG Sprites and Icon Fonts
│   └── Motion and Animation Guidelines
├── Module 12: Accessibility and i18n
│   ├── WCAG Guidelines for Engineers
│   ├── Semantic HTML and ARIA
│   ├── Accessible Names and Labels
│   ├── Keyboard Navigation and Focus Management
│   ├── Accessible Forms and Error Messages
│   ├── Accessible Modals, Menus and Tabs
│   ├── Live Regions for Dynamic Content
│   ├── Color Contrast and Visual Accessibility
│   ├── Reduced Motion and User Preferences
│   ├── Screen Reader Testing
│   ├── Automated Accessibility Testing
│   ├── Internationalization, Plurals and RTL
│   ├── Translation Keys and Message Formats
│   ├── Date, Time and Number Formatting
│   ├── Time Zones in the UI
│   ├── Translating Dynamic Content
│   ├── Fonts and Layout for Many Languages
│   └── Locale Based Bundle Loading
├── Module 13: Frontend Security
│   ├── Same Origin Policy
│   ├── CORS from the Browser
│   ├── XSS and Sanitization
│   ├── DOM Based XSS and Dangerous Sinks
│   ├── Trusted Types
│   ├── Content Security Policy
│   ├── Security Headers for Frontends
│   ├── CSRF and SameSite Cookies
│   ├── Secure Cookie Flags
│   ├── Clickjacking and iframe Sandboxing
│   ├── postMessage Security
│   ├── Open Redirects
│   ├── Storing Tokens on the Client
│   ├── Session Handling in SPAs
│   ├── PKCE Auth Flow in SPAs
│   ├── Secrets That Must Never Ship to the Client
│   ├── Client Side Input Validation Limits
│   ├── Third Party Script Risks
│   ├── Subresource Integrity and npm Supply Chain
│   └── Dependency Audits and Lockfiles
└── Module 14: Real Time UI
    ├── Polling vs Long Polling vs SSE vs WebSocket on the Client
    ├── Designing a Real Time Client Layer
    ├── WebSocket Client, Reconnect and Heartbeat
    ├── Shared Workers for One Connection Across Tabs
    ├── Message Ordering and Deduplication on the Client
    ├── Offline Queue for Real Time Messages
    ├── Syncing Real Time Data with the Client Store
    ├── Throttling High Frequency Updates
    ├── Optimistic UI with Conflicts
    ├── Presence and Typing Indicators
    ├── Read Receipts and Delivery States
    ├── Live Cursors
    ├── Collaborative Editing with OT vs CRDT
    ├── Real Time Notifications in the UI
    ├── Live Feeds and New Content Banners
    ├── Real Time Charts and Tickers
    └── WebRTC Basics for the Frontend
```

## 6. API Design

```text
API Design
├── Module 1: API Fundamentals
│   ├── What is an API?
│   ├── Types of APIs
│   ├── REST vs SOAP
│   ├── REST vs RPC
│   ├── HTTP Fundamentals
│   └── Request and Response Lifecycle
├── Module 2: HTTP Deep Dive
│   ├── HTTP Methods
│   ├── HTTP Status Codes
│   ├── HTTP Headers
│   ├── Request and Response Body
│   ├── Content Types
│   ├── HTTP vs HTTPS
│   └── Cookies and Sessions
├── Module 3: REST API Design
│   ├── REST Architecture Principles
│   ├── Resource-Based Design
│   ├── URI Naming Conventions
│   ├── CRUD Operations
│   ├── Nested Resources
│   ├── Stateless APIs
│   └── HATEOAS
├── Module 4: Request & Response Design
│   ├── Request DTOs
│   ├── Response DTOs
│   ├── Data Serialization
│   ├── Request Validation
│   ├── Standard Response Structure
│   ├── Error Response Design
│   └── Global Exception Handling
├── Module 5: API Versioning
│   ├── URI Versioning
│   ├── Header Versioning
│   ├── Query Parameter Versioning
│   ├── Backward Compatibility
│   ├── API Deprecation
│   └── Version Migration Strategy
├── Module 6: Pagination & Filtering
│   ├── Offset Pagination
│   ├── Cursor-Based Pagination
│   ├── Keyset Pagination
│   ├── Sorting
│   ├── Filtering
│   ├── Searching
│   └── Dynamic Query Parameters
├── Module 7: Authentication
│   ├── Basic Authentication
│   ├── API Key Authentication
│   ├── JWT Authentication
│   ├── OAuth 2.0
│   ├── OpenID Connect
│   ├── Access and Refresh Tokens
│   └── Session-Based Authentication
├── Module 8: Authorization
│   ├── RBAC
│   ├── ABAC
│   ├── PBAC
│   ├── Permission-Based Access
│   ├── Role and Permission Mapping
│   ├── Resource-Level Authorization
│   └── Multi-Tenant Authorization
├── Module 9: API Security
│   ├── Rate Limiting
│   ├── Throttling
│   ├── CORS
│   ├── CSRF
│   ├── XSS
│   ├── SQL Injection
│   ├── Input Sanitization
│   ├── OWASP API Security Top 10
│   └── API Key Management
├── Module 10: Advanced API Concepts
│   ├── Idempotency
│   ├── Retry Mechanism
│   ├── Timeout Handling
│   ├── Circuit Breaker
│   ├── Bulk APIs
│   ├── Webhooks
│   ├── Asynchronous APIs
│   ├── Long Polling
│   ├── Server-Sent Events
│   └── WebSockets
├── Module 11: API Architecture
│   ├── API Gateway
│   ├── Backend for Frontend (BFF)
│   ├── GraphQL
│   ├── gRPC
│   ├── Microservices APIs
│   ├── Service-to-Service Communication
│   ├── API Aggregation
│   └── API Composition
├── Module 12: API Documentation & Testing
│   ├── OpenAPI Specification
│   ├── Swagger
│   ├── Postman
│   ├── Unit Testing
│   ├── Integration Testing
│   └── Contract Testing
├── Module 13: API Performance
│   ├── Response Caching
│   ├── Redis Caching
│   ├── Connection Pooling
│   └── Latency Optimization
└── Module 14: Production API Engineering
    ├── API Logging
    ├── Distributed Tracing
    ├── Health Checks
    ├── Metrics and Observability
    └── API Deployment Strategies
```

## 7. Database Design

```text
Database Design
├── Module 1: Database Fundamentals
│   ├── What is a Database?
│   ├── DBMS vs RDBMS
│   ├── SQL vs NoSQL
│   ├── Types of Databases
│   ├── Relational Database Concepts
│   └── Database Architecture
├── Module 2: Data Modeling
│   ├── Entity and Attributes
│   ├── Entity Relationship Diagrams
│   ├── One-to-One Relationships
│   ├── One-to-Many Relationships
│   ├── Many-to-Many Relationships
│   ├── Cardinality
│   └── Database Constraints
├── Module 3: Relational Database Design
│   ├── Tables and Columns
│   ├── Primary Keys
│   ├── Foreign Keys
│   ├── Candidate Keys
│   ├── Composite Keys
│   ├── Unique Constraints
│   ├── Check Constraints
│   └── Referential Integrity
├── Module 4: Database Normalization
│   ├── Data Redundancy
│   ├── Functional Dependencies
│   ├── First Normal Form (1NF)
│   ├── Second Normal Form (2NF)
│   ├── Third Normal Form (3NF)
│   ├── BCNF
│   └── Denormalization
├── Module 5: SQL Fundamentals
│   ├── DDL
│   ├── DML
│   ├── DQL
│   ├── DCL
│   ├── TCL
│   ├── Joins
│   ├── Subqueries
│   ├── CTE
│   ├── Window Functions
│   ├── Stored Procedures
│   └── Triggers
├── Module 6: Database Schema Design
│   ├── Naming Conventions
│   ├── Data Types
│   ├── Schema Organization
│   ├── Audit Columns
│   ├── Soft Delete
│   ├── Status Management
│   ├── Schema Migration
│   └── Schema Evolution
├── Module 7: Database Indexing
│   ├── What is Indexing?
│   ├── Clustered Index
│   ├── Non-Clustered Index
│   ├── B-Tree Index
│   ├── Hash Index
│   ├── Composite Index
│   ├── Unique Index
│   ├── Partial Index
│   ├── Expression Index
│   ├── Covering Index
│   ├── GIN Index
│   ├── GiST Index
│   ├── BRIN Index
│   └── Trigram Index
├── Module 8: Query Optimization
│   ├── Query Execution Plan
│   ├── Join Algorithms
│   └── Slow Query Optimization
├── Module 9: Transactions & Concurrency
│   ├── ACID Properties
│   ├── Isolation Levels
│   ├── MVCC
│   ├── Optimistic Locking
│   ├── Pessimistic Locking
│   └── Deadlocks
├── Module 10: Database Scaling
│   ├── Database Replication
│   ├── Database Sharding
│   └── Table Partitioning
├── Module 11: NoSQL Database Design
│   └── MongoDB Schema Design
├── Module 12: Distributed Database Concepts
│   ├── CAP Theorem
│   └── Saga Pattern
├── Module 13: Database Architecture Patterns
│   ├── CQRS
│   └── Change Data Capture (CDC)
├── Module 14: Database Reliability & Security
│   ├── Database Backup
│   └── Connection Pooling
└── Module 15: Production Database Engineering
    └── Zero-Downtime Migrations
```

## 8. System Design Patterns

```text
System Design Patterns
└── Patterns
    ├── High Read Traffic
    ├── Media Streaming
    ├── Multi-Tenancy
    ├── Leader Election
    ├── Distributed Counting
    ├── Multi-Region Architecture
    ├── High Write Traffic
    ├── Distributed Transactions
    ├── Realtime Updates
    ├── Fanout Pattern
    ├── Handling Traffic Spikes
    ├── Handling Large Files
    ├── Handling Location Data
    ├── Recommendations
    ├── Removing Single Points of Failure
    ├── Failure Detection
    ├── Handling Failures
    ├── Handling Hot Keys
    ├── Deduplicating Data
    └── Generating Unique IDs
```

## 9. System Design Scenarios: HLD

```text
HLD Scenarios
├── Messaging
│   ├── What if queue backlog increases continuously?
│   ├── What if notification service sends duplicates?
│   ├── What if Kafka goes down?
│   ├── What if the business demands exactly-once processing?
│   ├── What if events from different shards arrive out of order?
│   ├── What if the dead letter queue fills up?
│   ├── What if the change data capture pipeline falls behind?
│   └── What if the transactional outbox table grows out of control?
├── Storage
│   ├── What if database connection pool exhausts?
│   ├── What if schema migration fails midway?
│   ├── What if cache becomes inconsistent with DB?
│   ├── What if leader election fails?
│   ├── What if hot partition issue happens?
│   ├── What if split-brain problem occurs?
│   ├── What if one shard grows much larger than others?
│   ├── What if your primary DB is overloaded?
│   ├── What if distributed lock never releases?
│   ├── What if users see stale data?
│   ├── What if Redis crashes?
│   ├── What if DB replication lag increases?
│   ├── What if two services update same data simultaneously?
│   ├── What if you must count likes or views at massive scale?
│   ├── What if search must scale to billions of records?
│   ├── What if you need globally unique IDs at scale?
│   ├── What if you must store and serve very large files?
│   ├── What if object storage returns a stale or missing object?
│   ├── What if your time series data grows forever?
│   ├── What if a customer uploads a ten gigabyte import file?
│   ├── What if your search index becomes corrupt or inconsistent?
│   ├── What if a geo-sharded user relocates permanently?
│   ├── What if the 2PC coordinator dies mid-commit?
│   ├── What if server clocks drift out of sync?
│   ├── What if two regions accept conflicting writes?
│   └── What if a user cannot see their own write?
├── Scalability
│   ├── What if AI inference latency increases?
│   ├── What if network partition happens?
│   ├── What if 10M requests hit your service suddenly?
│   ├── What if CDN fails globally?
│   ├── What if Kubernetes node crashes?
│   ├── What if retry mechanism causes cascading failures?
│   ├── What if one microservice becomes slow?
│   ├── What if system must scale from 1M to 1B users?
│   ├── What if traffic spikes 100x during sale/event?
│   ├── What if thundering herd problem happens?
│   ├── What if autoscaling doesn't scale fast enough?
│   ├── What if deployment breaks production?
│   ├── What if load balancer becomes bottleneck?
│   ├── What if users are spread across the globe?
│   ├── What if serverless cold starts make latency unpredictable?
│   ├── What if your cloud bill doubles overnight?
│   ├── What if your logging bill grows larger than your compute bill?
│   ├── What if the video transcoding queue backs up for hours?
│   ├── What if your recommendation model stops reflecting reality?
│   ├── What if sticky sessions stop working?
│   ├── What if one tenant degrades performance for everyone?
│   ├── What if the cache is empty after a restart?
│   └── What if a nightly batch job no longer finishes in its window?
├── API
│   ├── What if one API starts timing out?
│   ├── What if duplicate payments happen?
│   ├── What if you must change an API without breaking clients?
│   ├── What if you must paginate a huge dataset?
│   ├── What if you end up maintaining ten API versions?
│   ├── What if a large file upload fails at ninety percent?
│   ├── What if webhook delivery to a customer keeps failing?
│   ├── What if a single GraphQL query can overload your backend?
│   └── What if a client retries a payment request without an idempotency key?
├── Reliability
│   ├── What if one region completely fails?
│   ├── What if cloud provider region becomes unavailable?
│   ├── What if your database suddenly gets deleted?
│   ├── What if data corruption happens silently?
│   ├── What if backups are corrupted?
│   ├── What if disaster recovery also fails?
│   ├── What if you must choose between consistency and availability?
│   ├── What if canary metrics are too noisy to make a decision?
│   ├── What if DNS changes do not propagate in time?
│   ├── What if sampling means the trace you need was never recorded?
│   ├── What if a multi-step workflow stalls halfway through?
│   ├── What if service discovery goes down?
│   ├── What if the feature flag service becomes unavailable?
│   ├── What if your monitoring system goes down during an incident?
│   ├── What if a circuit breaker never closes again?
│   ├── What if a health check reports healthy but the service is broken?
│   ├── What if you cannot roll back a deployment?
│   └── What if a config change takes down the whole fleet instantly?
├── Security
│   ├── What if authentication service goes down?
│   ├── What if secrets/API keys leak?
│   ├── What if malicious traffic/DDoS attack comes?
│   ├── What if you must rate limit a public API?
│   ├── What if a user demands deletion of all their data?
│   ├── What if someone tampers with the audit log?
│   ├── What if one tenant can see another tenant data?
│   ├── What if data must never leave a specific country?
│   ├── What if a TLS certificate expires in production?
│   ├── What if a JWT access token is stolen?
│   └── What if your identity provider goes down?
└── Real-time
    ├── What if millions of websocket connections drop together?
    ├── What if millions join livestream at same time?
    ├── What if realtime analytics becomes delayed?
    ├── What if a celebrity post triggers a fanout storm?
    ├── What if your analytics numbers do not match the database?
    ├── What if the online presence indicator is wrong?
    ├── What if a long-lived gRPC stream keeps dropping?
    └── What if chat messages are lost or arrive twice?
```

## 10. System Design Scenarios: LLD

```text
LLD Scenarios
├── Concurrency
│   ├── What if distributed lock is never released?
│   ├── What if one request blocks entire thread pool?
│   ├── What if API latency spikes under concurrency?
│   ├── What if two threads update the same object simultaneously?
│   ├── What if thread starvation happens?
│   ├── What if multiple users book the same seat at the same time?
│   ├── What if optimistic locking fails repeatedly?
│   ├── What if deadlock occurs between threads/services?
│   ├── What if pessimistic locking reduces throughput heavily?
│   ├── What if concurrent writes overwrite each other?
│   ├── What if a counter is incremented by many threads?
│   ├── What if a singleton must be thread safe?
│   ├── What if producers and consumers share a bounded buffer?
│   ├── What if you must design a rate limiter?
│   ├── What if a scheduled job must run exactly once across many instances?
│   ├── What if you must design a thread pool from scratch?
│   ├── What if you must design a database connection pool?
│   ├── What if you must design a read-write lock?
│   ├── What if you must design a delayed task queue?
│   ├── What if you must design a counting semaphore?
│   └── What if you must design an in-process task scheduler?
├── Messaging
│   ├── What if queue consumers become slower than producers?
│   ├── What if messages arrive out of order?
│   ├── What if queue processing fails midway?
│   ├── What if event consumers process duplicate events?
│   ├── What if exactly-once processing is required?
│   ├── What if you must design the storage layer for a chat app?
│   ├── What if you must design a multi-channel notification service?
│   └── What if you must design an in-process event bus?
├── AI/ML
│   ├── What if vector DB latency increases suddenly?
│   ├── What if GPU queue starvation happens?
│   ├── What if AI inference requests suddenly become 100x?
│   ├── What if you must design a prompt template system for an LLM app?
│   ├── What if embedding generation costs dominate your AI feature?
│   ├── What if you must enforce a per-user token budget for an LLM feature?
│   └── What if you must route requests across several AI models?
├── Resilience
│   ├── What if rate limiter itself becomes bottleneck?
│   ├── What if DB connection pool exhausts?
│   ├── What if async tasks fail silently?
│   ├── What if one service causes cascading failures across system?
│   ├── What if one service retries infinitely and floods another service?
│   ├── What if one API dependency becomes slow?
│   ├── What if third-party service fails randomly?
│   ├── What if one dependency must not be able to exhaust your threads?
│   ├── What if you must implement a circuit breaker class?
│   ├── What if you must design a retry mechanism?
│   └── What if you must build a reusable idempotency layer?
├── Caching
│   ├── What if Redis cache crashes suddenly?
│   ├── What if stale cache causes financial inconsistency?
│   ├── What if cache data becomes stale after DB update?
│   ├── What if you must design an LRU cache?
│   ├── What if you must design a real-time leaderboard?
│   └── What if you must design search autocomplete?
├── Transactions
│   ├── What if compensation transaction also fails?
│   ├── What if saga transaction fails midway?
│   ├── What if retry causes duplicate payment/order?
│   ├── What if transaction partially succeeds?
│   ├── What if you must design hotel room availability and booking?
│   ├── What if you must design a movie ticket booking system?
│   ├── What if you must design a digital wallet service?
│   ├── What if you must design an ATM?
│   ├── What if you must design an inventory reservation service?
│   └── What if you must design an expense splitting app?
├── Design Patterns
│   ├── What if millions of objects are created every second?
│   ├── What if memory usage keeps increasing slowly?
│   ├── What if one class becomes too tightly coupled with others?
│   ├── What if one module becomes impossible to extend?
│   ├── What if plugin support is needed dynamically?
│   ├── What if object creation is extremely expensive?
│   ├── What if new features keep breaking old code?
│   ├── What if object creation depends on type or configuration?
│   ├── What if an algorithm must be swappable at runtime?
│   ├── What if many objects must react to one change?
│   ├── What if an object has complex state transitions?
│   ├── What if an object has too many constructor parameters?
│   ├── What if a feature needs unlimited undo and redo?
│   ├── What if you must design a logging library?
│   ├── What if one class has grown to three thousand lines?
│   ├── What if shared objects keep getting mutated unexpectedly?
│   ├── What if your classes are impossible to unit test?
│   ├── What if you must design the matching layer of a ride sharing app?
│   ├── What if you must design the order lifecycle for food delivery?
│   ├── What if you must design a parking lot system?
│   ├── What if you must design an elevator control system?
│   ├── What if you must design a vending machine?
│   ├── What if you must design a coupon and discount engine?
│   ├── What if you must design a chess game?
│   ├── What if you must design snakes and ladders?
│   ├── What if you must design a library management system?
│   └── What if you must design tic tac toe for any board size?
├── Deployment
│   ├── What if rollback of feature is needed instantly?
│   ├── What if configuration must reload without a restart?
│   ├── What if you must design A/B test assignment?
│   └── What if you must build the feature flag evaluation engine?
└── Storage
    ├── What if database shard becomes hotspot?
    ├── What if you must design an embedded key value store?
    ├── What if every change to an entity must be auditable?
    ├── What if you must design an in-memory file system?
    ├── What if objects vanish from a hash set after being modified?
    ├── What if date handling keeps producing off-by-one-day bugs?
    └── What if you must design a URL shortener?
```

---

## Learn it all, with diagrams, lessons and quizzes

👉 **[https://algorithmxlr8.io](https://algorithmxlr8.io)**
