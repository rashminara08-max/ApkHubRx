# APKHub - Modern APK Download Website

A production-ready APK download platform built with **Next.js 16**, **React 19**, **Tailwind CSS**, and **Firebase**. Features a beautiful public website for browsing and downloading APKs, plus a complete admin dashboard for content management.

## Key Features

### Public Website
- **APK Grid Home Page** - Browse all APKs in a responsive 2-column grid
- **Advanced Search** - Real-time search across app names and descriptions
- **Category Filtering** - Filter APKs by category (Games, Productivity, Utilities, etc.)
- **Trending Section** - Most downloaded APKs this week
- **APK Details Page** - Full app information with screenshots carousel, version history, and download tracking
- **Smart Badges** - MOD/Original indicators and status badges
- **Contact Form** - Send messages to admin with Firebase storage
- **Responsive Design** - Mobile-first, works on all devices

### Admin Dashboard
- **Secure Authentication** - Firebase email/password login
- **Dashboard Stats** - View total APKs, downloads, categories, and messages
- **APK Management**
  - Add/Edit/Delete APKs
  - Upload app icons (via URL)
  - Manage screenshots and descriptions
  - Track download counts
  - Toggle MOD/Original versions
- **Category Management** - Create, edit, and delete categories
- **Message Management** - View and manage contact form submissions
- **Protected Routes** - All admin pages require authentication
- **Sidebar Navigation** - Clean, intuitive admin interface

## Tech Stack

- **Frontend**: Next.js 16 (App Router), React 19, TypeScript
- **Styling**: Tailwind CSS v4, shadcn/ui components
- **Backend**: Firebase (Authentication + Firestore)
- **Icons**: Lucide React
- **UI Components**: shadcn/ui (Button, Card, Input, Dialog, Select, Table, etc.)
- **Deployment**: Optimized for Vercel

## Quick Start

### 1. Clone & Install

```bash
git clone <your-repo>
cd apkhub
npm install
```

### 2. Configure Firebase

**Get your Firebase credentials:**
1. Go to [Firebase Console](https://console.firebase.google.com/)
2. Create a new project
3. Enable Authentication (Email/Password)
4. Create a Firestore Database (start in production mode)
5. Copy your config from Project Settings

**Add to code:**
Open `lib/firebase.ts` and paste your config:

```typescript
const firebaseConfig = {
  apiKey: "YOUR_API_KEY_HERE",
  authDomain: "YOUR_AUTH_DOMAIN_HERE",
  projectId: "YOUR_PROJECT_ID_HERE",
  storageBucket: "YOUR_STORAGE_BUCKET_HERE",
  messagingSenderId: "YOUR_MESSAGING_SENDER_ID_HERE",
  appId: "YOUR_APP_ID_HERE",
}
```

### 3. Create Admin User

In Firebase Console → Authentication → Create user with email/password.

### 4. Initialize Firestore Collections

Create three collections in Firestore:

**`categories`**
```json
{
  "name": "Games",
  "icon": "🎮",
  "createdAt": "timestamp"
}
```

**`apks`**
```json
{
  "name": "WhatsApp",
  "packageName": "com.whatsapp",
  "category": "communication",
  "version": "2.24.0",
  "size": "50 MB",
  "icon": "https://...",
  "description": "Messaging app",
  "downloadUrl": "https://example.com/app.apk",
  "isMod": false,
  "rating": 4.5,
  "downloads": 0,
  "changelog": "Bug fixes and improvements",
  "screenshots": ["https://...", "https://..."],
  "createdAt": "timestamp"
}
```

**`messages`**
```json
{
  "name": "John Doe",
  "email": "john@example.com",
  "message": "Great app!",
  "createdAt": "timestamp"
}
```

### 5. Start Development

```bash
npm run dev
```

Visit:
- **Public site**: http://localhost:3000
- **Admin login**: http://localhost:3000/admin/login

## Project Structure

```
app/
├── page.tsx                    # Home - APK grid with filters
├── apk/[id]/page.tsx          # APK details page
├── categories/page.tsx         # Categories browse
├── trending/page.tsx          # Trending APKs
├── about/page.tsx             # About page
├── contact/page.tsx           # Contact form
├── globals.css                # Global styles + design tokens
├── layout.tsx                 # Root layout
└── admin/
    ├── login/page.tsx         # Admin login page
    ├── dashboard/page.tsx     # Admin dashboard & stats
    ├── apks/page.tsx          # APK management table
    ├── categories/page.tsx    # Category management
    ├── messages/page.tsx      # Messages viewer
    └── settings/page.tsx      # Settings & info

components/
├── header.tsx                 # Sticky header with nav
├── apk-card.tsx              # Single APK card component
├── apk-grid.tsx              # Grid layout with filtering
├── admin-sidebar.tsx         # Admin navigation sidebar
├── apk-form-modal.tsx        # Add/Edit APK form dialog
└── ui/                       # shadcn/ui components

lib/
├── firebase.ts               # Firebase config & exports
└── firebase-hooks.ts         # useAuth hook

public/
└── icons/                    # Favicons
```

## Features Breakdown

### Home Page (`/`)
- Hero section with search
- Category dropdown filter
- Sort options (Latest, Popular, Name)
- Responsive 2-column APK grid
- Download count, rating, and MOD badges
- Loading skeletons

### APK Details (`/apk/[id]`)
- Large app icon
- Full description
- Screenshots carousel
- Version, size, download count
- Download URL handling
- Increment download counter on click
- MOD warning alert

### Categories (`/categories`)
- All categories from Firestore
- Click to filter home page
- Card-based layout

### Trending (`/trending`)
- Auto-sorts by download count
- Same grid as home

### Contact (`/contact`)
- Name, email, message form
- Saves to Firestore messages collection
- Success/error notifications

### Admin Login (`/admin/login`)
- Firebase email/password auth
- Redirects to dashboard on success
- Error toast notifications

### Admin Dashboard (`/admin/dashboard`)
- 4-stat cards (APKs, Downloads, Categories, Messages)
- Real-time data from Firestore
- Protected route (redirects if not logged in)

### APK Management (`/admin/apks`)
- Table with all APKs
- Search by name/package
- Edit button → opens form modal
- Delete with confirmation
- Add button → new APK form
- Form includes all fields (name, icon, screenshots, etc.)

### Category Management (`/admin/categories`)
- Add new categories inline
- Edit categories in-table
- Delete with confirmation
- Icons as emoji or text

### Messages (`/admin/messages`)
- Table of all contact form submissions
- View full message in dialog
- Delete message button
- Sorted by date (newest first)
- Email is clickable mailto link

### Settings (`/admin/settings`)
- System info display
- User email and ID
- Last sign-in date
- Configuration status
- Documentation

## Authentication Flow

```
User → Admin Login Page
         ↓
    Firebase Auth
         ↓
    useAuth Hook (checks onAuthStateChanged)
         ↓
    Is User Logged In?
         ├─ Yes → Redirect to Dashboard
         └─ No → Show Login Form
```

Admin routes use redirect() to protect pages - non-authenticated users are automatically redirected to login.

## Firestore Security Rules

```firestore
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    // Public read for APKs
    match /apks/{document=**} {
      allow read: if true;
      allow write: if false;
    }

    // Public read for categories
    match /categories/{document=**} {
      allow read: if true;
      allow write: if false;
    }

    // Public write for messages
    match /messages/{document=**} {
      allow create: if true;
      allow read, write: if false;
    }
  }
}
