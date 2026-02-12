# BidHub — Irish Local Auction Platform

## Overview

**BidHub** is a web-based auction platform for the Irish market, built as a CS4135 Software Architecture group project. Instead of fixed-price classifieds, BidHub uses competitive bidding to determine fair market value — keeping the marketplace fresh, transparent, and engaging.

## Quick Links

| Page | Description |
|------|-------------|
| [Architecture & Tech Stack](Architecture-&-Tech-Stack) | System diagram, tech stack, database schema, branch strategy |
| [Architecture Overview](Architecture-Overview) | Microservices design and service communication |
| [Database Schema](Database-Schema) | Per-service database schemas with ER diagrams |
| [Setup Guide](Setup-Guide) | Prerequisites, clone instructions, running locally |
| [API Documentation](API-Documentation) | All REST endpoints grouped by domain |
| [Meeting Notes & Sprint Planning](Meeting-Notes-&-Sprint-Planning) | Sprint tasks, meeting minutes, planning |

## Team

| # | Name | Student ID | Role |
|---|------|------------|------|
| 1 | Mykola Vaskevych | 22372199 | Full Stack Dev & QA |
| 2 | Xunze Tan | 24247472 | Leader & Full Stack Dev |
| 3 | Zitao Zhang | 24247464 | Full Stack Dev |
| 4 | Zihan Zhuo | 24247456 | Frontend Dev |
| 5 | Oliver Fitgerald | 22365958 | Full Stack Dev |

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
