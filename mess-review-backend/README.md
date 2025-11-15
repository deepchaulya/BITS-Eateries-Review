# BITS Eateries Review - Backend

Spring Boot backend for the BITS Pilani Eateries Review System with JWT and OAuth2 authentication.

## Features

- **Authentication & Authorization**
  - JWT-based authentication
  - OAuth2 Google Sign-In with BITS email validation
  - Email domain restriction (@pilani.bits-pilani.ac.in only)
  - Role-based access control (STUDENT, ADMIN)

- **Outlet Management**
  - CRUD operations for campus eateries
  - Food item management per outlet
  - Outlet categorization (Mess, Restaurant, Cafe, Food Court)

- **Rating System**
  - Submit ratings with 1-5 stars
  - Anonymous or public reviews
  - Comment and feedback submission
  - Real-time rating aggregation
  - User rating history

- **Complaint Management**
  - Student complaint submission
  - Admin complaint viewing and moderation
  - Complaint deletion by admins

- **Database**
  - H2 in-memory database (development)
  - JPA/Hibernate ORM
  - Configurable for PostgreSQL (production)

## Prerequisites

- Java 17 or higher ✅ (You have Java 21)
- Maven NOT required - Maven Wrapper included!

## Quick Start (Windows)

### Easiest Method - Double-click to Run!
Simply double-click `run-backend.bat` in File Explorer

OR

### Using Command Line

**PowerShell/CMD:**
```powershell
cd mess-review-backend
.\run-backend.bat
```

**Using Maven Wrapper directly:**
```powershell
.\mvnw.cmd spring-boot:run
```

**First run**: Maven Wrapper will automatically download Maven and dependencies (2-5 minutes)

The backend will start at: **http://localhost:8080**

## Setup Instructions (Alternative Methods)

### Option 1: Maven Wrapper (Recommended - No Maven Installation)

The project includes Maven Wrapper (mvnw.cmd), so you don't need to install Maven!

**Windows:**
```powershell
.\mvnw.cmd clean install
.\mvnw.cmd spring-boot:run
```

**Linux/Mac:**
```bash
./mvnw clean install
./mvnw spring-boot:run
```

### Option 2: Install Maven

If you prefer to install Maven: https://maven.apache.org/download.cgi

Then run:
```bash
mvn clean install
mvn spring-boot:run
```

### 2. Configure OAuth2 (Optional)

To enable Google OAuth2 login:

1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Create a new project or select existing one
3. Enable Google+ API
4. Create OAuth 2.0 credentials
5. Add authorized redirect URI: `http://localhost:8080/login/oauth2/code/google`
6. Copy Client ID and Client Secret
7. Update `src/main/resources/application.properties`:
   ```properties
   spring.security.oauth2.client.registration.google.client-id=YOUR_CLIENT_ID
   spring.security.oauth2.client.registration.google.client-secret=YOUR_CLIENT_SECRET
   ```

### 3. Run the Application

```bash
mvn spring-boot:run
```

The backend will start at: http://localhost:8080

### 4. Access H2 Console

Visit: http://localhost:8080/h2-console
- JDBC URL: `jdbc:h2:mem:messreviewdb`
- Username: `sa`
- Password: (leave empty)

## API Endpoints

### Authentication

#### Sign Up
```http
POST /api/auth/signup
Content-Type: application/json

{
  "name": "John Doe",
  "email": "john.doe@pilani.bits-pilani.ac.in",
  "password": "password123"
}
```

**Response:**
```json
{
  "token": "eyJhbGciOiJIUzI1NiIs...",
  "type": "Bearer",
  "id": 1,
  "name": "John Doe",
  "email": "john.doe@pilani.bits-pilani.ac.in",
  "role": "STUDENT"
}
```

#### Sign In
```http
POST /api/auth/signin
Content-Type: application/json

{
  "email": "john.doe@pilani.bits-pilani.ac.in",
  "password": "password123"
}
```

**Response:**
```json
{
  "token": "eyJhbGciOiJIUzI1NiIs...",
  "type": "Bearer",
  "id": 1,
  "name": "John Doe",
  "email": "john.doe@pilani.bits-pilani.ac.in",
  "role": "STUDENT"
}
```

#### Google OAuth2 Login
```http
GET /oauth2/authorization/google
```
Redirects to Google login and only allows BITS email addresses.

### Outlets

#### Get All Outlets
```http
GET /api/outlets
Authorization: Bearer {token}
```

**Response:**
```json
[
  {
    "id": 1,
    "name": "Mess 1",
    "type": "MESS",
    "description": "Main mess serving breakfast, lunch, and dinner",
    "averageRating": 4.2
  }
]
```

#### Get Outlet Details
```http
GET /api/outlets/{id}
Authorization: Bearer {token}
```

#### Get Food Items for Outlet
```http
GET /api/outlets/{id}/food-items
Authorization: Bearer {token}
```

**Response:**
```json
[
  {
    "id": 1,
    "name": "Dal Fry",
    "description": "Yellow lentils tempered with spices",
    "category": "Main Course",
    "averageRating": 4.5,
    "totalRatings": 120
  }
]
```

### Ratings

#### Submit Rating
```http
POST /api/ratings
Authorization: Bearer {token}
Content-Type: application/json

{
  "foodItemId": 1,
  "rating": 5,
  "comment": "Excellent taste!",
  "isAnonymous": false
}
```

#### Get Ratings for Food Item
```http
GET /api/ratings/food-item/{foodItemId}
Authorization: Bearer {token}
```

**Response:**
```json
[
  {
    "id": 1,
    "rating": 5,
    "comment": "Excellent taste!",
    "isAnonymous": false,
    "userName": "John Doe",
    "createdAt": "2025-11-15T10:30:00"
  }
]
```

#### Get User's Rating History
```http
GET /api/ratings/user
Authorization: Bearer {token}
```

#### Delete Rating
```http
DELETE /api/ratings/{id}
Authorization: Bearer {token}
```

### Complaints

#### Submit Complaint
```http
POST /api/complaints
Authorization: Bearer {token}
Content-Type: application/json

{
  "subject": "Food Quality Issue",
  "description": "The food was cold and not fresh",
  "outletId": 1
}
```

#### Get All Complaints (Admin Only)
```http
GET /api/complaints
Authorization: Bearer {admin-token}
```

**Response:**
```json
[
  {
    "id": 1,
    "subject": "Food Quality Issue",
    "description": "The food was cold and not fresh",
    "status": "PENDING",
    "studentName": "John Doe",
    "outletName": "Mess 1",
    "createdAt": "2025-11-15T10:30:00"
  }
]
```

#### Delete Complaint (Admin Only)
```http
DELETE /api/complaints/{id}
Authorization: Bearer {admin-token}
```

## Email Validation

The backend strictly validates that only emails with the domain `@pilani.bits-pilani.ac.in` can register or sign in.

## CORS Configuration

The backend is configured to accept requests from:
- http://localhost:5173
- http://localhost:5174
- http://localhost:3000

## Database Schema

### User Entity
- `id` (Long, Primary Key)
- `name` (String)
- `email` (String, Unique)
- `password` (String, BCrypt hashed)
- `role` (Enum: STUDENT, ADMIN)
- `email_verified` (Boolean)
- `provider` (String: local, google)
- `provider_id` (String)
- `created_at` (Timestamp)
- `updated_at` (Timestamp)
- `is_active` (Boolean)

### Outlet Entity
- `id` (Long, Primary Key)
- `name` (String)
- `type` (Enum: MESS, RESTAURANT, CAFE, FOOD_COURT)
- `description` (String)
- `location` (String)
- `opening_hours` (String)
- `created_at` (Timestamp)

### FoodItem Entity
- `id` (Long, Primary Key)
- `name` (String)
- `description` (String)
- `category` (String: Breakfast, Lunch, Dinner, Snacks, etc.)
- `outlet_id` (Foreign Key → Outlet)
- `is_available` (Boolean)
- `created_at` (Timestamp)

### Rating Entity
- `id` (Long, Primary Key)
- `rating` (Integer: 1-5)
- `comment` (String)
- `is_anonymous` (Boolean)
- `user_id` (Foreign Key → User)
- `food_item_id` (Foreign Key → FoodItem)
- `created_at` (Timestamp)
- `updated_at` (Timestamp)

### Complaint Entity
- `id` (Long, Primary Key)
- `subject` (String)
- `description` (String)
- `status` (Enum: PENDING, RESOLVED, DISMISSED)
- `user_id` (Foreign Key → User)
- `outlet_id` (Foreign Key → Outlet)
- `created_at` (Timestamp)
- `resolved_at` (Timestamp)

## Security Features

1. **JWT Authentication**: Stateless authentication using JWT tokens
2. **OAuth2 Integration**: Google Sign-In with email domain validation
3. **Password Encryption**: BCrypt password hashing
4. **CORS Protection**: Configured allowed origins
5. **Role-Based Access**: STUDENT and ADMIN roles

## Testing with cURL

### Sign Up
```bash
curl -X POST http://localhost:8080/api/auth/signup \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Test User",
    "email": "test@pilani.bits-pilani.ac.in",
    "password": "password123"
  }'
```

### Sign In
```bash
curl -X POST http://localhost:8080/api/auth/signin \
  -H "Content-Type: application/json" \
  -d '{
    "email": "test@pilani.bits-pilani.ac.in",
    "password": "password123"
  }'
```

## Project Structure

```
src/main/java/com/bits/messreview/
├── MessReviewApplication.java  # Main application entry point
├── config/
│   ├── SecurityConfig.java     # Spring Security configuration
│   └── CorsConfig.java         # CORS settings
├── controller/
│   ├── AuthController.java     # Authentication endpoints
│   ├── OutletController.java   # Outlet management
│   ├── RatingController.java   # Rating submission and retrieval
│   └── ComplaintController.java # Complaint management
├── dto/
│   ├── LoginRequest.java       # Login DTO
│   ├── SignUpRequest.java      # Registration DTO
│   ├── JwtAuthResponse.java    # JWT response DTO
│   ├── RatingRequest.java      # Rating submission DTO
│   └── ComplaintRequest.java   # Complaint submission DTO
├── entity/
│   ├── User.java               # User entity
│   ├── Role.java               # Role enum
│   ├── Outlet.java             # Outlet entity
│   ├── OutletType.java         # Outlet type enum
│   ├── FoodItem.java           # Food item entity
│   ├── Rating.java             # Rating entity
│   └── Complaint.java          # Complaint entity
├── repository/
│   ├── UserRepository.java     # User data access
│   ├── OutletRepository.java   # Outlet data access
│   ├── FoodItemRepository.java # Food item data access
│   ├── RatingRepository.java   # Rating data access
│   └── ComplaintRepository.java # Complaint data access
├── security/
│   ├── JwtTokenProvider.java   # JWT generation and validation
│   ├── JwtAuthFilter.java      # JWT authentication filter
│   ├── CustomOAuth2UserService.java # OAuth2 user handling
│   └── OAuth2SuccessHandler.java # OAuth2 success handler
└── service/
    ├── UserService.java        # User business logic
    ├── OutletService.java      # Outlet business logic
    ├── RatingService.java      # Rating business logic
    └── ComplaintService.java   # Complaint business logic
```

## Technologies Used

- **Spring Boot 3.2.0** - Application framework
- **Spring Security** - Authentication and authorization
- **Spring Data JPA** - Database ORM
- **H2 Database** - In-memory database (development)
- **PostgreSQL Driver** - Production database support
- **JJWT 0.11.5** - JSON Web Token implementation
- **Lombok** - Reduce boilerplate code
- **Bean Validation** - Request validation

## Development Notes

- The application uses H2 in-memory database (data is lost on restart)
- For production, switch to PostgreSQL in `application.properties`
- JWT secret key should be changed in production
- OAuth2 credentials must be configured for Google login to work
- Default admin account should be created via database initialization script

## Configuration

Key configuration in `src/main/resources/application.properties`:

```properties
# Server Configuration
server.port=8080

# Database Configuration (H2)
spring.datasource.url=jdbc:h2:mem:messreviewdb
spring.datasource.username=sa
spring.datasource.password=

# JWT Configuration
app.jwt.secret=your-secret-key
app.jwt.expiration=86400000

# OAuth2 Configuration
spring.security.oauth2.client.registration.google.client-id=your-client-id
spring.security.oauth2.client.registration.google.client-secret=your-client-secret
```

## Testing with cURL

### Create Admin User (Example)
First, sign up a user, then manually update their role to ADMIN in H2 console.

### Submit a Rating
```bash
curl -X POST http://localhost:8080/api/ratings \
  -H "Authorization: Bearer YOUR_JWT_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "foodItemId": 1,
    "rating": 5,
    "comment": "Excellent!",
    "isAnonymous": false
  }'
```

### Get All Outlets
```bash
curl -X GET http://localhost:8080/api/outlets \
  -H "Authorization: Bearer YOUR_JWT_TOKEN"
```

### Submit Complaint
```bash
curl -X POST http://localhost:8080/api/complaints \
  -H "Authorization: Bearer YOUR_JWT_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "subject": "Food Quality",
    "description": "Food was not fresh",
    "outletId": 1
  }'
```

## Troubleshooting

### Port 8080 Already in Use
```bash
# Windows
netstat -ano | findstr :8080
taskkill /PID <PID> /F
```

### H2 Console Not Accessible
- Ensure application is running
- Check `spring.h2.console.enabled=true` in application.properties
- Visit http://localhost:8080/h2-console

### JWT Token Expired
- Tokens expire after 24 hours by default
- User must log in again to get a new token

### CORS Issues
- Check that frontend URL is in allowed origins list
- Verify CORS configuration in CorsConfig.java
