# CRMaster

> A CRM platform with pipeline management, email sequences, and analytics

## ✨ Features
- User authentication with JWT
- CRUD operations for main resources
- RESTful API with proper status codes
- Database migrations and seed data
- Docker containerization

## 🧰 Tech Stack
FastAPI, React, Stripe, PostgreSQL

## 🏗️ Architecture
Backend service with FastAPI, frontend user interface, and database persistence

## 🚀 Quick Start

### Prerequisites
- Docker & Docker Compose
- SQLite / PostgreSQL

### Setup

```bash
# Clone the repository
git clone https://github.com/elitsuri/crmaster
cd crmaster

# Copy environment variables
cp .env.example .env
```

### Run

```bash
docker compose up --build
```
