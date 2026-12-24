# Complete System Design Roadmap

Every topic from the System Design course on **AlgorithmXlr8**, laid out as one tree. Concepts first, then real-world design problems, then interview patterns.

- **35** sections · **329** concept topics
- **12** categories · **55** design problems
- **20** interview patterns

## 1. System Design Concepts

```text
System Design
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

## 2. Design Problems (HLD)

```text
Design Problems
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

## 3. System Design Interview Patterns

```text
Interview
└── Interview Patterns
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

---

## Learn it all, with diagrams, lessons and quizzes

👉 **[https://algorithmxlr8.io](https://algorithmxlr8.io)**
