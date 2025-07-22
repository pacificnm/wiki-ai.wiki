# 🚀 Firebase Setup Guide

This guide walks you through setting up Firebase for the wiki-ai application from scratch.

---

## 📋 Prerequisites

- Firebase account (free tier is sufficient)
- Node.js project with firebase-admin dependency
- Access to Firebase Console

---

## 🔥 Firebase Console Setup

### 1. Create Firebase Project

1. Go to [Firebase Console](https://console.firebase.google.com/)
2. Click **"Create a project"**
3. Enter project name (e.g., `wiki-ai-production`)
4. Enable Google Analytics (optional)
5. Click **"Create project"**

### 2. Enable Authentication

1. In your Firebase project, go to **Authentication**
2. Click **"Get started"**
3. Go to **Sign-in method** tab
4. Enable desired providers:
   - ✅ **Email/Password** (recommended)
   - ✅ **Google** (optional)
   - ✅ **GitHub** (optional)

### 3. Create Service Account

1. Go to **Project Settings** (gear icon) → **Service accounts**
2. Click **"Generate new private key"**
3. Download the JSON file (keep it secure!)
4. The JSON contains your credentials:

```json
{
  "type": "service_account",
  "project_id": "your-project-id",
  "private_key_id": "key-id",
  "private_key": "-----BEGIN PRIVATE KEY-----\n...\n-----END PRIVATE KEY-----\n",
  "client_email": "firebase-adminsdk-xxxxx@your-project.iam.gserviceaccount.com",
  "client_id": "123456789",
  "auth_uri": "https://accounts.google.com/o/oauth2/auth",
  "token_uri": "https://oauth2.googleapis.com/token"
}
```

---

## 🌍 Environment Configuration

### 1. Create/Update `.env` File

Add these variables to your `.env` file:

```bash
# Firebase Admin SDK Configuration
FIREBASE_PROJECT_ID=your-project-id
FIREBASE_CLIENT_EMAIL=firebase-adminsdk-xxxxx@your-project.iam.gserviceaccount.com
FIREBASE_PRIVATE_KEY="-----BEGIN PRIVATE KEY-----\nYOUR_ACTUAL_PRIVATE_KEY_HERE\n-----END PRIVATE KEY-----\n"

# Optional Firebase services
FIREBASE_DATABASE_URL=https://your-project-id-default-rtdb.firebaseio.com
FIREBASE_STORAGE_BUCKET=your-project-id.appspot.com
```

### 2. Extract Values from Service Account JSON

From the downloaded JSON file, extract:
- `project_id` → `FIREBASE_PROJECT_ID`
- `client_email` → `FIREBASE_CLIENT_EMAIL`
- `private_key` → `FIREBASE_PRIVATE_KEY` (keep the `\n` characters!)

**⚠️ Important**: Never commit the `.env` file to version control!

---

## 🔧 Application Integration

### 1. Install Dependencies

```bash
npm install firebase-admin
```

### 2. Verify Configuration Files

Your project should already have:
- ✅ `/server/config/firebase.js` - Firebase initialization
- ✅ `/server/middleware/auth.js` - Authentication middleware

### 3. Test Firebase Connection

Start your server:
```bash
npm run server
```

Look for this log message:
```
Firebase Admin SDK initialized successfully
```

If you see errors, check your environment variables.

---

## 👤 User Management

### 1. Create Your First Admin User

1. **Sign up** through your frontend application first
2. **Get the user UID** from Firebase Console → Authentication → Users
3. **Set admin role** using Node.js script:

```javascript
// scripts/make-admin.js
import { setCustomClaims } from '../server/config/firebase.js';

const userUID = 'your-user-uid-from-firebase-console';

setCustomClaims(userUID, { role: 'admin' })
  .then(() => {
    console.log('User is now an admin!');
    process.exit(0);
  })
  .catch(error => {
    console.error('Error:', error);
    process.exit(1);
  });
```

Run the script:
```bash
node scripts/make-admin.js
```

### 2. Verify Admin Access

Test admin endpoints:
```bash
# Get Firebase ID token from your frontend
curl -H "Authorization: Bearer YOUR_FIREBASE_ID_TOKEN" \
     http://localhost:5000/api/admin/test
```

---

## 🧪 Testing Your Setup

### 1. Test Authentication Endpoint

Create a test route in your application:

```javascript
// In your routes file
import { authenticateToken, requireUser } from '../middleware/auth.js';

router.get('/test-auth', authenticateToken, requireUser, (req, res) => {
  res.json({
    message: 'Authentication successful!',
    user: {
      uid: req.user.uid,
      email: req.user.email,
      role: req.user.role
    }
  });
});
```

### 2. Test with Frontend

From your React app:
```javascript
import { getAuth } from 'firebase/auth';

const testAuth = async () => {
  const auth = getAuth();
  const user = auth.currentUser;
  
  if (user) {
    const token = await user.getIdToken();
    
    const response = await fetch('/api/test-auth', {
      headers: {
        'Authorization': `Bearer ${token}`
      }
    });
    
    console.log(await response.json());
  }
};
```

---

## 🚨 Troubleshooting

### Common Issues

#### "Firebase Admin SDK not initialized"
- ✅ Check environment variables are set correctly
- ✅ Ensure `initializeFirebase()` is called before routes
- ✅ Verify the private key format (should include `\n` characters)

#### "Invalid or expired token"
- ✅ Make sure client uses the same Firebase project
- ✅ Check that user is signed in on the frontend
- ✅ Verify token is being sent with `Bearer ` prefix

#### "Missing Firebase environment variables"
- ✅ All three required variables must be set: `FIREBASE_PROJECT_ID`, `FIREBASE_CLIENT_EMAIL`, `FIREBASE_PRIVATE_KEY`
- ✅ Check for typos in variable names
- ✅ Ensure `.env` file is in the correct location

#### "User not found"
- ✅ User must exist in Firebase Authentication
- ✅ Check the UID is correct
- ✅ Ensure user has signed up through your app first

### Debug Steps

1. **Check Environment Variables**:
```javascript
console.log('Firebase Config:', {
  hasProjectId: !!process.env.FIREBASE_PROJECT_ID,
  hasClientEmail: !!process.env.FIREBASE_CLIENT_EMAIL,
  hasPrivateKey: !!process.env.FIREBASE_PRIVATE_KEY,
});
```

2. **Test Token Verification**:
```javascript
import { verifyIdToken } from './config/firebase.js';

const testToken = async (token) => {
  try {
    const decoded = await verifyIdToken(token);
    console.log('Token valid:', decoded);
  } catch (error) {
    console.error('Token invalid:', error);
  }
};
```

3. **Check Firebase Console**:
   - Verify users exist in Authentication tab
   - Check custom claims in user details
   - Ensure service account has proper permissions

---

## 🔒 Security Considerations

### Production Checklist

- [ ] Use different Firebase projects for development/production
- [ ] Keep service account JSON files secure (never in version control)
- [ ] Use environment variables for all credentials
- [ ] Enable Firebase Security Rules for Firestore/Storage
- [ ] Set up proper CORS configuration
- [ ] Use HTTPS in production
- [ ] Regularly rotate service account keys
- [ ] Monitor authentication usage in Firebase Console

### Environment Variables Security

```bash
# .env file should have restrictive permissions
chmod 600 .env

# Add to .gitignore
echo ".env" >> .gitignore
echo ".env.local" >> .gitignore
```

---

## 🔗 Next Steps

After Firebase is working:

1. **Set up Firestore** (if using database features)
2. **Configure Storage** (if uploading files)
3. **Implement role-based access control** in your routes
4. **Add email verification** for new users
5. **Set up Firebase Cloud Functions** (if needed)

---

## 📚 Additional Resources

- [Firebase Setup Documentation](./Firebase) - Complete configuration reference
- [Authentication Middleware](./Middleware) - Details on auth middleware
- [Environment Variables](./Env) - All environment variables
- [Firebase Console](https://console.firebase.google.com/)
- [Firebase Admin SDK Docs](https://firebase.google.com/docs/admin/setup)
