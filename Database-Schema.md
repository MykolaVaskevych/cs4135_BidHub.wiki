# Database Schema

## 1. Overview

Our project will adopt **PostgreSQL** as the core relational database to ensure strong consistency between bidding and order data, and leverage its concurrency control mechanisms to handle bidding logic. To achieve a low-latency interaction during the auction, we plan to push price update to the bidders in real time with **Server-Sent Events (SSE)** technology, and combine it with **message queues** to handle the auto generation of orders and asynchronous notification of orders after the auction expires.

## 2. Entity-Relation Diagram
![ERDiagram](https://pho.mionet.top/uploads/2026/02/11/698bbff532e0b.png)
## 3. Service-Database Relationship
Service | Database | Core Responsibility
-- | -- | --
API Gateway  | - | Routing, JWT validation, rate limiting, CORS
User Service  | user_db | Auth, profiles, roles, addresses
Catalog Service  | catalog_db | Item listings, categories, auction config
Auction Service  | auction_db | Bidding, lifecycle, real-time updates (SSE), anti-sniping
Order Service  | order_db | Post-auction order creation, order lifecycle management
Payment Service  | payment_db | Mock payment processing, payment status tracking
Notification Service  | notification_db | Consume MQ events, in-app notifications

