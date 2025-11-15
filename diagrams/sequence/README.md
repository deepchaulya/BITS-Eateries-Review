# PlantUML Sequence Diagrams - Mess Review System

This directory contains comprehensive sequence diagrams for the Mess Review System showing complete end-to-end flows.

## Main Diagram

### Full System Sequence Diagram
**File**: `full-system-sequence-diagram.puml`

This is the **complete end-to-end sequence diagram** covering all major workflows in the system:

1. **User Registration and Authentication**
   - Student sign-up with email/password
   - JWT token generation
   - Authentication state management

2. **OAuth2 Google Login** (Alternative authentication)
   - Google OAuth2 flow
   - User creation/retrieval
   - JWT token generation for OAuth users

3. **Browse and View Outlets**
   - JWT authentication in requests
   - Fetching all outlets
   - Displaying outlet list with ratings

4. **View Outlet Details and Submit Rating**
   - Loading outlet with food items and ratings
   - Submitting star ratings and reviews
   - Updating average ratings

5. **Submit Complaint**
   - Filing complaints about outlets
   - Anonymous complaint option
   - Complaint storage

6. **Admin Views and Resolves Complaints**
   - Admin authentication and authorization
   - Viewing all complaints
   - Resolving complaints (ADMIN only)
   - Role-based access control

7. **User Logout**
   - Clearing authentication state
   - Token removal

## Additional Detailed Diagrams

### 1. User Authentication
**File**: `1-user-authentication.puml`

Contains two detailed diagrams:
- **User Sign Up Flow**: Complete registration process
- **User Sign In Flow (JWT)**: Login with JWT authentication

### 2. Rating Submission
**File**: `2-rating-submission.puml`

Contains two diagrams:
- **Submit Rating Flow**: Rating outlets or food items
- **View Ratings Flow**: Retrieving and displaying ratings

### 3. Complaint Management
**File**: `3-complaint-management.puml`

Contains four diagrams:
- **Submit Complaint Flow**: User filing complaints
- **View Complaints - Admin**: Admin viewing all complaints
- **Resolve Complaint - Admin**: Admin resolving complaints
- **View User's Own Complaints**: Users viewing their submitted complaints

## How to View PlantUML Diagrams

### Method 1: Online PlantUML Editor (Easiest)
1. Visit http://www.plantuml.com/plantuml/uml/
2. Copy the entire content of any `.puml` file
3. Paste into the editor
4. View the rendered diagram
5. Export as PNG, SVG, or other formats

### Method 2: VS Code with PlantUML Extension
1. Install the "PlantUML" extension by jebbs
2. Install Java (required for PlantUML)
3. Install Graphviz: https://graphviz.org/download/
4. Open any `.puml` file
5. Press `Alt+D` to preview the diagram

### Method 3: IntelliJ IDEA / WebStorm
1. Install "PlantUML integration" plugin
2. Open any `.puml` file
3. Click the preview icon in the editor

### Method 4: Command Line
```bash
# Install PlantUML
# On macOS:
brew install plantuml

# On Ubuntu/Debian:
sudo apt-get install plantuml

# Generate PNG from PlantUML file
plantuml full-system-sequence-diagram.puml

# This creates: full-system-sequence-diagram.png
```

### Method 5: Docker (No installation needed)
```bash
# Generate diagram using Docker
docker run --rm -v $(pwd):/data plantuml/plantuml full-system-sequence-diagram.puml

# This creates the PNG in the current directory
```

## Diagram Components Explained

### Actors
- **Student User**: Regular user of the system
- **Admin User**: Administrator with elevated privileges

### Frontend Components (Light Blue)
- **Browser**: User's web browser
- **React Components**: UI pages and components
- **AuthContext**: State management for authentication
- **API Services**: Service layer for API calls
- **Axios**: HTTP client for backend communication

### Security Layer (Light Yellow)
- **JwtAuthenticationFilter**: Intercepts and validates JWT tokens
- **Spring Security Config**: Authorization configuration
- **CustomUserDetailsService**: Loads user details for authentication
- **JwtUtil**: JWT token generation and validation
- **OAuth2LoginSuccessHandler**: Handles OAuth2 login callbacks

### Backend Components (Light Green)
- **Controllers**: REST API endpoints
- **Services**: Business logic layer
- **Repositories**: Data access layer (Spring Data JPA)

### Data Layer (Light Gray)
- **Database**: PostgreSQL/MySQL database

### External Services
- **Google OAuth2**: External authentication provider

## Sequence Diagram Phases

The full system diagram is organized into 7 phases:

### Phase 1: User Registration and Authentication
Shows the complete flow of user sign-up with email/password, including password encryption, JWT generation, and authentication state management.

### Phase 2: OAuth2 Google Login
Alternative authentication path using Google OAuth2, including authorization code exchange, user creation, and JWT generation.

### Phase 3: Browse and View Outlets
Demonstrates JWT-based authentication for protected endpoints and fetching outlet data.

### Phase 4: View Outlet Details and Submit Rating
Complete flow of viewing outlet details and submitting ratings, including average rating calculation.

### Phase 5: Submit Complaint
Shows how users file complaints about outlets with optional anonymity.

### Phase 6: Admin Views and Resolves Complaints
Demonstrates role-based access control for admin operations, including viewing and resolving complaints.

### Phase 7: User Logout
Simple logout flow showing state cleanup.

## Key Flows Demonstrated

### JWT Authentication Flow
```
User Request → Axios (with JWT) → JwtAuthenticationFilter →
Validate Token → Load User Details → Set SecurityContext →
Controller → Service → Repository → Database
```

### Role-Based Authorization
```
Request with JWT → JwtFilter → Spring Security Config →
Check Role (@PreAuthorize) → Allow/Deny Access
```

### Data Flow Pattern
```
Frontend UI → Service → Axios → Controller →
Backend Service → Repository → Database
```

## PlantUML Syntax Features Used

- **Boxes**: Group related components
- **Activation bars**: Show when components are active
- **Alt blocks**: Show conditional flows (if/else)
- **Activate/Deactivate**: Control activation bar visibility
- **Notes**: Add explanatory text
- **Colors**: Distinguish different layers

## Customizing the Diagrams

You can modify the `.puml` files to:
- Add more detail to specific flows
- Change colors and styling
- Add or remove components
- Focus on specific interactions

Example customizations:
```plantuml
' Change box colors
box "Frontend" #LightBlue

' Add notes
note right of Component
  This is an important note
end note

' Add delays
... Some time passes ...

' Group interactions
group Transaction
  A -> B: Request
  B -> A: Response
end
```

## Exporting Diagrams

### Export as PNG (High Quality)
```bash
plantuml -tpng full-system-sequence-diagram.puml
```

### Export as SVG (Scalable)
```bash
plantuml -tsvg full-system-sequence-diagram.puml
```

### Export as PDF
```bash
plantuml -tpdf full-system-sequence-diagram.puml
```

## Integration with Documentation

These diagrams can be integrated into:
- Project documentation
- Technical design documents
- API documentation
- Developer onboarding materials
- Architecture decision records (ADRs)

## Benefits of Sequence Diagrams

1. **Clear Communication**: Visual representation of system interactions
2. **Onboarding**: Help new developers understand the flow
3. **Debugging**: Identify where issues might occur
4. **Design**: Plan features before implementation
5. **Documentation**: Living documentation that can be updated

## Maintaining the Diagrams

When making code changes:
1. Update relevant sequence diagrams
2. Keep diagrams in sync with implementation
3. Add new diagrams for new features
4. Version control diagrams with code

## Additional Resources

- [PlantUML Official Site](https://plantuml.com/)
- [PlantUML Sequence Diagram Guide](https://plantuml.com/sequence-diagram)
- [PlantUML Language Reference](https://plantuml.com/guide)
- [Real World PlantUML Examples](https://real-world-plantuml.com/)

---

**Generated**: 2025-11-14
**Project**: BITS Pilani Mess Review System
**Format**: PlantUML (.puml)
