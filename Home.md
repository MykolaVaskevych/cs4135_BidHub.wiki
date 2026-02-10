# Auction Platform for CS4135 Project

## Introduction

This is a online auction platform built with React and Spring Boot microservices. Sellers can list items with timed auctions, bidders compete in real-time, and the platform automatically handles settlement when auctions close.

## Key Features

- User registration and login with JWT authentication
- Sellers can create auction listings with starting price, reserve price, and buy-now option
- Real-time bidding with anti-sniping protection
- Automatic order creation when auctions end
- Event-driven notifications
- Admin dashboard for managing users, items, and categories

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React 19 |
| Backend | Spring Boot 3, Spring Cloud Gateway |
| Database | PostgreSQL 18 (one per service) |
| Messaging | RabbitMQ |
| Auth | JWT + Spring Security |
| Infrastructure | Docker Compose |

## Services Overview

| Service | What it does |
|---------|-------------|
| API Gateway | Routes all requests, validates JWT tokens |
| User Service | Handles registration, login, profiles, and roles |
| Catalog Service | Manages item listings, categories, and search |
| Auction Service | Handles bidding logic, real-time updates, anti-sniping |
| Order Service | Creates orders after auctions end, manages order lifecycle |
| Payment Service | Simulates payment |
| Notification Service | Sends notifications based on auction events |

## Wiki Navigation

- [Application Scenario](Application-Scenario) - Project background and context
- [Requirements](Requirements) - Functional and non-functional requirements
- [Team & Roles](Team-and-Roles) - Who does what
- [Development Guidelines](Development-Guidelines) - Branch strategy, commit rules
- [Architecture Overview](Architecture-Overview) - System design and diagrams
- [Database Schema](Database-Schema) - Table structures per service
- [API Design](API-Design) - Endpoints and DTOs
- [Event Design](Event-Design) - RabbitMQ events and flows