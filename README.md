# LogiTrack: Full-Stack Enterprise Fleet & Resource Management System

LogiTrack is a modern, scalable enterprise web application designed to handle real-time logistical tracking, fleet operations, resource scheduling, and role-based access management. The platform features a decoupled architecture optimized for data consistency, security, and responsive administrative insights.

---

## 🛠️ Tech Stack

* **Backend:** Java 21, Spring Boot 3.x, Spring Security (JWT)
* **Frontend:** React.js 18, Vite, Tailwind CSS
* **Database:** PostgreSQL, SQL
* **Cloud & Deployment:** Docker, AWS (Amazon Web Services), Render

---

## 🚀 Key Modules & Architecture

### 1. Robust Java Backend & RESTful API
* Designed a secure, decoupled REST API using **Java 21** and **Spring Boot 3.x** to handle enterprise resource scheduling and logistics telematics.
* Implemented stateless **JWT (JSON Web Tokens)** authentication and Authorization via **Spring Security** to enforce role-based access control (Admin, Dispatcher, Driver).
* Followed **Object-Oriented Programming (OOPs)** design patterns to establish clean, modular controller-service-repository layers.

### 2. Optimized Relational Database Layer
* Architected a normalized schema in **PostgreSQL** to efficiently track and maintain live operational data, user credentials, and asset logs.
* Utilized **SQL** query optimization, precise table joins, and indexing to process incoming location histories and operational status updates cleanly.
* Managed persistent database state mappings seamlessly via Spring Data JPA / Hibernate.

### 3. Modern React Frontend & Cloud Readiness
* Engineered a responsive administrative dashboard using **React.js** built with Vite for optimal rendering and local state tracking.
* Integrated global state management configurations to stream seamless operational feeds and metrics visualizations.
* Configured containerization parameters via **Docker** to ensure structured deployment readiness across **AWS** and cloud environments like **Render**.

---

## 📂 System Architecture Overview

```text
├── logitrack-backend/       # Java Spring Boot 3.x Source Code
│   ├── src/main/java/       # Controllers, Services, Models, Security Config
│   └── src/main/resources/  # Application configurations & database properties
├── logitrack-frontend/      # React.js (Vite) Single Page Application
│   ├── src/components/      # UI Elements (Dashboard, Maps, Tables)
│   └── src/context/         # Global State & Authentication Handlers
└── README.md                # Project Documentation
