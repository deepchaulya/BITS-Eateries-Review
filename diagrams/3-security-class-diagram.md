# Security Components Class Diagram

This diagram shows the security layer including JWT authentication, OAuth2, and Spring Security configuration.

```mermaid
classDiagram
    %% Security Configuration
    class SecurityConfig {
        -CustomUserDetailsService userDetailsService
        -JwtAuthenticationFilter jwtAuthenticationFilter
        -OAuth2LoginSuccessHandler oAuth2LoginSuccessHandler
        +filterChain(HttpSecurity) SecurityFilterChain
        +authenticationManager(AuthenticationConfiguration) AuthenticationManager
        +passwordEncoder() PasswordEncoder
        +corsConfigurationSource() CorsConfigurationSource
    }

    class CorsConfig {
        +addCorsMappings(CorsRegistry) void
    }

    class AppConfig {
        +passwordEncoder() BCryptPasswordEncoder
    }

    %% JWT Components
    class JwtUtil {
        -String SECRET_KEY
        -long EXPIRATION_TIME
        +generateToken(String) String
        +extractUsername(String) String
        +validateToken(String, UserDetails) Boolean
        +extractExpiration(String) Date
        -extractClaim(String, Function) T
        -isTokenExpired(String) Boolean
    }

    class JwtAuthenticationFilter {
        -JwtUtil jwtUtil
        -CustomUserDetailsService userDetailsService
        +doFilterInternal(HttpServletRequest, HttpServletResponse, FilterChain) void
        -getJwtFromRequest(HttpServletRequest) String
    }

    %% UserDetails Implementation
    class CustomUserDetails {
        -Long id
        -String email
        -String password
        -Collection~GrantedAuthority~ authorities
        -boolean enabled
        +getUsername() String
        +getPassword() String
        +getAuthorities() Collection~GrantedAuthority~
        +isAccountNonExpired() boolean
        +isAccountNonLocked() boolean
        +isCredentialsNonExpired() boolean
        +isEnabled() boolean
        +getId() Long
    }

    class CustomUserDetailsService {
        -UserRepository userRepository
        +loadUserByUsername(String) UserDetails
    }

    %% OAuth2 Components
    class OAuth2LoginSuccessHandler {
        -UserRepository userRepository
        -JwtUtil jwtUtil
        +onAuthenticationSuccess(HttpServletRequest, HttpServletResponse, Authentication) void
        -getOrCreateUser(OAuth2User) User
    }

    %% Spring Security Interfaces
    class UserDetails {
        <<interface>>
        +getUsername() String
        +getPassword() String
        +getAuthorities() Collection~GrantedAuthority~
        +isAccountNonExpired() boolean
        +isAccountNonLocked() boolean
        +isCredentialsNonExpired() boolean
        +isEnabled() boolean
    }

    class UserDetailsService {
        <<interface>>
        +loadUserByUsername(String) UserDetails
    }

    class OncePerRequestFilter {
        <<abstract>>
        +doFilterInternal(HttpServletRequest, HttpServletResponse, FilterChain) void
    }

    class AuthenticationSuccessHandler {
        <<interface>>
        +onAuthenticationSuccess(HttpServletRequest, HttpServletResponse, Authentication) void
    }

    %% Entity (from domain model)
    class User {
        -Long id
        -String name
        -String email
        -String password
        -Role role
        -Boolean emailVerified
        -String provider
        -String providerId
        -Boolean isActive
    }

    class Role {
        <<enumeration>>
        STUDENT
        ADMIN
    }

    %% Repository
    class UserRepository {
        <<interface>>
        +findByEmail(String) Optional~User~
        +existsByEmail(String) boolean
    }

    %% Relationships and Dependencies
    SecurityConfig ..> CustomUserDetailsService : uses
    SecurityConfig ..> JwtAuthenticationFilter : configures
    SecurityConfig ..> OAuth2LoginSuccessHandler : uses

    JwtAuthenticationFilter --|> OncePerRequestFilter : extends
    JwtAuthenticationFilter ..> JwtUtil : uses
    JwtAuthenticationFilter ..> CustomUserDetailsService : uses

    CustomUserDetails ..|> UserDetails : implements
    CustomUserDetailsService ..|> UserDetailsService : implements
    CustomUserDetailsService ..> UserRepository : uses
    CustomUserDetailsService ..> User : loads
    CustomUserDetailsService ..> CustomUserDetails : creates

    OAuth2LoginSuccessHandler ..|> AuthenticationSuccessHandler : implements
    OAuth2LoginSuccessHandler ..> UserRepository : uses
    OAuth2LoginSuccessHandler ..> JwtUtil : uses
    OAuth2LoginSuccessHandler ..> User : manages

    User --> Role : has

    %% AuthService uses security components
    class AuthService {
        -UserRepository userRepository
        -PasswordEncoder passwordEncoder
        -JwtUtil jwtUtil
        -AuthenticationManager authenticationManager
    }

    AuthService ..> UserRepository : uses
    AuthService ..> JwtUtil : uses
```

## Security Flow:

### 1. JWT Authentication Flow:
1. **Client Login**: User sends credentials to `/api/auth/signin`
2. **AuthService**: Validates credentials using AuthenticationManager
3. **JwtUtil**: Generates JWT token for authenticated user
4. **AuthResponse**: Returns token to client
5. **Subsequent Requests**: Client includes token in Authorization header
6. **JwtAuthenticationFilter**: Intercepts requests, validates token
7. **Security Context**: Sets authentication in Spring Security context

### 2. OAuth2 Authentication Flow:
1. **Client**: Initiates OAuth2 login (e.g., Google)
2. **Spring Security**: Handles OAuth2 handshake
3. **OAuth2LoginSuccessHandler**: Called on successful OAuth2 authentication
4. **User Creation/Retrieval**: Gets or creates user in database
5. **JwtUtil**: Generates JWT token
6. **Redirect**: Redirects to frontend with token

### 3. Request Authorization:
1. **JwtAuthenticationFilter**: Extracts and validates JWT from request
2. **CustomUserDetailsService**: Loads user details from database
3. **Security Context**: Populates with authenticated user
4. **SecurityConfig**: Enforces role-based access control
   - PUBLIC: `/api/auth/**`
   - AUTHENTICATED: `/api/outlets/**`, `/api/ratings/**`, `/api/complaints/user`
   - ADMIN: `/api/complaints/all`, `/api/complaints/resolve/**`

## Key Security Features:

### JWT (JSON Web Token)
- Token-based authentication
- Stateless sessions
- Configurable expiration
- HMAC signature verification

### Password Encryption
- BCrypt password encoder
- One-way hashing with salt
- Secure password storage

### OAuth2 Integration
- Google OAuth2 login support
- Automatic user provisioning
- JWT token generation for OAuth users

### CORS Configuration
- Cross-Origin Resource Sharing enabled
- Configured allowed origins
- Credential support

### Role-Based Access Control
- STUDENT role: Can create ratings and complaints
- ADMIN role: Can manage all complaints, resolve issues
- Method-level security with `@PreAuthorize`

## Spring Security Components:

- **SecurityFilterChain**: Configures HTTP security
- **AuthenticationManager**: Authenticates credentials
- **PasswordEncoder**: Encrypts/verifies passwords
- **OncePerRequestFilter**: Ensures filter executes once per request
- **UserDetails**: Represents authenticated user
- **UserDetailsService**: Loads user-specific data
