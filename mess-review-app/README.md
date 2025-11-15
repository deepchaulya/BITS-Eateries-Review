# BITS Eateries Review - Frontend

React + Vite frontend application for the BITS Pilani Eateries Review System.

## Overview

A modern, responsive web application built with React 19 and Tailwind CSS v4 that allows BITS Pilani students to browse campus eateries, rate food items, and submit feedback.

## Tech Stack

- **Framework**: React 19.2.0
- **Build Tool**: Vite 7.2.2
- **Styling**: Tailwind CSS 4.1.17
- **Routing**: React Router DOM 7.9.6
- **HTTP Client**: Axios 1.13.2
- **Linting**: ESLint 9

## Features

### Student Features
- **Authentication**
  - Sign Up with BITS email validation
  - Sign In with email/password
  - Google OAuth2 integration
  - Protected routes with JWT authentication

- **Outlet Management**
  - Browse all campus outlets (Mess 1, Mess 2, FC, ANC, Rotunda, etc.)
  - View outlet details and available food items
  - Filter and search outlets

- **Rating System**
  - Rate food items (1-5 stars)
  - Write detailed reviews
  - Submit ratings anonymously or publicly
  - View average ratings and reviews
  - Track personal rating history on dashboard

- **Complaints**
  - Submit complaints about food quality or service
  - Track complaint status

### Admin Features
- **Admin Dashboard**
  - View all student complaints
  - Manage and delete inappropriate content
  - Monitor system feedback

## Prerequisites

- Node.js 16+ and npm

## Installation

1. Navigate to the frontend directory:
```bash
cd mess-review-app
```

2. Install dependencies:
```bash
npm install
```

## Running the Application

### Development Mode
```bash
npm run dev
```
The application will start at **http://localhost:5174**

### Build for Production
```bash
npm run build
```

### Preview Production Build
```bash
npm preview
```

### Lint Code
```bash
npm run lint
```

## Project Structure

```
src/
├── assets/          # Static assets (images, etc.)
├── components/      # Reusable UI components
├── context/         # React Context for state management
│   └── AuthContext.jsx  # Authentication state and user info
├── pages/           # Page components
│   ├── SignUp.jsx       # User registration page
│   ├── SignIn.jsx       # User login page
│   ├── Dashboard.jsx    # User dashboard with rating history
│   ├── Outlets.jsx      # Browse all outlets
│   ├── OutletDetails.jsx    # View outlet and rate food items
│   └── AdminComplaints.jsx  # Admin complaint management
├── services/        # API service layer
│   ├── api.js           # Axios configuration
│   └── authService.js   # Authentication API calls
├── App.jsx          # Main app component with routing
├── main.jsx         # Application entry point
└── index.css        # Global styles and Tailwind imports
```

## Environment Configuration

The frontend connects to the backend API at `http://localhost:8080` by default.

To change the API URL, update the baseURL in `src/services/api.js`:

```javascript
const API_URL = 'http://localhost:8080/api';
```

## Authentication Flow

1. User signs up with BITS email (@pilani.bits-pilani.ac.in)
2. Backend validates email domain and creates account
3. User receives JWT token upon successful login
4. Token is stored in localStorage
5. Protected routes check for valid token
6. Token is included in all API requests via Axios interceptors

## Available Routes

- `/` - Landing/Sign In page
- `/signup` - User registration
- `/signin` - User login
- `/dashboard` - Protected student dashboard
- `/outlets` - Browse all outlets (protected)
- `/outlet/:id` - View outlet details and rate food items (protected)
- `/admin/complaints` - Admin complaint management (protected, admin only)

## Key Components

### AuthContext
Provides authentication state and user information across the app:
- `user` - Current logged-in user
- `login(userData)` - Set user on login
- `logout()` - Clear user and token

### Protected Routes
Routes that require authentication automatically redirect to sign-in if user is not authenticated.

## API Integration

The frontend communicates with the backend via REST API:

### Authentication
- `POST /api/auth/signup` - Register new user
- `POST /api/auth/signin` - Login user

### Outlets
- `GET /api/outlets` - Get all outlets
- `GET /api/outlets/{id}` - Get outlet details
- `GET /api/outlets/{id}/food-items` - Get food items

### Ratings
- `POST /api/ratings` - Submit rating
- `GET /api/ratings/food-item/{id}` - Get ratings for food item
- `GET /api/ratings/user` - Get user's rating history
- `DELETE /api/ratings/{id}` - Delete rating

### Complaints
- `POST /api/complaints` - Submit complaint
- `GET /api/complaints` - Get all complaints (admin)
- `DELETE /api/complaints/{id}` - Delete complaint (admin)

## Styling

This project uses Tailwind CSS v4 with PostCSS for styling:
- Utility-first CSS framework
- Responsive design
- Custom color schemes
- Modern UI components

## Development Tips

1. **Hot Module Replacement (HMR)**: Vite provides instant updates during development
2. **React DevTools**: Use browser extension for debugging
3. **Console Logging**: Check browser console for API errors
4. **Network Tab**: Monitor API requests and responses

## Common Issues

### Port Already in Use
If port 5174 is already in use, Vite will automatically try the next available port (5175, 5176, etc.)

### CORS Errors
Ensure the backend is running and CORS is configured to allow `http://localhost:5174`

### Authentication Issues
- Check that JWT token is stored in localStorage
- Verify token is not expired
- Ensure backend is running on port 8080

## Building for Production

```bash
npm run build
```

This creates an optimized production build in the `dist` folder.

## Browser Support

Modern browsers with ES6+ support:
- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Contributing

When adding new features:
1. Create new components in `src/components/`
2. Add new pages to `src/pages/`
3. Update routing in `App.jsx`
4. Add API calls to `src/services/`
5. Follow existing code style and structure

## License

This project is developed for BITS Pilani students.
