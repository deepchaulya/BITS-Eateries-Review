# Frontend Component Architecture Diagram

This diagram shows the React frontend component structure, context, and services.

```mermaid
classDiagram
    %% Main Application
    class App {
        +render() JSX.Element
    }

    %% Context / State Management
    class AuthContext {
        -user: User | null
        -token: string | null
        -loading: boolean
        +login(token, user) void
        +logout() void
        +useAuth() AuthContextType
    }

    class AuthProvider {
        -state: AuthState
        +children: ReactNode
        +value: AuthContextType
        +render() JSX.Element
    }

    %% Pages
    class SignUp {
        -name: string
        -email: string
        -password: string
        -error: string
        +handleSubmit(e) void
        +render() JSX.Element
    }

    class SignIn {
        -email: string
        -password: string
        -error: string
        +handleSubmit(e) void
        +render() JSX.Element
    }

    class Dashboard {
        -user: User
        +render() JSX.Element
    }

    class Outlets {
        -outlets: Outlet[]
        -loading: boolean
        -searchTerm: string
        -filterType: string
        +fetchOutlets() void
        +handleSearch(term) void
        +handleFilter(type) void
        +render() JSX.Element
    }

    class OutletDetails {
        -outlet: Outlet
        -foodItems: FoodItem[]
        -ratings: Rating[]
        -loading: boolean
        -showRatingModal: boolean
        -showComplaintModal: boolean
        -selectedItem: FoodItem | null
        +fetchOutletDetails() void
        +submitRating(ratingData) void
        +submitComplaint(complaintData) void
        +render() JSX.Element
    }

    class AdminComplaints {
        -complaints: Complaint[]
        -loading: boolean
        -filter: string
        +fetchComplaints() void
        +resolveComplaint(id) void
        +handleFilterChange(filter) void
        +render() JSX.Element
    }

    %% Components
    class ProtectedRoute {
        -children: ReactNode
        -adminOnly: boolean
        +render() JSX.Element
    }

    class StarRating {
        -rating: number
        -onRatingChange: Function
        -readOnly: boolean
        +handleClick(index) void
        +render() JSX.Element
    }

    %% Services
    class api {
        +baseURL: string
        +interceptors: AxiosInterceptors
        +get(url, config) Promise
        +post(url, data, config) Promise
        +put(url, data, config) Promise
        +delete(url, config) Promise
    }

    class authService {
        +signUp(userData) Promise~AuthResponse~
        +signIn(credentials) Promise~AuthResponse~
        +logout() void
        +getCurrentUser() Promise~User~
    }

    class outletService {
        +getAllOutlets() Promise~Outlet[]~
        +getOutletById(id) Promise~Outlet~
        +createOutlet(outletData) Promise~Outlet~
        +updateOutlet(id, outletData) Promise~Outlet~
        +deleteOutlet(id) Promise~void~
        +addFoodItem(outletId, foodItemData) Promise~FoodItem~
    }

    class complaintService {
        +createComplaint(complaintData) Promise~Complaint~
        +getAllComplaints() Promise~Complaint[]~
        +getComplaintsByOutlet(outletId) Promise~Complaint[]~
        +getUserComplaints() Promise~Complaint[]~
        +resolveComplaint(id) Promise~Complaint~
    }

    class ratingService {
        +createRating(ratingData) Promise~Rating~
        +getRatingsByOutlet(outletId) Promise~Rating[]~
        +getRatingsByFoodItem(foodItemId) Promise~Rating[]~
        +getUserRatings() Promise~Rating[]~
    }

    %% React Router
    class BrowserRouter {
        <<React Router>>
        +children: ReactNode
    }

    class Routes {
        <<React Router>>
        +children: Route[]
    }

    class Route {
        <<React Router>>
        +path: string
        +element: JSX.Element
    }

    %% Axios
    class axios {
        <<Library>>
        +create(config) AxiosInstance
    }

    %% Relationships - App Structure
    App --> AuthProvider : wraps with
    App --> BrowserRouter : uses
    App --> Routes : contains
    Routes --> Route : contains multiple

    AuthProvider --> AuthContext : provides

    %% Relationships - Routing
    Route --> SignUp : renders
    Route --> SignIn : renders
    Route --> Dashboard : renders
    Route --> Outlets : renders
    Route --> OutletDetails : renders
    Route --> AdminComplaints : renders
    Route --> ProtectedRoute : uses

    %% Relationships - Protected Routes
    ProtectedRoute --> AuthContext : uses
    ProtectedRoute --> Dashboard : protects
    ProtectedRoute --> Outlets : protects
    ProtectedRoute --> OutletDetails : protects
    ProtectedRoute --> AdminComplaints : protects

    %% Relationships - Pages use Context
    SignUp ..> AuthContext : uses
    SignIn ..> AuthContext : uses
    Dashboard ..> AuthContext : uses
    Outlets ..> AuthContext : uses
    OutletDetails ..> AuthContext : uses
    AdminComplaints ..> AuthContext : uses

    %% Relationships - Pages use Services
    SignUp ..> authService : calls
    SignIn ..> authService : calls
    Outlets ..> outletService : calls
    OutletDetails ..> outletService : calls
    OutletDetails ..> ratingService : calls
    OutletDetails ..> complaintService : calls
    AdminComplaints ..> complaintService : calls

    %% Relationships - Components used by Pages
    OutletDetails ..> StarRating : uses
    Outlets ..> StarRating : uses

    %% Relationships - Services use API
    authService ..> api : uses
    outletService ..> api : uses
    complaintService ..> api : uses
    ratingService ..> api : uses

    %% Relationships - API uses Axios
    api ..> axios : created from
```

## Component Hierarchy:

```
App
├── AuthProvider (Context)
│   └── AuthContext
├── BrowserRouter
│   └── Routes
│       ├── Route: / → SignIn
│       ├── Route: /signup → SignUp
│       ├── Route (Protected): /dashboard → Dashboard
│       ├── Route (Protected): /outlets → Outlets
│       ├── Route (Protected): /outlets/:id → OutletDetails
│       └── Route (Protected, Admin): /admin/complaints → AdminComplaints
```

## Data Flow:

### 1. Authentication Flow:
```
SignIn/SignUp → authService → api → Backend
                     ↓
                AuthContext (login)
                     ↓
            localStorage (token)
                     ↓
            Navigate to Dashboard
```

### 2. Protected Route Flow:
```
User navigates → ProtectedRoute
                      ↓
                Check AuthContext
                      ↓
          ┌─────────┴─────────┐
    Authenticated        Not Authenticated
          ↓                    ↓
    Render Page          Redirect to /signin
```

### 3. Data Fetching Flow:
```
Component Mount → useEffect
                      ↓
                  Call Service
                      ↓
                  api instance
                      ↓
              Backend API (JWT in header)
                      ↓
              Response Data
                      ↓
            Update Component State
                      ↓
              Re-render UI
```

### 4. Rating/Complaint Submission:
```
User Input → Form State
                ↓
         handleSubmit
                ↓
    ratingService/complaintService
                ↓
            api.post()
                ↓
         Backend saves
                ↓
         Refresh data
                ↓
         Update UI
```

## Key Features:

### Context API (State Management)
- **AuthContext**: Global authentication state
- **AuthProvider**: Wraps entire app
- **useAuth Hook**: Access auth state anywhere

### Protected Routes
- Wraps private pages
- Checks authentication status
- Supports admin-only routes
- Automatic redirect to login

### API Service Layer
- Centralized Axios instance
- Request/Response interceptors
- Automatic JWT token injection
- Error handling
- Base URL configuration

### Component Reusability
- **StarRating**: Reusable rating component
- Used in Outlets and OutletDetails
- Supports read-only and interactive modes

### Page Components
- **SignUp/SignIn**: Authentication pages
- **Dashboard**: User home page
- **Outlets**: Browse all outlets
- **OutletDetails**: View outlet/food items, rate, complain
- **AdminComplaints**: Admin complaint management

## Technology Stack:
- **React 19.2.0**: UI library
- **React Router DOM 7.1.3**: Client-side routing
- **Axios 1.7.9**: HTTP client
- **Tailwind CSS 3.4.17**: Styling
- **Context API**: State management
