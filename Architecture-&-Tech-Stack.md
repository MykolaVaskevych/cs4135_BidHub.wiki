# Architecture & Tech Stack

## System Architecture

```
┌──────────────────────────────────────────────────────┐
│                      Client                          │
│            React 19 + Vite 7 (SPA)                   │
│         http://localhost:5173 (dev)                   │
└──────────────────┬───────────────────────────────────┘
                   │ HTTP (REST / JSON)
                   ▼
┌──────────────────────────────────────────────────────┐
│               Spring Boot 3.5 Backend                │
│                  Java 21 + Maven                     │
│            http://localhost:8080 (dev)                │
│                                                      │
│  ┌────────────┐ ┌────────────┐ ┌─────────────────┐  │
│  │  Spring     │ │ Spring     │ │  Spring Data    │  │
│  │  Security   │ │ Web (REST) │ │  JPA + Hibernate│  │
│  │  + JWT      │ │            │ │                 │  │
│  └────────────┘ └────────────┘ └────────┬────────┘  │
│                                         │            │
│  ┌────────────┐ ┌────────────────────┐  │            │
│  │ Scheduled  │ │ Bean Validation    │  │            │
│  │ Tasks      │ │ + Error Handling   │  │            │
│  └────────────┘ └────────────────────┘  │            │
└─────────────────────────────────────────┼────────────┘
                                          │ JDBC
                                          ▼
                               ┌────────────────────┐
                               │    PostgreSQL       │
                               │  (prod) / H2 (dev) │
                               └────────────────────┘
```

## Tech Stack

### Frontend

| Technology | Version | Purpose |
|-----------|---------|---------|
| React | 19 | UI library |
| Vite | 7 | Build tool and dev server |
| React Router | latest | Client-side routing |
| ESLint | latest | Code linting |
| Playwright | latest | E2E testing |

### Backend

| Technology | Version | Purpose |
|-----------|---------|---------|
| Java | 21 (LTS) | Language |
| Spring Boot | 3.5 | Application framework |
| Spring Security | 6.x | Authentication & authorization |
| Spring Data JPA | 3.x | ORM / data access |
| JWT (jjwt) | latest | Token-based auth |
| Maven | 3.9+ | Build & dependency management |
| H2 | latest | In-memory DB for development |
| PostgreSQL | 17 | Production database |

### DevOps & Quality

| Tool | Purpose |
|------|---------|
| Docker | Containerisation |
| GitHub Actions | CI/CD pipelines |
| Lefthook | Git hooks (parent repo) |
| Husky + lint-staged | Git hooks (frontend) |
| Spotless + Google Java Format | Backend code formatting |
| ESLint | Frontend code linting |
| Bruno CLI | API testing |
| JUnit 5 | Backend unit tests |
| Playwright | Frontend E2E tests |

## Database Schema

### Core Entities

| Entity | Key Fields | Relationships |
|--------|-----------|---------------|
| **User** | id, username, email, passwordHash, displayName, avatarUrl, role (USER/ADMIN), status (ACTIVE/SUSPENDED/BANNED), walletBalance (BigDecimal), createdAt | has many Auctions, Bids, Notifications, Transactions |
| **Auction** | id, title, description, startingPrice, reservePrice (nullable), buyNowPrice (nullable), currentHighestBid, status (ACTIVE/ENDED/SOLD/CANCELLED/REMOVED), startTime, endTime, createdAt | belongs to User (seller), belongs to Category, has many Bids, has many AuctionImages |
| **AuctionImage** | id, imageUrl, displayOrder | belongs to Auction |
| **Bid** | id, amount (BigDecimal), createdAt | belongs to Auction, belongs to User (bidder) |
| **Category** | id, name, description | has many Auctions |
| **Watchlist** | id, createdAt | belongs to User, belongs to Auction (unique composite) |
| **Notification** | id, type (OUTBID/WON/LOST/AUCTION_ENDED/NEW_BID), message, isRead, createdAt | belongs to User, optionally references Auction |
| **Transaction** | id, type (TOP_UP/PURCHASE/SALE_CREDIT/REFUND/PLATFORM_FEE), amount, balanceAfter, createdAt | belongs to User, optionally references Auction |
| **Report** | id, reason (INAPPROPRIATE/FRAUDULENT/WRONG_CATEGORY/OTHER), description, status (PENDING/DISMISSED/ACTIONED), createdAt | belongs to User (reporter), belongs to Auction |
| **Rating** | id, score (1–5), comment, createdAt | belongs to User (rater), belongs to User (ratee), belongs to Auction |

### ER Diagram (Simplified)

```
User 1──* Auction (seller)
User 1──* Bid (bidder)
User 1──* Notification
User 1──* Transaction
User 1──* Watchlist
User *──* User (Rating: rater → ratee)

Category 1──* Auction
Auction 1──* AuctionImage
Auction 1──* Bid
Auction 1──* Report
Auction 1──* Watchlist (via User)
```

## Repository Structure

```
cs4135_week2/                # Parent repo (monorepo)
├── frontend/                # Submodule → cs4135_week2_frontend
│   ├── src/
│   │   ├── components/      # Reusable UI components
│   │   ├── pages/           # Route-level pages
│   │   ├── services/        # API client functions
│   │   └── App.jsx          # Root component + routing
│   ├── package.json
│   └── vite.config.js
├── backend/                 # Submodule → cs4135_week2_backend
│   ├── src/main/java/
│   │   └── com/bidhub/
│   │       ├── controller/  # REST endpoints
│   │       ├── service/     # Business logic
│   │       ├── repository/  # JPA repositories
│   │       ├── model/       # JPA entities
│   │       ├── dto/         # Request/response DTOs
│   │       ├── config/      # Security, CORS, etc.
│   │       └── scheduler/   # Auction deadline jobs
│   ├── src/main/resources/
│   │   └── application.yml
│   └── pom.xml
├── lefthook.yml             # Git hooks config
├── .github/workflows/       # CI pipelines
└── README.md
```

## Branch Strategy

| Branch | Purpose | Protection |
|--------|---------|------------|
| `main` | Production-ready code | Protected — requires PR + review |
| `development` | Integration branch for all feature work | Default branch |
| `feature/*` | Individual feature branches off `development` | None |

## Auction Lifecycle

```
                      ┌─────────────────────────┐
                      │         ACTIVE           │
                      │  (accepting bids)        │
                      └────┬────┬────┬────┬──────┘
                           │    │    │    │
          endTime reached  │    │    │    │  admin removes
          + bids ≥ reserve │    │    │    │
                           ▼    │    │    ▼
                        ┌─────┐ │    │ ┌─────────┐
                        │SOLD │ │    │ │REMOVED  │
                        └──┬──┘ │    │ └─────────┘
                           │    │    │
     delivery confirmed    │    │    │ seller cancels (0 bids)
                           ▼    │    ▼
                    ┌──────────┐│ ┌──────────┐
                    │COMPLETED ││ │CANCELLED │
                    └──────────┘│ └──────────┘
                                │
                    endTime reached, no valid bids
                    or reserve not met
                                │
                                ▼
                          ┌──────────┐
                          │  ENDED   │
                          │ (unsold) │
                          └──────────┘

  ACTIVE → [buy-now purchased] → SOLD → [delivery confirmed] → COMPLETED
```
