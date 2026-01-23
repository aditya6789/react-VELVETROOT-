# Authentication System Documentation

## Overview
This React E-Commerce application includes a complete authentication system using **Supabase** for secure user authentication and data persistence.

## Features

### 🔐 **Authentication**
- User Registration with validation
- User Login with session management
- Protected Routes
- User Profile Management
- Logout functionality

### 🎨 **UI Features**
- Modern, responsive login/register forms
- Password visibility toggle
- Form validation with error messages
- Loading states
- User avatar integration
- User dropdown menu in navbar

### 🛡️ **Security Features**
- Email validation
- Password length requirements
- Duplicate email prevention
- Secure password hashing (handled by Supabase)
- JWT-based session management
- Protected route redirects

## Setup

Before using the authentication system, you need to set up Supabase:

1. **Create a Supabase project** at [https://supabase.com](https://supabase.com)
2. **Get your API keys** from Project Settings → API
3. **Create a `.env` file** in the root directory:
   ```env
   REACT_APP_SUPABASE_URL=your_supabase_project_url
   REACT_APP_SUPABASE_ANON_KEY=your_supabase_anon_key
   ```
4. **Restart your development server**

For detailed setup instructions, see [SUPABASE_SETUP.md](../SUPABASE_SETUP.md)

## How to Use

### 1. **Registration**
- Navigate to `/register`
- Fill out the form with:
  - Full Name (required)
  - Email (must be valid and unique)
  - Password (minimum 6 characters)
  - Confirm Password (must match)
- Agree to terms and conditions
- Click "Create Account"
- You'll be automatically logged in after successful registration

### 2. **Login**
- Navigate to `/login`
- Enter email and password
- Optionally check "Remember Me" for persistent session
- Click "Sign In"

### 3. **User Profile**
- Click on user avatar/name in navbar when logged in
- Select "My Profile" from dropdown
- View and edit profile information

### 4. **Logout**
- Click on user avatar/name in navbar
- Select "Logout" from dropdown

## Technical Implementation

### 📁 **File Structure**
```
src/
├── config/
│   └── supabase.js          # Supabase client configuration
├── context/
│   └── AuthContext.js       # Authentication context and logic
├── components/
│   ├── Navbar.jsx          # Updated with auth integration
│   └── ProtectedRoute.jsx  # Route protection component
└── pages/
    ├── Login.jsx            # Login page
    ├── Register.jsx         # Registration page
    └── Profile.jsx          # User profile page
```

### 🔧 **Authentication Context**
Located in `src/context/AuthContext.js`, provides:
- `user` - Current user object
- `loading` - Loading state
- `register(userData)` - Registration function
- `login(credentials)` - Login function
- `logout()` - Logout function
- `updateUser(data)` - Update user profile
- `isAuthenticated()` - Check if user is logged in

### 🛣️ **Protected Routes**
- Checkout page requires authentication
- Profile page requires authentication
- Redirects to login with return URL on access attempt

### 💾 **Data Storage**
- User authentication handled by Supabase
- User metadata stored in Supabase Auth
- Session managed automatically by Supabase
- Secure JWT tokens for authentication

### 🔄 **Session Management**
- Sessions are automatically managed by Supabase
- "Remember Me" functionality handled by Supabase session persistence
- Automatic session restoration on page reload
- Secure token-based authentication

## User Data Structure

```javascript
{
  id: "uuid-from-supabase",
  email: "user@example.com",
  name: "User Name",
  avatar: "https://ui-avatars.com/api/..."
}
```

## Development Notes

### 🔒 **Security Features**
- ✅ Passwords are automatically hashed by Supabase
- ✅ JWT tokens for secure authentication
- ✅ Email validation and verification
- ✅ Secure API communication

### 🚀 **Future Enhancements**
- Social login integration (Google, Facebook) via Supabase
- Two-factor authentication
- Password strength indicator
- Email verification (can be enabled in Supabase dashboard)
- Password reset functionality
- User roles and permissions

## Usage Examples

### Using Authentication in Components
```jsx
import { useAuth } from '../context/AuthContext';

function MyComponent() {
  const { user, isAuthenticated, logout } = useAuth();
  
  if (!isAuthenticated()) {
    return <div>Please log in</div>;
  }
  
  return (
    <div>
      <h1>Welcome, {user.name}!</h1>
      <button onClick={logout}>Logout</button>
    </div>
  );
}
```

### Creating Protected Routes
```jsx
import ProtectedRoute from '../components/ProtectedRoute';

<Route 
  path="/protected" 
  element={
    <ProtectedRoute>
      <ProtectedComponent />
    </ProtectedRoute>
  } 
/>
```

## Testing the System

1. **Registration Flow**:
   - Try registering with invalid emails
   - Test password mismatch
   - Verify duplicate email prevention
   - Check that user is automatically logged in after registration

2. **Login Flow**:
   - Test with valid credentials
   - Test "Remember Me" functionality
   - Test invalid credentials
   - Verify error messages

3. **Protected Routes**:
   - Access `/checkout` without login
   - Verify redirect to login
   - Confirm return to original page after login

4. **User Management**:
   - Update profile information
   - Test logout functionality
   - Check session persistence across page reloads

## Troubleshooting

### "Missing Supabase environment variables"
- Ensure `.env` file exists in root directory
- Check that variables start with `REACT_APP_`
- Restart development server after creating/updating `.env`

### Authentication not working
- Verify Supabase project is active
- Check API keys are correct
- Review Supabase dashboard logs for errors
- Ensure Supabase Auth is enabled in project settings

## Additional Resources

- [Supabase Documentation](https://supabase.com/docs)
- [Supabase Auth Guide](https://supabase.com/docs/guides/auth)
- [Supabase JavaScript Client](https://supabase.com/docs/reference/javascript/introduction)
