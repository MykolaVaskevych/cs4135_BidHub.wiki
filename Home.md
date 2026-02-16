# BidHub — Irish Local Auction Platform

## Overview

**BidHub** is a web-based auction platform for the Irish market, built as a CS4135 Software Architecture group project. Instead of fixed-price classifieds, BidHub uses competitive bidding to determine fair market value — keeping the marketplace fresh, transparent, and engaging.

## Quick Links
| Page | Description |
|------|-------------|
| [Architecture Overview](Architecture-Overview) | Service responsibilities and communication patterns |
| [Setup Guide](Setup-Guide) | Prerequisites, clone instructions, running locally |
| [Testing](Testing) | Instructions on how to test code changes |
| [API Documentation](API-Documentation) | REST endpoints, request/response formats, authentication flows |

## Team
| # | Name | Student ID | Role | Services |
|---|------|------------|------|----------|
| 1 | Mykola Vaskevych | 22372199 | QA Lead | Auction Service, Admin Service, CI/CD |
| 2 | Xunze Tan | 24247472 | Team Lead | Account Service, API Gateway Service |
| 3 | Zitao Zhang | 24247464 | Backend Dev | Payment Service, Order Service |
| 4 | Zihan Zhuo | 24247456 | Frontend Dev | Frontend |
| 5 | Oliver Fitzgerald | 22365958 | Secretary | Delivery/Escrow Service, Notification Service |

## Repositories

| Repo | Link |
|------|------|
| Parent (monorepo) | [cs4135_BidHub](https://github.com/MykolaVaskevych/cs4135_BidHub) |
| Frontend (React + Vite) | [cs4135_BidHub_frontend](https://github.com/MykolaVaskevych/cs4135_BidHub_frontend) |
| Backend (Spring Boot) | [cs4135_BidHub_backend](https://github.com/MykolaVaskevych/cs4135_BidHub_backend) |

## Key Features

- User registration and login with JWT authentication
- Sellers create timed auction listings (1–7 days) with starting price, reserve price, and buy-now option
- Buyers browse, search, filter, and competitively bid on items
- Wallet system with mock top-ups and transparent transaction history
- In-app notifications for outbid, auction ended, new bids
- Admin dashboard for managing users, categories, and content moderation
