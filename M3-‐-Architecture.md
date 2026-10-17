M3 — Architecture

This page documents the Week 6 Architecture & Component Design requirements for our E-commerce Project. 

Part 1: Architecture Appendix

1. Chosen Architectural Style

For this E-commerce project, we have chosen a Monolithic Layered Architecture (Separation of Concerns) moving towards simple microservices attributes through modular decoupling. The system is split into three main layers: Presentation (UI), Business Logic, and Data Access. This guarantees that payment configurations, cart business rules, and inventory validation logic do not directly conflict. 

2. Trade-offs (REST vs GraphQL vs RPC)

REST (Chosen): Offers stateless native caching, predictable standard HTTP endpoints (/cart, /checkout), and direct compliance with third-party payment integration gateways (like QPay API structures). 

GraphQL: While great for dynamic client-side filtering, it adds overhead and complex query parsing schemas which are unnecessary for our standard storefront flow. 

RPC (gRPC): Excellent for lightning-fast internal communication, but introduces high setup friction for Web/Browser clients. 

3. Key Architectural Decisions

Stateless Authentication: Session state is offloaded to JWT tokens rather than memory tracking, enabling seamless scale. 

Bcrypt Password Isolation: Directly complying with our Security NFR, user mutations pass passwords through specialized secure hashing interceptors. 

4. Component Boundaries & API Gateway Schema

The application enforces clear boundaries around three key domain modules: 

User & Auth Management Component 

Product & Inventory Catalog Component 

Order Processing, Cart & Payment Component 

5. Deployment Sketch Layout

[ Client Browser / UI ] │ (HTTPS / JSON REST API) ▼ [ API Routing Boundary / Node.js Instance ] ├─► [ Auth Middleware Engine ] ├─► [ Core Business Components ] │ ├─► User Component │ ├─► Product Catalog │ └─► Checkout & Payments ▼ [ Database Boundary: PostgreSQL Instance ] (Holds Users, Sessions, Products, Orders) 

Part 2: API Sketch

Below is the OpenAPI standard compatible Markdown tracking table for three essential storefront endpoints matching our User Stories. 

HTTP MethodPathRequest Shape (JSON)Response Shape (JSON)Description

POST

/api/cart/items{"product_id": "string", "quantity": 1}{"cart_id": "string", "total_price": 450.00, "items_count": 1}Adds an item to the shopping cart, enforcing boundary stock validation constraints.

POST

/api/checkout/orders{"shipping_address": "string", "payment_method": "QPay"}{"order_id": "string", "status": "pending_payment", "invoice_url": "string"}Splits original checkout epic into execution workflows, preparing dynamic gateway bills.

GET

/api/products/searchNone (Query Params: ?q=name)[{"id": "str", "name": "str", "price": 0.00, "stock": 10}]Public search index querying directly against our inventory data components.

Part 3: File Change Layout

Existing system file components mapped neatly inside isolated domain boundary matrices: 

Boundary: Auth & User Layer 

src/models/user.model.js -> Maps database schemas alongside Bcrypt integration blocks. 

src/controllers/auth.controller.js -> Manages state-free JWT validation chains. 

Boundary: Catalog Layer 

src/controllers/product.controller.js -> Evaluates item queries and processes string search matches. 

Boundary: Order & Cart Transaction Layer 

src/services/cart.service.js -> Handles boundary limits checking (e.g., maximum cap rules of 10 items). 

src/services/payment.gateway.js -> Connects checkout steps natively with third-party billing providers. 

Wiki Tracking Reference: This layout configuration has been officially synced under documentation tracker: Wiki 'Architecture file layout'. 

Part 4: Trade-offs Decision Document

Architecture Decision: Monolithic Modular REST API over Distributed Microservices

Context & Requirements

Our E-commerce project requires strict validation handling across boundary limits (e.g., item caps, out-of-stock validation flags) and robust compliance with NFR benchmarks (under 2.0 seconds search loading thresholds for up to 500 parallel user loads). 

Options Evaluated

Option A: Modular Monolith with standard REST Endpoints 

Option B: Distributed Microservices architecture using gRPC internal communication pipelines 

Decision & Strategic Rationale

We selected Option A (Modular Monolith with REST). 

During early prototyping phases, rapid synchronization of business rules across inventory and checking workflows is vital. Distributed architectures introduce heavy network serialization latency and high operational costs. A modular monolith allows zero-latency function invocations across our components while keeping strict interface boundaries. 

REST endpoints directly guarantee compliance with front-end web state expectations, handle native cache control natively to hit our 2.0s performance NFR target, and significantly reduce database orchestration complexities. Microservices would introduce distributed transaction tracking overhead that does not align with our immediate milestone timeline constraints. 

Part 5: Cloud Choice & Managed Cost Matrix

To preserve extreme budget efficiency while maintaining rigorous verification platforms, we avoid heavily locked managed infrastructure abstractions for now. 

Infrastructure Allocation Configuration

We choose a single self-managed Cloud Virtual Machine instance setup on DigitalOcean Droplets (or standard AWS EC2 equivalent pricing models). 

Instance Class Chosen: Basic Dedicated Premium Intel CPU Droplet 

Biometric Hardware Allocation: 2 vCPUs, 4 GB RAM, 80 GB NVMe SSD Storage. 

Monthly Base Cost: $24.00 / month constant flat-rate run. 

Rationale & Managed Abstraction Avoidance

Why Managed Database (like AWS RDS or DigitalOcean Managed DB) was AVOIDED: Managed SQL providers instantly inflate minimum budgets by up to 2-3x ($50+ baseline additions) for maintenance processes we can handle natively. Running PostgreSQL inside docker networks on our single VM keeps resource constraints optimized. 

Why Managed Serverless Functions (AWS Lambda / Cloudflare Workers) were AVOIDED: Serverless instances impose severe cold-start latencies that directly break our Non-Functional Requirement target (loading searches securely in under 2.0s under parallel congestion). A permanent virtual machine node handles database persistence loops far more predictably.
