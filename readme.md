# Airline Booking System - Backend

A comprehensive microservices-based airline booking system built with Node.js and Express, designed to handle high-volume flight searches and bookings with reliability and scalability.

## 📋 Table of Contents
- [Overview](#overview)
- [System Architecture](#system-architecture)
- [Non-Functional Requirements](#non-functional-requirements)
- [Services](#services)
- [Backend Code Structure](#backend-code-structure)
- [Getting Started](#getting-started)
- [Technologies Used](#technologies-used)

## 🎯 Overview

This airline booking system is designed as a distributed microservices architecture to handle:
- High-volume flight searches (more than standard bookings)
- Scalable booking management 
- Reliable payment processing
- Auto-scaling capabilities for 3x traffic spikes

## 🏗️ System Architecture

### Service Flow Diagram
![Service Architecture](./Flow.png)

The system follows a microservices architecture with the following components:

**Client Side:**
- Mobile Frontend
- Web Frontend

**Middle End:**
- Load Balancer
- API Gateway
- Orchestrator (acting as Proxy Network)

**Backend Services:**
- Search Service
- Booking Service
- Notification Service

**Infrastructure:**
- Message Queues (Pub/Sub pattern)

### Backend Code Structure
![Code Structure](./Backend-Strucuture-Flow.png)


## 📊 Non-Functional Requirements

- **Search Optimization**: Expect more flight searches than bookings
- **Reliability**: High system reliability for booking operations
- **User Capacity**: Support for multiple total users
- **Booking Volume**: Can Handle 1,00,000 bookings per quarter
- **Peak Load**: Process up to 100 bookings per day during peak times
- **Payment Integrity**: Ensure payment process cannot be altered mid-transaction
- **Auto-Scaling**: System must auto-scale to handle 3x traffic increases

## 🚀 Services

### 1. API Gateway
**Repository**: [[Link to API Gateway Repo](https://github.com/Tushar7436/API-Gateway)]

The entry point for all client requests, handling:
- Request routing to appropriate microservices
- Authentication and authorization
- Rate limiting and throttling
- Added Proxy 
- Request/response transformation

### 2. Search Service
**Repository**: [[Link to Flight Service Repo](https://github.com/Tushar7436/Flight-Service)]

Handles flight search operations:
- Flight availability queries
- Search filters (price, time, airline, etc.)
- Real-time flight data
- Optimized for high-volume read operations

### 3. Booking Service
**Repository**: [[Link to Booking Service Repo](https://github.com/Tushar7436/Flight-Booking-Service)]

Manages the booking lifecycle:
- Booking creation and management
- Payment processing integration
- Seat reservation
- Booking confirmation
- Publishes events to message queues

### 4. Notification Service
**Repository**: [[Link to Notification Service Repo](https://github.com/Tushar7436/Airline-Notification-Service)]

Handles all user communications:
- Booking confirmations
- Payment receipts
- Flight updates and alerts
- Email and SMS notifications
- Subscribes to message queue events

## 🛠️ Backend Code Structure

Each service follows a consistent layered architecture:

### Layers:
1. **Routes** (`/routes`): API endpoint definitions with versioning (v1, v2)
2. **Middleware** (`/middleware`): Authentication, validation, error handling
3. **Controllers** (`/controllers`): Request/response handling and validation
4. **Services** (`/services`): Business logic implementation
5. **Repositories** (`/repositories`): Data access layer
6. **Models** (`/models`): Database schema definitions
7. **Migrations** (`/migrations`): Database version control

### Key Features:
- **API Versioning**: Support for multiple API versions (v1, v2)
- **Separation of Concerns**: Clear separation between layers
- **Dependency Injection**: Loose coupling between components
- **Error Handling**: Centralized error handling middleware

## 🚦 Getting Started

### Prerequisites
- Node.js (v14 or higher)
- MySQL/PostgreSQL
- Redis (for caching)
- Message Queue (RabbitMQ/Apache Kafka)

### Installation

1. Clone the repositories:
```bash
# Clone all service repositories
git clone https://github.com/Tushar7436/API-Gateway
git clone https://github.com/Tushar7436/Flight-Service
git clone https://github.com/Tushar7436/Flight-Booking-Service
git clone https://github.com/Tushar7436/Airline-Notification-Service
```

2. Install dependencies for each service:
```bash
cd [service-name]
npm install
```

3. Set up environment variables:
```bash
cp .env.example .env
# Configure your environment variables
```

4. Run database migrations:
```bash
npm run migrate
```

5. Start the services:
```bash
npm start
```


## 💻 Technologies Used

- **Runtime**: Node.js
- **Framework**: Express.js
- **Database**: MySQL
- **ORM**: Sequelize
- **Message Queue**: RabbitMQ
- **Authentication**: JWT
