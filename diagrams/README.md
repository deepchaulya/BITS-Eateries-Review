# Class Diagrams - Mess Review System

This directory contains comprehensive class diagrams and architecture documentation for the Mess Review System project.

## Overview

The Mess Review System is a full-stack web application built with:
- **Backend**: Java 17, Spring Boot 3.2.0, Spring Security, JPA/Hibernate
- **Frontend**: React 19.2.0, React Router, Axios, Tailwind CSS
- **Database**: PostgreSQL/MySQL

## Diagram Files

### 1. Entity Class Diagram
**File**: `1-entity-class-diagram.md`

Shows the core domain model with all entities and their relationships:
- User, Outlet, FoodItem, Rating, Complaint entities
- Enumerations (Role, OutletType)
- Entity relationships (One-to-Many, Many-to-One)
- JPA mapping annotations explained

**Use this to understand**:
- Database schema
- Entity relationships
- Domain model structure

### 2. Backend Architecture Diagram
**File**: `2-backend-architecture-diagram.md`

Complete layered architecture of the Spring Boot backend:
- Controller layer (REST API endpoints)
- Service layer (Business logic)
- Repository layer (Data access)
- DTO layer (Data transfer objects)
- Dependencies between layers

**Use this to understand**:
- Backend code organization
- Layer responsibilities
- Service dependencies
- Request/response flow

### 3. Security Class Diagram
**File**: `3-security-class-diagram.md`

Detailed security implementation:
- JWT authentication components
- OAuth2 integration
- Spring Security configuration
- Custom UserDetails implementation
- Authentication/Authorization flow

**Use this to understand**:
- How authentication works
- JWT token generation/validation
- OAuth2 login flow
- Role-based access control

### 4. Frontend Component Diagram
**File**: `4-frontend-component-diagram.md`

React application structure:
- Page components
- Reusable UI components
- Context API (state management)
- API service layer
- Component hierarchy
- Data flow patterns

**Use this to understand**:
- Frontend architecture
- Component relationships
- State management
- API integration

### 5. Full System Architecture
**File**: `5-full-system-architecture.md`

Complete system overview:
- Frontend + Backend integration
- Request/response flow
- Technology stack
- API endpoints summary
- Deployment architecture

**Use this to understand**:
- How frontend and backend communicate
- End-to-end request flow
- System deployment
- Overall architecture

## Viewing the Diagrams

### Method 1: GitHub (Recommended)
Upload these files to GitHub. GitHub automatically renders Mermaid diagrams in Markdown files.

### Method 2: VS Code
Install the "Markdown Preview Mermaid Support" extension:
1. Open VS Code
2. Install extension: `bierner.markdown-mermaid`
3. Open any `.md` file
4. Press `Ctrl+Shift+V` (or `Cmd+Shift+V` on Mac) for preview

### Method 3: Online Mermaid Editor
1. Visit https://mermaid.live/
2. Copy the mermaid code block content
3. Paste into the editor
4. View and export as image

### Method 4: IntelliJ IDEA / WebStorm
These IDEs have built-in Mermaid support in Markdown preview.

## Diagram Syntax

All diagrams use [Mermaid](https://mermaid.js.org/) syntax, a text-based diagramming tool that creates diagrams from markdown-like text.

### Mermaid Diagram Types Used:

1. **Class Diagrams** (`classDiagram`):
   - Shows classes, attributes, methods
   - Relationships: inheritance (`--|>`), composition (`-->`), dependency (`..>`)
   - Used in diagrams 1, 2, 3, 4

2. **Flow Charts** (`graph TB`):
   - Shows system flow and architecture
   - Used in diagram 5

## Quick Reference

### Entity Relationships
```
User 1 ──── * Rating
User 1 ──── * Complaint
Outlet 1 ──── * FoodItem
Outlet 1 ──── * Rating
FoodItem 1 ──── * Rating
```

### Backend Layers
```
Controller → Service → Repository → Entity → Database
     ↓          ↓
   DTOs     Business Logic
```

### Frontend Flow
```
UI Component → Service → Axios → Backend API
      ↑                              ↓
   State Update ←──────────── Response
```

### Authentication Flow
```
Login → JWT Token → Store in Context → Include in API Headers
```

## Project Statistics

- **Backend Classes**: 38 Java classes
  - 7 Entities (5 classes + 2 enums)
  - 4 Controllers
  - 4 Services
  - 5 Repositories
  - 8 DTOs
  - 6 Security classes
  - 4 Configuration classes

- **Frontend Components**: 14 JavaScript files
  - 6 Page components
  - 2 Reusable components
  - 1 Context provider
  - 5 Service modules

## Architecture Patterns Used

1. **Layered Architecture**: Clear separation between presentation, business, and data layers
2. **Repository Pattern**: Data access abstraction
3. **DTO Pattern**: Separation of API contract from domain model
4. **Dependency Injection**: Spring IoC container
5. **MVC Pattern**: Model-View-Controller in Spring
6. **Context API**: React state management
7. **Service Layer**: Business logic encapsulation

## API Endpoints

### Public Endpoints
- `POST /api/auth/signup`
- `POST /api/auth/signin`

### Authenticated Endpoints
- `GET /api/outlets`
- `POST /api/ratings`
- `POST /api/complaints`

### Admin-Only Endpoints
- `POST /api/outlets`
- `GET /api/complaints/all`
- `PUT /api/complaints/resolve/{id}`

## Database Schema

### Tables:
- `users` - User accounts
- `outlets` - Mess/Restaurant outlets
- `food_items` - Food items in outlets
- `ratings` - User ratings for outlets/food items
- `complaints` - User complaints about outlets

### Relationships:
- Users can create multiple ratings and complaints
- Outlets contain multiple food items
- Ratings can be for outlets OR food items
- All relationships maintained with foreign keys

## Security Features

1. **JWT Authentication**: Stateless token-based auth
2. **OAuth2 Integration**: Google login support
3. **Password Encryption**: BCrypt hashing
4. **Role-Based Access**: STUDENT and ADMIN roles
5. **CORS Configuration**: Cross-origin support for frontend

## Technologies

### Backend
- Java 17
- Spring Boot 3.2.0
- Spring Security 6.x
- Spring Data JPA
- Hibernate ORM
- JWT (io.jsonwebtoken)
- Lombok
- Maven

### Frontend
- React 19.2.0
- React Router DOM 7.1.3
- Axios 1.7.9
- Tailwind CSS 3.4.17

### Database
- PostgreSQL or MySQL
- JDBC driver

## Contributing

When making changes to the project:
1. Update relevant diagrams to reflect code changes
2. Keep diagrams in sync with implementation
3. Add new diagrams for new major features
4. Document architectural decisions

## Additional Resources

- [Mermaid Documentation](https://mermaid.js.org/)
- [Spring Boot Documentation](https://spring.io/projects/spring-boot)
- [React Documentation](https://react.dev/)
- [Spring Security Reference](https://docs.spring.io/spring-security/reference/)

---

Generated: 2025-11-14
Project: BITS Pilani Mess Review System
