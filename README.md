# BITS Pilani Eateries Review System

A comprehensive web application for BITS Pilani students to review and rate mess food items and eateries around campus. Built with React + Tailwind CSS frontend and Spring Boot backend with JWT and OAuth2 authentication.

## Project Overview

This system allows BITS Pilani students to:
- Sign up and sign in using their BITS email (@pilani.bits-pilani.ac.in)
- Browse mess outlets and eateries (Mess 1, Mess 2, FC, ANC, Rotunda, etc.)
- Rate and review individual food items at each outlet
- Submit ratings with comments and optional anonymity
- View average ratings and reviews for food items
- Track their own rating history

Admin features:
- Dedicated admin dashboard
- View and manage student complaints
- Moderate content and delete inappropriate reviews
- Monitor all ratings and feedback

## Tech Stack

### Frontend
- **Framework**: React 18 with Vite
- **Styling**: Tailwind CSS
- **Routing**: React Router v6
- **HTTP Client**: Axios
- **State Management**: React Context API

### Backend
- **Framework**: Spring Boot 3.2.0
- **Language**: Java 17
- **Security**: Spring Security with JWT & OAuth2
- **Database**: H2 (development) / PostgreSQL (production)
- **Authentication**: JWT + Google OAuth2

## Project Structure

```
.
├── mess-review-app/          # React Frontend
│   ├── src/
│   │   ├── pages/           # SignUp, SignIn pages
│   │   └── components/      # Reusable components
│   └── package.json
│
└── mess-review-backend/      # Spring Boot Backend
    ├── src/main/java/com/bits/messreview/
    │   ├── config/          # Security & CORS config
    │   ├── controller/      # REST controllers
    │   ├── dto/             # Request/Response DTOs
    │   ├── entity/          # JPA entities
    │   ├── repository/      # Data repositories
    │   ├── security/        # JWT & OAuth2 handlers
    │   └── service/         # Business logic
    └── pom.xml
```

## Getting Started

### Prerequisites
- Node.js 16+ and npm
- Java 17+
- Maven 3.6+

### Frontend Setup

1. Navigate to frontend directory:
```bash
cd mess-review-app
```

2. Install dependencies:
```bash
npm install
```

3. Start development server:
```bash
npm run dev
```

Frontend will be available at: **http://localhost:5174**

### Backend Setup

1. Navigate to backend directory:
```bash
cd mess-review-backend
```

2. Install dependencies:
```bash
mvn clean install
```

3. (Optional) Configure Google OAuth2:
   - Get credentials from [Google Cloud Console](https://console.cloud.google.com/)
   - Update `src/main/resources/application.properties`

4. Run the application:
```bash
mvn spring-boot:run
```

Backend will be available at: **http://localhost:8080**

## Features Implemented

### ✅ Authentication System
- User registration with BITS email validation (@pilani.bits-pilani.ac.in)
- Local authentication (email + password)
- Google OAuth2 authentication (BITS email only)
- JWT token generation and validation
- Role-based access control (STUDENT, ADMIN)
- Protected routes and session management

### ✅ Outlet Management
- Browse all campus outlets (Mess 1, Mess 2, FC, ANC, Rotunda, etc.)
- View outlet details and food items
- Outlet categorization (Mess, Restaurant, Cafe, Food Court)
- Search and filter outlets

### ✅ Rating System
- Rate food items (1-5 stars)
- Submit detailed reviews with comments
- Anonymous or public rating options
- View average ratings for food items
- Real-time rating aggregation
- Personal rating history

### ✅ Complaint System
- Students can submit complaints about food quality or service
- Admin dashboard to view and manage complaints
- Complaint tracking and resolution

### ✅ Admin Features
- Dedicated admin dashboard
- View all student complaints
- Delete inappropriate ratings or reviews
- Monitor system usage and feedback

## API Endpoints

### Authentication
- `POST /api/auth/signup` - Register new user
- `POST /api/auth/signin` - Login user
- `GET /oauth2/authorization/google` - Google OAuth2 login

### Outlets
- `GET /api/outlets` - Get all outlets
- `GET /api/outlets/{id}` - Get outlet details
- `GET /api/outlets/{id}/food-items` - Get food items for an outlet

### Ratings
- `POST /api/ratings` - Submit a rating
- `GET /api/ratings/food-item/{id}` - Get ratings for a food item
- `GET /api/ratings/user` - Get user's rating history
- `DELETE /api/ratings/{id}` - Delete a rating (user/admin)

### Complaints
- `POST /api/complaints` - Submit a complaint
- `GET /api/complaints` - Get all complaints (admin only)
- `DELETE /api/complaints/{id}` - Delete a complaint (admin only)

See [Backend README](./mess-review-backend/README.md) for detailed API documentation.

## Security Features

1. **Email Domain Restriction**: Only @pilani.bits-pilani.ac.in emails allowed
2. **JWT Authentication**: Stateless, secure token-based auth
3. **OAuth2 Integration**: Google Sign-In for BITS students
4. **Password Encryption**: BCrypt hashing
5. **CORS Protection**: Configured allowed origins
6. **Role-Based Access Control**: STUDENT and ADMIN roles

## Testing

### Test Accounts (After running backend)

You can create test accounts using the API:

```bash
curl -X POST http://localhost:8080/api/auth/signup \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Test Student",
    "email": "test@pilani.bits-pilani.ac.in",
    "password": "password123"
  }'
```

## Current Status

**Frontend**: ✅ Complete
- Authentication (Sign Up, Sign In)
- Outlet browsing and details
- Food item ratings and reviews
- Admin complaint management dashboard
- User dashboard with rating history

**Backend**: ✅ Complete
- Authentication system with JWT and OAuth2
- Outlet and food item management
- Rating system with aggregation
- Complaint submission and management
- Role-based access control

**Integration**: ✅ Complete
- Full REST API integration
- Protected routes for students and admins
- Real-time data updates

## Database Schema

The system uses the following entities:
- **User**: Student and admin accounts
- **Outlet**: Campus eateries (Mess 1, Mess 2, FC, ANC, etc.)
- **FoodItem**: Menu items available at outlets
- **Rating**: Student reviews with ratings, comments, and anonymity settings
- **Complaint**: Student feedback and issues for admin review

## Development Workflow

For active development, run both servers simultaneously:

**Terminal 1 - Frontend:**
```bash
cd mess-review-app
npm run dev
```

**Terminal 2 - Backend:**
```bash
cd mess-review-backend
mvn spring-boot:run
```

Then visit http://localhost:5174 in your browser.

## Testing

**Quick Test**:
1. Start backend: `cd mess-review-backend && .\run-backend.bat` (Windows) or `./mvnw spring-boot:run`
2. Start frontend: `cd mess-review-app && npm run dev`
3. Sign up with a BITS email: `yourname@pilani.bits-pilani.ac.in`
4. Browse outlets and rate food items
5. For admin features, create an admin account via API or database

**Testing the System**:
- **Authentication**: Sign up/Sign in with BITS email
- **Outlets**: Browse available eateries and view details
- **Ratings**: Submit ratings for food items with optional anonymity
- **Complaints**: Submit complaints as a student
- **Admin**: Access admin dashboard to manage complaints

## License

This project is developed for BITS Pilani students.

## Support

For issues or questions:
- Check the [Frontend README](./mess-review-app/README.md)
- Check the [Backend README](./mess-review-backend/README.md)
- Review API documentation in backend README
