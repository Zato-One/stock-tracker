# StockTracker

---
## 🚧 Project Status: **IN DEVELOPMENT** (Early Stage - ~5% Complete)

This project is currently in **initial development phase**. Basic infrastructure is set up, but most features are not yet implemented.

### ✅ Completed
- Spring Boot application setup with Maven
- Database configuration (PostgreSQL)
- Swagger/OpenAPI integration
- Project documentation (requirements, ER diagram, class diagram, use case diagram)
- Basic entity: `Supplier` with repository

### 🚧 In Progress / Not Yet Implemented
- **Core Entities**: Product, StockMovement, User, AuditLog, NotificationRecipient
- **API Layer**: REST controllers and DTOs
- **Business Logic**: Services for inventory, transactions, suppliers
- **Security**: JWT authentication, role-based access control
- **Frontend**: React application
- **Features**: All main features (inventory management, stock transactions, reporting, notifications)
- **Deployment**: Docker configuration

### 📋 Next Steps
1. Complete domain model (all entities and repositories)
2. Implement REST API endpoints
3. Add security layer with JWT
4. Build React frontend
5. Create Docker deployment setup

---

## Overview
StockTracker is a simple warehouse inventory management system designed to help businesses efficiently track their stock levels, monitor transactions, and optimize inventory control. The system provides RESTful API endpoints and a user-friendly web interface for managing inventory. This project is created purely for educational purposes, aimed at experimenting with and demonstrating various technologies.

## Features
- Product management (add, update, delete products)
- Inventory tracking (stock levels, low stock alerts)
- Purchase order management
- Sales and transaction history
- Role-based access control (admin, warehouse staff, viewer)
- Reporting and analytics
- REST API for integrations
- Dockerized deployment

## Technologies Used
- **Backend:** Java, Spring Boot, Hibernate
- **Frontend:** React
- **Database:** PostgreSQL
- **Containerization:** Docker
- **Version Control:** Git
- **Build Tool:** Maven
- **Authentication:** Spring Security (JWT-based authentication)
- **API documentation:** OpenAPI (Swagger)
- **Diagrams & Documentation:** Mermaid/PlantUML, UML
