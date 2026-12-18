# Production Microservice NestJS

A production-ready microservices architecture built with **NestJS** and **TypeScript**, featuring an HTTP API Gateway communicating with domain microservices over **TCP transport**, containerized with **Docker** and **Docker Compose**.

![NestJS](https://img.shields.io/badge/NestJS-10.x-E0234E?style=flat-square&logo=nestjs)
![TypeScript](https://img.shields.io/badge/TypeScript-5.x-3178C6?style=flat-square&logo=typescript)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=flat-square&logo=docker)
![Transport](https://img.shields.io/badge/Transport-TCP-4B5563?style=flat-square)
![License](https://img.shields.io/badge/License-UNLICENSED-lightgrey?style=flat-square)

---

## Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Services](#services)
- [Features](#features)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Environment Variables](#environment-variables)
- [Getting Started](#getting-started)
  - [Installation](#installation)
  - [Development Mode](#development-mode)
  - [Production Mode](#production-mode)
  - [Docker Compose](#docker-compose)
- [API Reference](#api-reference)
  - [Health Check](#health-check)
  - [Users API](#users-api)
  - [Stores & Products API](#stores--products-api)
  - [Error Response Format](#error-response-format)
- [TCP Microservice Contracts](#tcp-microservice-contracts)
- [Testing & Code Quality](#testing--code-quality)
- [Technology Stack](#technology-stack)
- [License](#license)

---

## Overview

**Prod-Microservice-Nest** separates client-facing HTTP concerns from domain-specific business logic using NestJS microservices:

- **API Gateway (`gateway`)**: Exposes versioned REST endpoints (`/api/v1`), validates payloads, orchestrates cross-service workflows, translates RPC errors into HTTP responses, and serves Swagger/OpenAPI documentation.
- **User Service (`user-service`)**: Manages user accounts, roles, email uniqueness, and user lifecycle events over TCP.
- **Store Service (`store-service`)**: Manages stores, product catalogs, SKU uniqueness, and inventory stock operations over TCP.

---

## Architecture

```mermaid
flowchart LR
    Client["HTTP Client / Swagger UI"] -->|"HTTP/REST :3000"| Gateway["API Gateway\n(gateway)"]
    Gateway -->|"TCP :3002\n@MessagePattern / @EventPattern"| UserSvc["User Service\n(user-service)"]
    Gateway -->|"TCP :3001\n@MessagePattern / @EventPattern"| StoreSvc["Store Service\n(store-service)"]
```

### Request Flow

1. Clients send REST requests to the **API Gateway** on port `3000`.
2. Global `ValidationPipe` validates and transforms incoming DTOs.
3. `LoggingInterceptor` attaches a correlation ID (`x-request-id`) and measures request latency.
4. The Gateway forwards commands/events to **User Service** (`3002`) or **Store Service** (`3001`) via `@nestjs/microservices` `ClientProxy` over TCP with timeout protection.
5. `RpcExceptionFilter` maps microservice RPC exceptions and timeouts into consistent HTTP error payloads.

---

## Services

| Service | Directory | Protocol | Port | Responsibility |
| :--- | :--- | :--- | :--- | :--- |
| **API Gateway** | `gateway/` | HTTP / REST | `3000` | Routing, DTO validation, Swagger docs, RPC orchestration, health aggregation |
| **Store Service** | `store-service/` | TCP | `3001` | Store management, product catalog, stock reservation |
| **User Service** | `user-service/` | TCP | `3002` | User CRUD, email uniqueness enforcement, user creation events |

---

## Features

### Core Microservices & Communication
- **TCP Inter-Service Transport**: Synchronous request-response (`@MessagePattern`) and asynchronous fire-and-forget events (`@EventPattern`).
- **Cross-Service Orchestration**: Store creation verifies the `ownerId` against `user-service` before persisting the store in `store-service`.
- **Full CRUD Domains**: Complete lifecycle endpoints and handlers for **Users**, **Stores**, and **Products** (including atomic stock reservation).

### Production Readiness & Reliability
- **Global Input Validation**: Strict DTO validation using `class-validator` and `class-transformer` (`whitelist`, `forbidNonWhitelisted`, `transform`).
- **Centralized Exception Handling**: Microservice `RpcException` payloads and TCP timeouts/unavailable errors cleanly map to standard HTTP status codes (`400`, `404`, `409`, `503`).
- **Health Aggregation**: `GET /health` reports gateway uptime and verifies live TCP connectivity and latency to both `user-service` and `store-service`.
- **Observability & Tracing**: Structured HTTP request logging with method, path, status code, duration, and `x-request-id` correlation headers.
- **RPC Timeout Protection**: Bounded TCP request timeouts prevent hanging gateway requests when a downstream service is unresponsive.
- **Graceful Shutdown & CORS**: Enabled shutdown hooks for clean connection draining and configurable CORS policy.
- **Interactive API Docs**: OpenAPI / Swagger UI available at `/api/docs`.
- **Environment Configuration**: Centralized configuration via `@nestjs/config` with sensible defaults for local and containerized runs.
- **Multi-Stage Docker Builds**: Optimized production images (`builder` + lightweight Alpine runtime) wired together with `docker-compose.yml`.

---

## Project Structure

```text
Prod-Microservice-Nest/
├── gateway/                     # HTTP API Gateway (Port 3000)
│   ├── src/
│   │   ├── common/              # Exception filters, interceptors, RPC helpers
│   │   ├── health/              # Health check controller & downstream probes
│   │   ├── stores/              # Store & Product REST controllers and DTOs
│   │   ├── users/               # User REST controller and DTOs
│   │   ├── app.module.ts
│   │   └── main.ts
│   ├── test/                    # E2E tests
│   ├── Dockerfile
│   └── package.json
├── user-service/                # User Microservice (TCP Port 3002)
│   ├── src/
│   │   ├── users/               # User entities, DTOs, controller, service
│   │   ├── app.controller.ts
│   │   ├── app.module.ts
│   │   ├── app.service.ts
│   │   └── main.ts
│   ├── test/                    # E2E tests
│   ├── Dockerfile
│   └── package.json
├── store-service/               # Store Microservice (TCP Port 3001)
│   ├── src/
│   │   ├── stores/              # Store & Product entities, DTOs, controller, service
│   │   ├── app.controller.ts
│   │   ├── app.module.ts
│   │   ├── app.service.ts
│   │   └── main.ts
│   ├── test/                    # E2E tests
│   ├── Dockerfile
│   └── package.json
├── docker-compose.yml           # Multi-container orchestration
└── README.md
```

---

## Prerequisites

- **Node.js** `v18+` (LTS `v20+` recommended)
- **npm** `v9+` or **yarn**
- **Docker** and **Docker Compose** (for containerized deployment)

---

## Environment Variables

Each service reads configuration from environment variables (or a local `.env` file) with safe defaults for local development:

| Service | Variable | Default | Description |
| :--- | :--- | :--- | :--- |
| `gateway` | `PORT` | `3000` | HTTP listening port |
| `gateway` | `HOST` | `0.0.0.0` | HTTP bind address |
| `gateway` | `USER_SERVICE_HOST` | `localhost` (`user-service` in Docker) | TCP host for `user-service` |
| `gateway` | `USER_SERVICE_PORT` | `3002` | TCP port for `user-service` |
| `gateway` | `STORE_SERVICE_HOST` | `localhost` (`store-service` in Docker) | TCP host for `store-service` |
| `gateway` | `STORE_SERVICE_PORT` | `3001` | TCP port for `store-service` |
| `gateway` | `RPC_TIMEOUT_MS` | `5000` | Timeout in ms for TCP RPC calls |
| `user-service` | `HOST` | `0.0.0.0` | TCP bind address |
| `user-service` | `PORT` | `3002` | TCP listening port |
| `store-service` | `HOST` | `0.0.0.0` | TCP bind address |
| `store-service` | `PORT` | `3001` | TCP listening port |

---

## Getting Started

### Installation

Install dependencies for each service:

```bash
cd gateway && npm install
cd ../user-service && npm install
cd ../store-service && npm install
```

### Development Mode

Start each service in watch mode in separate terminals (start `user-service` and `store-service` before or alongside `gateway`):

```bash
# Terminal 1 - User Service (TCP :3002)
cd user-service
npm run start:dev

# Terminal 2 - Store Service (TCP :3001)
cd store-service
npm run start:dev

# Terminal 3 - API Gateway (HTTP :3000)
cd gateway
npm run start:dev
```

Once running:
- **API Base URL**: `http://localhost:3000/api/v1`
- **Swagger Docs**: `http://localhost:3000/api/docs`
- **Health Check**: `http://localhost:3000/health`

### Production Mode

Build and start all services without Docker:

```bash
# Build all services
cd gateway && npm run build
cd ../user-service && npm run build
cd ../store-service && npm run build

# Run in production mode (separate terminals)
cd user-service && npm run start:prod
cd store-service && npm run start:prod
cd gateway && npm run start:prod
```

### Docker Compose

Build and launch the full stack inside the `microservices-network` bridge network:

```bash
# Build and start all containers in detached mode
docker-compose up -d --build

# Check container status
docker-compose ps

# Tail logs across all services
docker-compose logs -f

# Stop and remove containers
docker-compose down
```

---

## API Reference

All domain endpoints are prefixed with `/api/v1`. Interactive request testing is available at `/api/docs`.

### Health Check

| Method | Path | Description |
| :--- | :--- | :--- |
| `GET` | `/health` | Aggregates gateway uptime and downstream TCP status for `user-service` and `store-service` |

**Example Response (`200 OK`)**:

```json
{
  "status": "ok",
  "timestamp": "2025-12-12T21:30:00.000Z",
  "uptime": 42.18,
  "services": {
    "user-service": { "status": "up", "latencyMs": 3 },
    "store-service": { "status": "up", "latencyMs": 2 }
  }
}
```

---

### Users API

| Method | Path | Description |
| :--- | :--- | :--- |
| `GET` | `/api/v1/users` | List all users |
| `GET` | `/api/v1/users/:id` | Get a single user by ID |
| `POST` | `/api/v1/users` | Create a new user (validates DTO & unique email) |
| `PATCH` | `/api/v1/users/:id` | Partially update a user |
| `DELETE` | `/api/v1/users/:id` | Delete a user by ID |

**Create User Example**:

```bash
curl -X POST http://localhost:3000/api/v1/users \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Abdelrhman Mohsen",
    "email": "abdelrhman@example.com",
    "role": "seller"
  }'
```

**Response (`201 Created`)**:

```json
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "name": "Abdelrhman Mohsen",
  "email": "abdelrhman@example.com",
  "role": "seller",
  "isActive": true,
  "createdAt": "2025-12-12T21:31:00.000Z",
  "updatedAt": "2025-12-12T21:31:00.000Z"
}
```

---

### Stores & Products API

| Method | Path | Description |
| :--- | :--- | :--- |
| `GET` | `/api/v1/stores` | List all stores (supports optional `?ownerId=` filter) |
| `GET` | `/api/v1/stores/:id` | Get a store by ID |
| `POST` | `/api/v1/stores` | Create a store (verifies `ownerId` exists in `user-service`) |
| `PATCH` | `/api/v1/stores/:id` | Update store details |
| `DELETE` | `/api/v1/stores/:id` | Delete a store and its associated products |
| `GET` | `/api/v1/stores/:storeId/products` | List products belonging to a store |
| `POST` | `/api/v1/stores/:storeId/products` | Add a product to a store |
| `GET` | `/api/v1/products` | List all products across stores |
| `GET` | `/api/v1/products/:id` | Get a product by ID |
| `PATCH` | `/api/v1/products/:id` | Update product details or stock |
| `POST` | `/api/v1/products/:id/reserve` | Reserve product stock (`{ "quantity": number }`) |
| `DELETE` | `/api/v1/products/:id` | Delete a product by ID |

**Create Store Example**:

```bash
curl -X POST http://localhost:3000/api/v1/stores \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Tech Hub",
    "description": "Electronics and accessories store",
    "ownerId": "550e8400-e29b-41d4-a716-446655440000"
  }'
```

---

### Error Response Format

All validation, domain, and transport errors are normalized by the Gateway's global exception filter:

```json
{
  "statusCode": 404,
  "error": "Not Found",
  "message": "User with id \"...\" not found",
  "path": "/api/v1/users/...",
  "timestamp": "2025-12-12T21:35:00.000Z",
  "requestId": "9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d"
}
```

---

## TCP Microservice Contracts

### User Service (`3002`)

| Pattern Type | Pattern | Payload | Description |
| :--- | :--- | :--- | :--- |
| `@MessagePattern` | `{ cmd: 'HEALTH_CHECK' }` | `—` | Returns service health and uptime |
| `@MessagePattern` | `{ cmd: 'GET_ALL_USERS' }` | `—` | Returns all registered users |
| `@MessagePattern` | `{ cmd: 'GET_USER_BY_ID' }` | `{ id: string }` | Returns user or throws `404` RPC error |
| `@MessagePattern` | `{ cmd: 'CREATE_USER' }` | `CreateUserDto` | Creates user with unique email check (`409`) |
| `@MessagePattern` | `{ cmd: 'UPDATE_USER' }` | `{ id: string, data: UpdateUserDto }` | Updates user fields |
| `@MessagePattern` | `{ cmd: 'DELETE_USER' }` | `{ id: string }` | Deletes user by ID |
| `@EventPattern` | `'CREATE_USER'` | `CreateUserDto` | Asynchronous fire-and-forget user creation |

### Store Service (`3001`)

| Pattern Type | Pattern | Payload | Description |
| :--- | :--- | :--- | :--- |
| `@MessagePattern` | `{ cmd: 'HEALTH_CHECK' }` | `—` | Returns service health and uptime |
| `@MessagePattern` | `{ cmd: 'GET_ALL_STORES' }` | `{ ownerId?: string }` | Returns all stores, optionally filtered by owner |
| `@MessagePattern` | `{ cmd: 'GET_STORE_BY_ID' }` | `{ id: string }` | Returns store or throws `404` RPC error |
| `@MessagePattern` | `{ cmd: 'CREATE_STORE' }` | `CreateStoreDto` | Creates a new store |
| `@MessagePattern` | `{ cmd: 'UPDATE_STORE' }` | `{ id: string, data: UpdateStoreDto }` | Updates store metadata |
| `@MessagePattern` | `{ cmd: 'DELETE_STORE' }` | `{ id: string }` | Deletes a store and its products |
| `@MessagePattern` | `{ cmd: 'GET_ALL_PRODUCTS' }` | `—` | Lists all products |
| `@MessagePattern` | `{ cmd: 'GET_PRODUCTS_BY_STORE' }` | `{ storeId: string }` | Lists products for a given store |
| `@MessagePattern` | `{ cmd: 'GET_PRODUCT_BY_ID' }` | `{ id: string }` | Returns product or throws `404` RPC error |
| `@MessagePattern` | `{ cmd: 'CREATE_PRODUCT' }` | `{ storeId: string, data: CreateProductDto }` | Adds product to store (validates unique SKU) |
| `@MessagePattern` | `{ cmd: 'UPDATE_PRODUCT' }` | `{ id: string, data: UpdateProductDto }` | Updates product fields |
| `@MessagePattern` | `{ cmd: 'RESERVE_STOCK' }` | `{ id: string, quantity: number }` | Decrements stock or throws `409` if insufficient |
| `@MessagePattern` | `{ cmd: 'DELETE_PRODUCT' }` | `{ id: string }` | Deletes product by ID |

---

## Testing & Code Quality

Run unit tests, coverage, E2E tests, linting, and formatting inside each service directory (`gateway`, `user-service`, `store-service`):

```bash
# Unit tests
npm test

# Watch mode
npm run test:watch

# Coverage report
npm run test:cov

# End-to-end tests
npm run test:e2e

# ESLint & Prettier
npm run lint
npm run format
```

---

## Technology Stack

- **Framework**: NestJS (`@nestjs/core`, `@nestjs/microservices`, `@nestjs/config`, `@nestjs/swagger`)
- **Language**: TypeScript
- **Validation**: `class-validator`, `class-transformer`
- **Transport**: TCP (`Transport.TCP`) + RxJS
- **Containerization**: Docker & Docker Compose
- **Testing & Quality**: Jest, Supertest, ESLint, Prettier

---

## License

This project is licensed under **UNLICENSED**.
