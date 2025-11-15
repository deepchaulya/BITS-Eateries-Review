# Full System Architecture Diagram

This diagram shows the complete system architecture including both frontend and backend components.

```mermaid
graph TB
    subgraph "Client Browser"
        UI[React Application]
        AuthCtx[Auth Context]
        Services[API Services]
    end

    subgraph "Frontend Components"
        Pages[Pages<br/>SignIn, SignUp, Dashboard<br/>Outlets, OutletDetails<br/>AdminComplaints]
        Components[Reusable Components<br/>ProtectedRoute<br/>StarRating]
    end

    subgraph "API Layer"
        Axios[Axios HTTP Client<br/>JWT Interceptor]
    end

    subgraph "Spring Boot Backend"
        subgraph "Controller Layer"
            AuthCtrl[Auth Controller]
            OutletCtrl[Outlet Controller]
            RatingCtrl[Rating Controller]
            ComplaintCtrl[Complaint Controller]
        end

        subgraph "Security Layer"
            JwtFilter[JWT Auth Filter]
            SecurityConfig[Security Config]
            OAuth2Handler[OAuth2 Handler]
        end

        subgraph "Service Layer"
            AuthSvc[Auth Service]
            OutletSvc[Outlet Service]
            RatingSvc[Rating Service]
            ComplaintSvc[Complaint Service]
        end

        subgraph "Repository Layer"
            UserRepo[User Repository]
            OutletRepo[Outlet Repository]
            FoodItemRepo[FoodItem Repository]
            RatingRepo[Rating Repository]
            ComplaintRepo[Complaint Repository]
        end

        subgraph "Domain Layer"
            User[User Entity]
            Outlet[Outlet Entity]
            FoodItem[FoodItem Entity]
            Rating[Rating Entity]
            Complaint[Complaint Entity]
        end
    end

    subgraph "Database"
        DB[(PostgreSQL/MySQL<br/>JPA/Hibernate)]
    end

    subgraph "External Services"
        OAuth2[Google OAuth2]
    end

    %% Frontend Flow
    UI --> Pages
    UI --> Components
    Pages --> AuthCtx
    Pages --> Services
    Services --> Axios

    %% HTTP Requests
    Axios -->|HTTP + JWT| JwtFilter

    %% Security Flow
    JwtFilter --> SecurityConfig
    SecurityConfig --> AuthCtrl
    SecurityConfig --> OutletCtrl
    SecurityConfig --> RatingCtrl
    SecurityConfig --> ComplaintCtrl

    %% OAuth2 Flow
    OAuth2 -->|OAuth2 Callback| OAuth2Handler
    OAuth2Handler --> UserRepo

    %% Controller to Service
    AuthCtrl --> AuthSvc
    OutletCtrl --> OutletSvc
    RatingCtrl --> RatingSvc
    ComplaintCtrl --> ComplaintSvc

    %% Service to Repository
    AuthSvc --> UserRepo
    OutletSvc --> OutletRepo
    RatingSvc --> RatingRepo
    RatingSvc --> OutletRepo
    RatingSvc --> FoodItemRepo
    ComplaintSvc --> ComplaintRepo

    %% Repository to Entity
    UserRepo --> User
    OutletRepo --> Outlet
    FoodItemRepo --> FoodItem
    RatingRepo --> Rating
    ComplaintRepo --> Complaint

    %% Database
    User --> DB
    Outlet --> DB
    FoodItem --> DB
    Rating --> DB
    Complaint --> DB

    %% Styling
    classDef frontend fill:#61dafb,stroke:#333,stroke-width:2px,color:#000
    classDef backend fill:#6db33f,stroke:#333,stroke-width:2px,color:#000
    classDef security fill:#ffa500,stroke:#333,stroke-width:2px,color:#000
    classDef database fill:#336791,stroke:#333,stroke-width:2px,color:#fff
    classDef external fill:#ea4335,stroke:#333,stroke-width:2px,color:#fff

    class UI,Pages,Components,AuthCtx,Services,Axios frontend
    class AuthCtrl,OutletCtrl,RatingCtrl,ComplaintCtrl,AuthSvc,OutletSvc,RatingSvc,ComplaintSvc,UserRepo,OutletRepo,FoodItemRepo,RatingRepo,ComplaintRepo,User,Outlet,FoodItem,Rating,Complaint backend
    class JwtFilter,SecurityConfig,OAuth2Handler security
    class DB database
    class OAuth2 external
```

## System Architecture Overview

### Frontend (React)
**Technology**: React 19.2.0, React Router, Axios, Tailwind CSS

**Components**:
- Single Page Application (SPA)
- Context API for state management
- Protected routes for authentication
- API service layer for backend communication

**Key Features**:
- User authentication (JWT + OAuth2)
- Browse outlets and food items
- Submit ratings and reviews
- File complaints
- Admin complaint management

### Backend (Spring Boot)
**Technology**: Java 17, Spring Boot 3.2.0, Spring Security, JPA/Hibernate

**Architecture**: Layered architecture with clear separation of concerns

**Layers**:
1. **Controller Layer**: REST API endpoints
2. **Security Layer**: JWT authentication, OAuth2 integration
3. **Service Layer**: Business logic
4. **Repository Layer**: Data access (Spring Data JPA)
5. **Domain Layer**: Entity models

**Key Features**:
- RESTful API design
- JWT-based authentication
- OAuth2 Google login
- Role-based access control (STUDENT/ADMIN)
- CORS configuration for frontend

### Database
**Technology**: PostgreSQL/MySQL (configurable)

**ORM**: JPA/Hibernate

**Entities**:
- Users (with roles)
- Outlets (Mess/Restaurant)
- Food Items
- Ratings
- Complaints

### Security
**Authentication**:
- JWT (JSON Web Tokens)
- OAuth2 (Google)

**Authorization**:
- Role-based access control
- Method-level security
- Protected endpoints

## Request Flow Examples

### 1. User Login (JWT)
```
User enters credentials
    ↓
SignIn page → authService.signIn()
    ↓
Axios POST /api/auth/signin
    ↓
AuthController.signIn()
    ↓
AuthService validates credentials
    ↓
JwtUtil generates token
    ↓
Return AuthResponse with token
    ↓
AuthContext stores token
    ↓
Navigate to Dashboard
```

### 2. Create Rating
```
User submits rating form
    ↓
OutletDetails page → ratingService.createRating()
    ↓
Axios POST /api/ratings (with JWT header)
    ↓
JwtAuthenticationFilter validates token
    ↓
RatingController.createRating()
    ↓
RatingService processes rating
    ↓
Save to RatingRepository
    ↓
Update outlet/food item average rating
    ↓
Return RatingResponse
    ↓
UI refreshes with new rating
```

### 3. Admin Resolves Complaint
```
Admin clicks resolve button
    ↓
AdminComplaints page → complaintService.resolveComplaint()
    ↓
Axios PUT /api/complaints/resolve/{id} (with JWT)
    ↓
JwtAuthenticationFilter validates token
    ↓
SecurityConfig checks ADMIN role
    ↓
ComplaintController.resolveComplaint()
    ↓
ComplaintService updates complaint
    ↓
Save to ComplaintRepository
    ↓
Return updated ComplaintResponse
    ↓
UI updates complaint status
```

## Technology Stack Summary

### Frontend
- React 19.2.0
- React Router DOM 7.1.3
- Axios 1.7.9
- Tailwind CSS 3.4.17
- Context API

### Backend
- Java 17
- Spring Boot 3.2.0
- Spring Security
- Spring Data JPA
- JWT (io.jsonwebtoken)
- OAuth2 Client
- Lombok
- Maven

### Database
- PostgreSQL or MySQL
- Hibernate ORM

### Development Tools
- Maven (backend build)
- npm (frontend build)
- Git (version control)

## Deployment Architecture
```
┌─────────────────┐
│  React Build    │ → Static files (HTML, CSS, JS)
│  (npm build)    │ → Served by web server or CDN
└─────────────────┘

┌─────────────────┐
│  Spring Boot    │ → JAR file
│  (mvn package)  │ → Runs on JVM (Port 8080)
└─────────────────┘

┌─────────────────┐
│  Database       │ → PostgreSQL/MySQL instance
│                 │ → Network accessible
└─────────────────┘
```

## API Endpoints Summary

### Authentication
- POST `/api/auth/signup` - Register new user
- POST `/api/auth/signin` - Login user
- GET `/api/auth/me` - Get current user

### Outlets
- GET `/api/outlets` - Get all outlets
- GET `/api/outlets/{id}` - Get outlet by ID
- POST `/api/outlets` - Create outlet (ADMIN)
- PUT `/api/outlets/{id}` - Update outlet (ADMIN)
- DELETE `/api/outlets/{id}` - Delete outlet (ADMIN)
- POST `/api/outlets/{id}/fooditems` - Add food item (ADMIN)

### Ratings
- POST `/api/ratings` - Create rating
- GET `/api/ratings/outlet/{id}` - Get ratings for outlet
- GET `/api/ratings/fooditem/{id}` - Get ratings for food item
- GET `/api/ratings/user` - Get user's ratings

### Complaints
- POST `/api/complaints` - Create complaint
- GET `/api/complaints/user` - Get user's complaints
- GET `/api/complaints/outlet/{id}` - Get complaints for outlet
- GET `/api/complaints/all` - Get all complaints (ADMIN)
- PUT `/api/complaints/resolve/{id}` - Resolve complaint (ADMIN)
