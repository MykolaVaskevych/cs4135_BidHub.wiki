# Database Schema

## 1. Overview

Our project will adopt **PostgreSQL** as the core relational database to ensure strong consistency between bidding and order data, and leverage its concurrency control mechanisms to handle bidding logic. To achieve a low-latency interaction during the auction, we plan to push price update to the bidders in real time with **Server-Sent Events (SSE)** technology, and combine it with **message queues** to handle the auto generation of orders and asynchronous notification of orders after the auction expires.

## 2. Service-Database Relationship

| Service              | Database        | Core Responsibility                                       |
| -------------------- | --------------- | --------------------------------------------------------- |
| API Gateway          | -               | Routing, JWT validation, rate limiting, CORS              |
| User Service         | user_db         | Auth, profiles, roles, addresses                          |
| Catalog Service      | catalog_db      | Item listings, categories, auction config                 |
| Auction Service      | auction_db      | Bidding, lifecycle, real-time updates (SSE), anti-sniping |
| Order Service        | order_db        | Post-auction order creation, order lifecycle management   |
| Payment Service      | payment_db      | Mock payment processing, payment status tracking          |
| Notification Service | notification_db | Consume MQ events, in-app notifications                   |

## 3. Database Schema Details
### 3.1 User Service (user_db)
![user_db](https://pho.mionet.top/uploads/2026/02/13/698e21febfd8d.png)
### 3.2 Catalog Service (catalog_db)
[![catalog_db.png](https://pho.mionet.top/uploads/2026/02/13/698e223e5d1ab.png)](https://pho.mionet.top/uploads/2026/02/13/698e223e5d1ab.png)
### 3.3 Auction Service (auction_db)
[![auction_db.png](https://pho.mionet.top/uploads/2026/02/13/698e21f943a3a.png)](https://pho.mionet.top/uploads/2026/02/13/698e21f943a3a.png)
### 3.4 Order Service (order_db)
[![order_db.png](https://pho.mionet.top/uploads/2026/02/13/698e2234e5482.png)](https://pho.mionet.top/uploads/2026/02/13/698e2234e5482.png)
### 3.5 Payment Service (payment_db)
[![payment_db.png](https://pho.mionet.top/uploads/2026/02/13/698e2248bb70f.png)](https://pho.mionet.top/uploads/2026/02/13/698e2248bb70f.png)
### 3.6 Notification Service (notification_db)
[![notification_db.png](https://pho.mionet.top/uploads/2026/02/13/698e225dee6e3.png)](https://pho.mionet.top/uploads/2026/02/13/698e225dee6e3.png)