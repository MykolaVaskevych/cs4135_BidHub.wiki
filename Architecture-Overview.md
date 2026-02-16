# Architecture Overview

## System Diagram
```mermaid
graph TD
    Frontend["React Frontend"]
    Gateway["API Gateway"]
    User["User Service"]
    Catalog["Catalog Service"]
    Auction["Auction Service"]
    Order["Order Service"]
    Payment["Payment Service"]
    Notification["Notification Service"]
    Delivery["Delivery/Escrow Service"]
    Admin["Admin Service"]
    MQ["RabbitMQ"]
    Frontend -->|HTTP| Gateway
    Gateway -->|route| User
    Gateway -->|route| Catalog
    Gateway -->|route| Auction
    Gateway -->|route| Order
    Gateway -->|route| Payment
    Gateway -->|route| Notification
    Gateway -->|route| Delivery
    Gateway -->|route| Admin
    Auction -->|REST| Catalog
    Order -->|REST| User
    Order -->|REST| Catalog
    Order -->|REST| Payment
    Delivery -->|REST| Order
    Delivery -->|REST| Payment
    Auction -->|publish events| MQ
    Order -->|publish events| MQ
    Payment -->|publish events| MQ
    MQ -->|consume| Notification
    MQ -->|consume| Order
    MQ -->|consume| Catalog
    MQ -->|consume| Delivery
```

## Services
| Service | Responsibility | Database |
|---------|---------------|----------|
| API Gateway | Routing, JWT validation, CORS | - |
| User Service | Auth, profiles, roles (User, Admin), addresses | user_db |
| Catalog Service | Item listings, categories, search, watchlist | catalog_db |
| Auction Service | Bidding, real-time updates (SSE) | auction_db |
| Order Service | Post-auction order creation, order lifecycle management | order_db |
| Payment Service | Wallet system, mock top-ups, transaction history | payment_db |
| Notification Service | Consumes MQ events, notifications | notification_db |
| Delivery/Escrow Service | Delivery coordination, escrow fund management | delivery_db |
| Admin Service | User management, category management, content moderation | admin_db |

## Communication

- **Synchronous (REST):** Used when a service needs an immediate response (e.g. Order Service calls Payment Service to process payment, Auction Service checks item status via Catalog Service)
- **Asynchronous (RabbitMQ):** Used for event-driven flows (e.g. `auction.ended` triggers order creation + notifications simultaneously, `payment.successful` confirms the order)

## Security

1. JWT (access + refresh token)
2. API Gateway will validate JWT tokens on each request, and forwards `X-User-Id` and `X-User-Role` headers to target services
3. Downstream services enforce RBAC via `@PreAuthorize`

## Infrastructure

All services can be easily deployed and started using `docker-compose.yaml`. Each service has independent PostgreSQL database. Backend is organized as a Maven multi-module project with a shared `common` module for DTOs, exceptions, and JWT utilities.