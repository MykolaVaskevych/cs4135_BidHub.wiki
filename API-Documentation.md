# API Documentation

Base URL: `http://localhost:8080/api`

All endpoints return JSON. Protected endpoints require a `Authorization: Bearer <token>` header.

## Response Format

### Success

```json
{
  "data": { ... },
  "message": "Operation successful"
}
```

### Error

```json
{
  "error": "VALIDATION_ERROR",
  "message": "Starting price must be greater than zero",
  "status": 400
}
```

### Paginated

```json
{
  "data": [ ... ],
  "page": 0,
  "size": 20,
  "totalElements": 142,
  "totalPages": 8
}
```

---

## Auth

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| POST | `/auth/register` | No | Register a new user |
| POST | `/auth/login` | No | Log in, returns JWT token |
| POST | `/auth/logout` | Yes | Invalidate current token |
| GET | `/auth/me` | Yes | Get current user profile |

### POST `/auth/register`

```json
{
  "username": "johndoe",
  "email": "john@example.com",
  "password": "securePass123",
  "displayName": "John Doe"
}
```

### POST `/auth/login`

```json
{
  "username": "johndoe",
  "password": "securePass123"
}
```

Response:

```json
{
  "token": "eyJhbGciOiJIUzI1NiIs...",
  "user": {
    "id": 1,
    "username": "johndoe",
    "displayName": "John Doe",
    "role": "USER"
  }
}
```

---

## Auctions

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| GET | `/auctions` | No | List active auctions (paginated, sortable) |
| GET | `/auctions/:id` | No | Get auction detail with bid history |
| POST | `/auctions` | Yes | Create a new auction (seller) |
| PUT | `/auctions/:id` | Yes | Edit auction (only if 0 bids, owner only) |
| DELETE | `/auctions/:id` | Yes | Cancel auction (only if 0 bids, owner only) |
| GET | `/auctions/search?q=keyword` | No | Search auctions by keyword |
| GET | `/auctions/my` | Yes | Get current user's listings |

### Query Parameters for `GET /auctions`

| Param | Type | Description |
|-------|------|-------------|
| `page` | int | Page number (0-indexed) |
| `size` | int | Page size (default 20) |
| `sort` | string | Sort field: `endTime`, `currentHighestBid`, `createdAt` |
| `direction` | string | `asc` or `desc` |
| `category` | long | Filter by category ID |
| `minPrice` | decimal | Minimum current bid |
| `maxPrice` | decimal | Maximum current bid |
| `status` | string | Filter by status: `ACTIVE`, `ENDED`, `SOLD` |

### POST `/auctions`

```json
{
  "title": "iPhone 15 Pro - Mint Condition",
  "description": "256GB, Space Black, includes original box and charger",
  "categoryId": 1,
  "startingPrice": 500.00,
  "reservePrice": 700.00,
  "buyNowPrice": 900.00,
  "durationDays": 5
}
```

Images uploaded separately via multipart:

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| POST | `/auctions/:id/images` | Yes | Upload image(s) — multipart/form-data |
| DELETE | `/auctions/:id/images/:imageId` | Yes | Remove an image |

---

## Bids

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| POST | `/auctions/:id/bids` | Yes | Place a bid |
| POST | `/auctions/:id/buy-now` | Yes | Buy now at listed price |
| GET | `/bids/my` | Yes | Get current user's active bids |

### POST `/auctions/:id/bids`

```json
{
  "amount": 550.00
}
```

Validation rules:
- Amount must exceed current highest bid by at least €1
- Bidder must have sufficient wallet balance
- Auction must be ACTIVE and not expired
- Seller cannot bid on own auction

---

## Wallet

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| GET | `/wallet/balance` | Yes | Get current wallet balance |
| POST | `/wallet/top-up` | Yes | Add funds to wallet (mock) |
| GET | `/wallet/transactions` | Yes | Get transaction history (paginated) |

### POST `/wallet/top-up`

```json
{
  "amount": 100.00
}
```

Accepted amounts: `10.00`, `50.00`, `100.00`, `500.00`

---

## Watchlist

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| GET | `/watchlist` | Yes | Get user's watchlist |
| POST | `/watchlist/:auctionId` | Yes | Add auction to watchlist |
| DELETE | `/watchlist/:auctionId` | Yes | Remove auction from watchlist |

---

## Notifications

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| GET | `/notifications` | Yes | Get user's notifications (paginated) |
| PUT | `/notifications/:id/read` | Yes | Mark notification as read |
| PUT | `/notifications/read-all` | Yes | Mark all as read |
| GET | `/notifications/unread-count` | Yes | Get unread notification count |

---

## Categories

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| GET | `/categories` | No | List all categories |
| POST | `/categories` | Admin | Create a category |
| PUT | `/categories/:id` | Admin | Update a category |
| DELETE | `/categories/:id` | Admin | Delete a category |

### POST/PUT `/categories`

```json
{
  "name": "Electronics",
  "description": "Phones, laptops, tablets, and other electronic devices"
}
```

---

## Admin

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| GET | `/admin/dashboard` | Admin | Dashboard stats (users, auctions, sales, revenue) |
| GET | `/admin/users` | Admin | List all users (paginated, searchable) |
| PUT | `/admin/users/:id/ban` | Admin | Ban a user |
| PUT | `/admin/users/:id/suspend` | Admin | Suspend a user |
| PUT | `/admin/users/:id/unban` | Admin | Unban/unsuspend a user |
| GET | `/admin/auctions` | Admin | List all auctions (any status) |
| DELETE | `/admin/auctions/:id` | Admin | Remove a rule-violating listing |
| GET | `/admin/reports` | Admin | List user reports (paginated) |
| PUT | `/admin/reports/:id/dismiss` | Admin | Dismiss a report |
| PUT | `/admin/reports/:id/action` | Admin | Action a report (remove the item) |

### Dashboard Response

```json
{
  "totalUsers": 1250,
  "activeAuctions": 342,
  "completedSales": 890,
  "totalRevenue": 4250.00
}
```

---

## Reports

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| POST | `/auctions/:id/report` | Yes | Report an auction |

### POST `/auctions/:id/report`

```json
{
  "reason": "FRAUDULENT",
  "description": "This listing uses stolen photos from another website"
}
```

Reason enum: `INAPPROPRIATE`, `FRAUDULENT`, `WRONG_CATEGORY`, `OTHER`

---

## Testing with Bruno

1. Import the Bruno collection from the `docs/bruno/` directory
2. Set the environment to `dev` (base URL: `http://localhost:8080/api`)
3. Run the **Register** and **Login** requests first to get a JWT token
4. Bruno will auto-populate the `Authorization` header for subsequent requests

CLI usage:

```bash
npx @usebruno/cli run --env dev
```
