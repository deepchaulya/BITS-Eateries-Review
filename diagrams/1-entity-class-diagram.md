# Entity Class Diagram - Domain Models

This diagram shows the core domain entities and their relationships.

```mermaid
classDiagram
    %% Enums
    class Role {
        <<enumeration>>
        STUDENT
        ADMIN
    }

    class OutletType {
        <<enumeration>>
        MESS
        RESTAURANT
    }

    %% Entities
    class User {
        -Long id
        -String name
        -String email
        -String password
        -Role role
        -Boolean emailVerified
        -String provider
        -String providerId
        -LocalDateTime createdAt
        -LocalDateTime updatedAt
        -Boolean isActive
    }

    class Outlet {
        -Long id
        -String name
        -OutletType type
        -String description
        -Double averageRating
        -Integer totalRatings
        -LocalDateTime createdAt
        -LocalDateTime updatedAt
        +List~FoodItem~ foodItems
        +List~Rating~ ratings
    }

    class FoodItem {
        -Long id
        -String name
        -String description
        -Double averageRating
        -Integer totalRatings
        -LocalDateTime createdAt
        -LocalDateTime updatedAt
        +Outlet outlet
        +List~Rating~ ratings
    }

    class Rating {
        -Long id
        -Integer stars
        -String reviewText
        -Boolean isAnonymous
        -LocalDateTime createdAt
        -LocalDateTime updatedAt
        +User user
        +Outlet outlet
        +FoodItem foodItem
    }

    class Complaint {
        -Long id
        -String complaintText
        -Boolean isAnonymous
        -Boolean isResolved
        -LocalDateTime createdAt
        -LocalDateTime updatedAt
        +User user
        +Outlet outlet
    }

    %% Relationships
    User "1" --> "*" Rating : creates
    User "1" --> "*" Complaint : files
    User --> Role : has

    Outlet "1" --> "*" FoodItem : contains
    Outlet "1" --> "*" Rating : receives
    Outlet "1" --> "*" Complaint : receives
    Outlet --> OutletType : has type

    FoodItem "1" --> "*" Rating : receives

    Rating --> "0..1" Outlet : rates
    Rating --> "0..1" FoodItem : rates
```

## Key Relationships:

1. **User → Rating** (One-to-Many): A user can create multiple ratings
2. **User → Complaint** (One-to-Many): A user can file multiple complaints
3. **Outlet → FoodItem** (One-to-Many): An outlet contains multiple food items
4. **Outlet → Rating** (One-to-Many): An outlet can receive multiple ratings
5. **Outlet → Complaint** (One-to-Many): An outlet can receive multiple complaints
6. **FoodItem → Rating** (One-to-Many): A food item can receive multiple ratings
7. **Rating → Outlet/FoodItem** (Many-to-One, Optional): A rating is for either an outlet OR a food item

## Notes:
- Bidirectional relationships exist between Outlet ↔ FoodItem, Outlet ↔ Rating, FoodItem ↔ Rating
- CASCADE.ALL with orphan removal is configured on Outlet → FoodItem and Outlet/FoodItem → Rating
- Rating can be for either an outlet OR a food item (not both)
