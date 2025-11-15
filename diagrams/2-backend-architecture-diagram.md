# Backend Architecture - Layered Class Diagram

This diagram shows the complete backend architecture with all layers and their dependencies.

```mermaid
classDiagram
    %% Controller Layer
    class AuthController {
        -AuthService authService
        +signUp(SignUpRequest) ResponseEntity~AuthResponse~
        +signIn(SignInRequest) ResponseEntity~AuthResponse~
        +getCurrentUser() ResponseEntity~User~
    }

    class OutletController {
        -OutletService outletService
        -FoodItemRepository foodItemRepository
        +getAllOutlets() List~Outlet~
        +getOutletById(Long) Outlet
        +createOutlet(Outlet) Outlet
        +updateOutlet(Long, Outlet) Outlet
        +deleteOutlet(Long) void
        +addFoodItem(Long, FoodItem) FoodItem
    }

    class RatingController {
        -RatingService ratingService
        +createRating(RatingRequest) RatingResponse
        +getRatingsByOutlet(Long) List~RatingResponse~
        +getRatingsByFoodItem(Long) List~RatingResponse~
        +getUserRatings() List~RatingResponse~
    }

    class ComplaintController {
        -ComplaintService complaintService
        +createComplaint(ComplaintRequest) ComplaintResponse
        +getAllComplaints() List~ComplaintResponse~
        +getComplaintsByOutlet(Long) List~ComplaintResponse~
        +getUserComplaints() List~ComplaintResponse~
        +resolveComplaint(Long) ComplaintResponse
    }

    %% Service Layer
    class AuthService {
        -UserRepository userRepository
        -PasswordEncoder passwordEncoder
        -JwtUtil jwtUtil
        -AuthenticationManager authenticationManager
        +signUp(SignUpRequest) AuthResponse
        +signIn(SignInRequest) AuthResponse
        +getCurrentUser(String) User
    }

    class OutletService {
        -OutletRepository outletRepository
        +getAllOutlets() List~Outlet~
        +getOutletById(Long) Outlet
        +createOutlet(Outlet) Outlet
        +updateOutlet(Long, Outlet) Outlet
        +deleteOutlet(Long) void
    }

    class RatingService {
        -RatingRepository ratingRepository
        -OutletRepository outletRepository
        -FoodItemRepository foodItemRepository
        -UserRepository userRepository
        +createRating(RatingRequest, String) RatingResponse
        +getRatingsByOutlet(Long) List~RatingResponse~
        +getRatingsByFoodItem(Long) List~RatingResponse~
        +getUserRatings(String) List~RatingResponse~
    }

    class ComplaintService {
        -ComplaintRepository complaintRepository
        -OutletRepository outletRepository
        -UserRepository userRepository
        +createComplaint(ComplaintRequest, String) ComplaintResponse
        +getAllComplaints() List~ComplaintResponse~
        +getComplaintsByOutlet(Long) List~ComplaintResponse~
        +getUserComplaints(String) List~ComplaintResponse~
        +resolveComplaint(Long) ComplaintResponse
    }

    %% Repository Layer (Interfaces)
    class UserRepository {
        <<interface>>
        +findByEmail(String) Optional~User~
        +existsByEmail(String) boolean
    }

    class OutletRepository {
        <<interface>>
        +findByType(OutletType) List~Outlet~
    }

    class FoodItemRepository {
        <<interface>>
        +findByOutletId(Long) List~FoodItem~
    }

    class RatingRepository {
        <<interface>>
        +findByUserId(Long) List~Rating~
        +findByOutletId(Long) List~Rating~
        +findByFoodItemId(Long) List~Rating~
    }

    class ComplaintRepository {
        <<interface>>
        +findByUserId(Long) List~Complaint~
        +findByOutletId(Long) List~Complaint~
        +findByIsResolved(Boolean) List~Complaint~
    }

    %% DTO Layer
    class SignUpRequest {
        +String name
        +String email
        +String password
    }

    class SignInRequest {
        +String email
        +String password
    }

    class AuthResponse {
        +String token
        +String email
        +String name
        +String role
    }

    class RatingRequest {
        +Long outletId
        +Long foodItemId
        +Integer stars
        +String reviewText
        +Boolean isAnonymous
    }

    class RatingResponse {
        +Long id
        +String userName
        +Integer stars
        +String reviewText
        +Boolean isAnonymous
        +LocalDateTime createdAt
    }

    class ComplaintRequest {
        +Long outletId
        +String complaintText
        +Boolean isAnonymous
    }

    class ComplaintResponse {
        +Long id
        +String userName
        +String outletName
        +String complaintText
        +Boolean isAnonymous
        +Boolean isResolved
        +LocalDateTime createdAt
    }

    class ErrorResponse {
        +String message
        +int status
        +LocalDateTime timestamp
    }

    %% Dependencies - Controller to Service
    AuthController ..> AuthService : uses
    OutletController ..> OutletService : uses
    OutletController ..> FoodItemRepository : uses
    RatingController ..> RatingService : uses
    ComplaintController ..> ComplaintService : uses

    %% Dependencies - Service to Repository
    AuthService ..> UserRepository : uses
    OutletService ..> OutletRepository : uses
    RatingService ..> RatingRepository : uses
    RatingService ..> OutletRepository : uses
    RatingService ..> FoodItemRepository : uses
    RatingService ..> UserRepository : uses
    ComplaintService ..> ComplaintRepository : uses
    ComplaintService ..> OutletRepository : uses
    ComplaintService ..> UserRepository : uses

    %% Dependencies - Controllers use DTOs
    AuthController ..> SignUpRequest : uses
    AuthController ..> SignInRequest : uses
    AuthController ..> AuthResponse : returns
    RatingController ..> RatingRequest : uses
    RatingController ..> RatingResponse : returns
    ComplaintController ..> ComplaintRequest : uses
    ComplaintController ..> ComplaintResponse : returns

    %% Dependencies - Services use DTOs
    AuthService ..> SignUpRequest : uses
    AuthService ..> SignInRequest : uses
    AuthService ..> AuthResponse : returns
    RatingService ..> RatingRequest : uses
    RatingService ..> RatingResponse : returns
    ComplaintService ..> ComplaintRequest : uses
    ComplaintService ..> ComplaintResponse : returns
```

## Architecture Layers:

### 1. Controller Layer (REST API)
- Handles HTTP requests and responses
- Delegates business logic to services
- Returns DTOs to clients
- Secured with JWT authentication

### 2. Service Layer (Business Logic)
- Contains core business logic
- Validates data and enforces business rules
- Coordinates between controllers and repositories
- Transforms entities to DTOs

### 3. Repository Layer (Data Access)
- Spring Data JPA interfaces
- Provides CRUD operations
- Custom query methods
- Abstracts database operations

### 4. DTO Layer (Data Transfer)
- Request DTOs for incoming data
- Response DTOs for outgoing data
- Separates API contract from domain model
- ErrorResponse for standardized error handling

## Key Design Patterns:
- **Dependency Injection**: All dependencies injected via constructor
- **Repository Pattern**: Data access abstraction
- **DTO Pattern**: API/Domain separation
- **Layered Architecture**: Clear separation of concerns
