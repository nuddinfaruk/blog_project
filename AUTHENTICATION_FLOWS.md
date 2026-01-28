# 🔄 Authentication Flow Diagrams

## Registration Flow
```
┌─────────────────────────────────────────────────────────────────┐
│                     REGISTRATION PROCESS                         │
└─────────────────────────────────────────────────────────────────┘

Start
  ↓
Check if authenticated?
  ├─ YES → Redirect to home
  └─ NO → Show register form
           ↓
     Fill form:
     • Username
     • Email
     • Password
     • Confirm Password
     • Accept Terms
           ↓
     Submit form
           ↓
     Validate:
     ├─ Username unique? ✓
     ├─ Email unique? ✓
     ├─ Valid email format? ✓
     ├─ Password strong? ✓
     └─ Match confirmation? ✓
           ↓
     All valid?
     ├─ NO → Show errors, allow correction
     └─ YES → Create user
             Create profile
             Show success message
             Redirect to login
           ↓
        Login
```

## Login Flow
```
┌─────────────────────────────────────────────────────────────────┐
│                       LOGIN PROCESS                              │
└─────────────────────────────────────────────────────────────────┘

Start
  ↓
Enter credentials:
• Username
• Password
• (Optional) Remember me
  ↓
Submit form
  ↓
Validate:
├─ Username exists?
└─ Password correct?
  ↓
Valid?
├─ NO → Show error message
│        Allow retry
└─ YES → Create session
         Set remember cookie?
         Redirect to home
  ↓
Logged in! ✓
```

## Password Reset Flow
```
┌─────────────────────────────────────────────────────────────────┐
│                 PASSWORD RESET PROCESS                           │
└─────────────────────────────────────────────────────────────────┘

Start (Forgot Password)
  ↓
Enter email
  ↓
Submit
  ↓
Email exists?
├─ NO → Show generic message "Check your email"
└─ YES → Generate reset token
         Send email with reset link
         Show confirmation page
  ↓
User receives email
  ↓
Click reset link
  ↓
Token valid & not expired?
├─ NO → Show error page
│        Offer to request new link
└─ YES → Show password reset form
         ↓
     Enter new password
     Confirm password
         ↓
     Validate:
     ├─ Password strong?
     └─ Passwords match?
         ↓
     Valid?
     ├─ NO → Show errors
     └─ YES → Update password
             Show success page
             Link to login
  ↓
Login with new password ✓
```

## User Navigation Flow
```
┌─────────────────────────────────────────────────────────────────┐
│                    NAVIGATION PATHS                              │
└─────────────────────────────────────────────────────────────────┘

Unauthenticated User:
  Home → Register → Login → Home (authenticated)
    ↓
  Home → Login → Home (authenticated)
    ↓
  Login → Forgot Password → Email → Reset → Login → Home
    
Authenticated User:
  Home → Profile (edit account)
    ↓
  Home → User Profile (view other user)
    ↓
  Home → Logout → Home (unauthenticated)
    ↓
  Settings → Change Password → Logout → Login
```

## Page Hierarchy
```
Login/Register Pages:
  ├─ Login (/login/)
  │   ├─ Register link
  │   ├─ Forgot Password link
  │   └─ Success → Home
  │
  ├─ Register (/register/)
  │   ├─ Login link
  │   └─ Success → Login
  │
  └─ Password Reset Flow
      ├─ Request (/users/password-reset/)
      ├─ Sent Confirmation (/users/password-reset/done/)
      ├─ Confirm Form (/users/password-reset-confirm/<token>/)
      └─ Complete (/users/password-reset-complete/)
```

## Validation Flow
```
Registration Form Validation:

Username Field:
  Input → Length check (150 max)
       → Uniqueness check
       → Allowed characters check
       → Display errors if invalid

Email Field:
  Input → Format check
       → Uniqueness check
       → Display errors if invalid

Password Field:
  Input → Length check (8+ chars)
       → Uppercase check
       → Lowercase check
       → Number check
       → Real-time indicator
       → Display progress visually

Confirm Password:
  Input → Compare with password field
       → Display match status
       → Enable/disable submit button

Terms Checkbox:
  Check → Enable submit button
  Uncheck → Disable submit button
```

## Error Handling Flow
```
Form Submission:
  ↓
Client-side validation?
├─ FAIL → Show inline errors
│         Stay on form
└─ PASS → Submit to server
          ↓
     Server-side validation?
     ├─ FAIL → Show error messages
     │         Preserve form data
     │         Let user correct
     └─ PASS → Process request
               Redirect with success
```

## Session Management
```
Login:
  ├─ Create session in database
  ├─ Set session cookie
  ├─ Optional: Set remember-me cookie
  └─ Redirect to authenticated area

Logout:
  ├─ Delete session from database
  ├─ Clear session cookie
  ├─ Clear remember-me cookie
  └─ Redirect to home

Session Validation:
  └─ Check on every request
     ├─ Valid? → Continue
     └─ Invalid? → Redirect to login
```

## Email Flow
```
Password Reset Email:

User Request
  ↓
Generate secure token
  ↓
Create reset link: /reset/<uid>/<token>/
  ↓
Send email with link
  ├─ Development: Print to console
  └─ Production: Send via SMTP
  ↓
User receives email
  ↓
Click link
  ↓
Validate token
├─ Expired? → Show error
├─ Invalid? → Show error
└─ Valid? → Allow password reset
```

## Permission Flow
```
Page Access:

Public Pages:
  ├─ /login/
  ├─ /register/
  ├─ /password-reset/
  └─ All password reset confirmation pages

Protected Pages (login_required):
  ├─ /users/profile/
  └─ User-specific functionality

Redirect Logic:
  ├─ Not logged in + request protected → Redirect to /login/
  ├─ Logged in + request login page → Redirect to /home/
  └─ Any page + logout → Redirect to /home/
```

## Form State Management
```
Registration Form States:

INITIAL STATE:
  ├─ All fields empty
  ├─ Submit button enabled
  └─ No errors shown

FILLING STATE:
  ├─ Password: Real-time validation
  │   ├─ Shows progress indicator
  │   ├─ Marks met requirements ✓
  │   └─ Marks unmet requirements ×
  ├─ Email: Validation on blur
  ├─ Username: Validation on blur
  └─ Terms: Checkbox required

SUBMITTED STATE:
  ├─ All fields validated
  ├─ Errors shown if invalid
  ├─ Form data preserved
  └─ User can correct

SUCCESS STATE:
  ├─ Success message shown
  ├─ Redirect to login
  └─ Form reset
```

## Security Flow
```
Password Security:

Storage:
  ├─ User password → Hash (Django hashing)
  └─ Never stored plain text

Reset:
  ├─ User request → Generate token
  ├─ Token → Time-limited (24 hours)
  ├─ Token → Single-use
  └─ Token → Cryptographically secure

Validation:
  ├─ Password strength → Required
  ├─ CSRF tokens → On all forms
  ├─ Email verification → Required
  └─ Secure session → HTTP only
```

## Mobile Responsive Behavior
```
Desktop (> 992px):
  ├─ Full gradient background
  ├─ Centered card (450-500px wide)
  └─ Full navigation bar

Tablet (576-992px):
  ├─ Gradient background
  ├─ Slightly reduced card width
  └─ Responsive nav collapse

Mobile (< 576px):
  ├─ Full-width form
  ├─ Padding adjusted
  ├─ Touch-friendly buttons (44px+)
  ├─ Readable font sizes
  └─ Hamburger menu
```

---

## Quick Reference: What Happens Where

### /login/
```
Inputs:
  ├─ Username (text field)
  └─ Password (password field)

Buttons:
  ├─ Login Now
  ├─ Forgot Password? (link)
  └─ Register (link)

On Success: Redirect to home
On Failure: Show error message
```

### /register/
```
Inputs:
  ├─ Username (with help text)
  ├─ Email (with validation)
  ├─ Password (with strength indicator)
  ├─ Confirm Password
  └─ Terms checkbox

Real-time Feedback:
  └─ Password strength visualization

Buttons:
  ├─ Create Account
  └─ Login (link)

On Success: Redirect to login with message
On Failure: Show validation errors
```

### /users/password-reset/
```
Input:
  └─ Email address

On Success: Redirect to "done" page
Message: "Check your email for reset link"
```

### /users/password-reset-confirm/
```
Inputs:
  ├─ New Password
  └─ Confirm Password

Validation:
  ├─ Password strength
  ├─ Password match
  └─ Token validity

On Success: Redirect to "complete"
On Failure: Show error with options
```

---

**These flows show the complete authentication system with all validation, error handling, and success paths.**
