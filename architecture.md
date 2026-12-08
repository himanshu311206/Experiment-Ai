# MarketPulse — High-Level System Architecture

## 1. Overview

MarketPulse is a MERN-stack B2B sales and marketing intelligence application. It brings together company and contact management, lead tracking, website visitor activity, buying-intent scoring, marketing campaigns, analytics, and task notifications.

The system is organized into four layers:

1. **Clients & Entry Points** — users interact through the React web application, while a demo ERP website sends visitor activity.
2. **Application & API Layer** — a Node.js and Express.js backend exposes REST APIs, with JWT-based authentication and role-based access control.
3. **Core Business Services** — business modules process accounts, leads, visitor activity, intent scores, campaigns, analytics, and notifications.
4. **Data & Real-Time Infrastructure** — MongoDB stores application data, Socket.IO supports live updates, and file/environment services handle uploads and configuration.

## 2. Architecture Diagram

```mermaid
flowchart TB
  subgraph Clients["Clients & Entry Points"]
    Users["Sales / Marketing / Admin Users"]
    React["React.js Web Application"]
    Demo["Demo ERP Website<br/>Visitor activity tracking script"]
    Users --> React
    Demo --> React
  end

  subgraph API["Application & API Layer"]
    Node["Node.js + Express.js<br/>Backend application server"]
    Gateway["REST API Gateway<br/>Routes, Controllers, Validation"]
    Auth["JWT Authentication<br/>bcrypt, Protected APIs"]
    RBAC["Role-Based Access Control<br/>Admin, Sales, Marketing"]
    React --> Gateway
    React --> Node
    Gateway --> Auth --> RBAC
  end

  subgraph Services["Core Business Services"]
    Accounts["Company & Account Management"]
    Leads["Contact & Lead Management"]
    Tracking["Website Activity Tracking"]
    Intent["Buying Intent Scoring Engine"]
    Campaigns["Marketing Campaign Management"]
    Analytics["Analytics & Reporting"]
    Tasks["Tasks & Notifications"]
    Accounts --> Leads
    Leads --> Tracking
    Tracking --> Intent
    Leads --> Campaigns
    Leads --> Analytics
    Leads --> Tasks
    Intent --> Campaigns
    Intent --> Tasks
  end

  subgraph Infra["Data & Real-Time Infrastructure"]
    Mongo[("MongoDB Database")]
    Socket["Socket.IO Real-Time Layer"]
    Files["File & Environment Services<br/>Multer uploads, .env, Config"]
  end

  Node --> Accounts
  RBAC --> Accounts
  RBAC --> Leads
  RBAC --> Campaigns
  Demo --> Tracking
  Accounts --> Mongo
  Leads --> Mongo
  Tracking --> Mongo
  Intent --> Mongo
  Campaigns --> Mongo
  Analytics --> Mongo
  Tasks --> Mongo
  Tasks --> Socket
  Campaigns --> Files
  Node --> Files
```

*The diagram is a high-level representation of the components and relationships shown in the supplied architecture reference. It is not an API-level or deployment diagram.*

## 3. Clients & Entry Points

### React.js Web Application

The React application is the primary user interface. It provides:

- Dashboard views
- CRM workflows
- Marketing campaign interface

The intended users are sales, marketing, and administrator roles.

### Demo ERP Website

A demo ERP website includes a visitor activity tracking script. The script supplies website activity signals to the MarketPulse application for tracking and intent analysis.

## 4. Application & API Layer

### Node.js and Express.js

The backend application server is built with Node.js and Express.js. It hosts the server-side application logic and connects incoming requests to the business services.

### REST API Gateway

The REST API gateway is responsible for:

- Routing requests
- Invoking controllers
- Validating incoming data

### JWT Authentication

JWT authentication protects APIs that require a signed-in user. The architecture reference also identifies bcrypt as part of the authentication/security setup.

### Role-Based Access Control

Access is organized around three roles:

- **Admin**
- **Sales**
- **Marketing**

Role-based access control determines which protected application capabilities are available to each role.

## 5. Core Business Services

### Company & Account Management

Manages company profiles and supports searching and filtering company/account information.

### Contact & Lead Management

Manages contacts, the lead pipeline, and lead assignment.

### Website Activity Tracking

Tracks website interactions, including:

- Page visits
- Downloads
- Enquiries

These activity signals are used by the buying-intent scoring capability.

### Buying Intent Scoring Engine

Evaluates visitor activity using a rules-based scoring approach. The reference diagram identifies a score range of **0–100** and an intent level.

### Marketing Campaign Management

Supports audience targeting and campaign metrics.

### Analytics & Reporting

Provides KPI and chart-based reporting. The reference identifies MongoDB aggregation as part of the reporting capability.

### Tasks & Notifications

Supports follow-ups, alerts, and task-related updates. Socket.IO is shown as the real-time technology for task and lead updates.

## 6. Data & Real-Time Infrastructure

### MongoDB Database

MongoDB is the primary data store shown in the architecture. The diagram identifies the following collections or data groups:

- Users
- Companies
- Contacts
- Leads
- Activities
- Campaigns
- CampaignAccounts
- Tasks
- Notifications

The architecture also labels the database area with website-session and intent-related data. The exact collection names and schemas for those items are not specified in the reference.

### Socket.IO Real-Time Layer

Socket.IO provides live updates for notifications and task/lead updates.

### File & Environment Services

This layer covers:

- Multer-based file uploads
- Environment variables in `.env`
- Application configuration

## 7. End-to-End Request and Data Flow

The high-level application flow is:

**User → React UI → Express REST APIs → Business Services → MongoDB**

A typical interaction follows these steps:

1. A sales, marketing, or admin user works in the React application.
2. The frontend sends a request to the backend REST API layer.
3. The API routes and controllers validate and route the request.
4. Authentication and role-based access checks protect the relevant operations.
5. The appropriate business service performs the requested operation.
6. Application data is read from or written to MongoDB.
7. Where applicable, Socket.IO delivers live task, lead, or notification updates.

For website intelligence, the demo ERP tracking script supplies visitor activity. The Website Activity Tracking service records the activity, and the Buying Intent Scoring Engine evaluates it using configured rules.

## 8. Technology Summary

| Area | Technology / Approach |
|---|---|
| Frontend | React.js |
| Backend | Node.js, Express.js |
| API style | REST APIs |
| Authentication | JWT |
| Password security | bcrypt |
| Authorization | Role-based access control |
| Database | MongoDB |
| Reporting | MongoDB aggregation |
| Real-time updates | Socket.IO |
| File uploads | Multer |
| Configuration | Environment variables and config |

## 9. Scope Notes

This document captures the high-level architecture shown in the supplied MarketPulse diagram. It does not define details that are not visible in that reference, such as API endpoint names, request/response schemas, database field definitions, deployment topology, hosting provider, infrastructure sizing, or exact scoring rules.
