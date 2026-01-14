# NovaSafe - Secure Family Digital Vault

<div align="center">

![NovaSafe Logo](./public/logo.png)

**Your Family's Digital Safe**

A modern, secure, and user-friendly digital vault application for managing passwords, documents, property papers, medical records, photos, and personal information with end-to-end encryption and advanced security features.

[![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=flat&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![React](https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB)](https://reactjs.org/)
[![Node.js](https://img.shields.io/badge/Node.js-43853D?style=flat&logo=node.js&logoColor=white)](https://nodejs.org/)

</div>

---

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Installation & Setup](#installation--setup)
- [Configuration](#configuration)
- [Architecture](#architecture)
- [Key Features in Detail](#key-features-in-detail)
- [API Documentation](#api-documentation)
- [Security Features](#security-features)
- [UI/UX Features](#uiux-features)
- [Project Structure](#project-structure)
- [Development](#development)
- [Deployment](#deployment)
- [Contributing](#contributing)
- [License](#license)

---

## 🎯 Overview

NovaSafe is a comprehensive digital vault application designed to help families securely store and manage their sensitive information. The application provides a beautiful, intuitive interface with enterprise-grade security features including end-to-end encryption, two-factor authentication, secure sharing, and more.

### Key Highlights

- 🔐 **End-to-End Encryption**: All data is encrypted before storage
- 🔑 **Secure Sharing**: Share items and folders with family members with permission controls
- 🛡️ **Two-Factor Authentication**: Enhanced security with TOTP-based 2FA
- 📱 **Responsive Design**: Works seamlessly on desktop, tablet, and mobile devices
- 🌙 **Dark Mode**: Beautiful dark theme with consistent styling
- 🌍 **Multi-language Support**: Available in English, Hindi, and Marathi
- 📁 **Organized Storage**: Organize items into custom folders (Safes)
- 🔍 **Advanced Search**: Quickly find items across your vault
- ⭐ **Favorites**: Mark important items for quick access

---

## ✨ Features

### Core Features

1. **Vault Management**
   - Create, edit, and delete vault items
   - Organize items into custom categories
   - Support for multiple item types (passwords, documents, notes, etc.)
   - Custom fields for each item
   - File attachments support

2. **Folder Management (Safes)**
   - Create custom folders to organize items
   - Nested folder structure
   - Color-coded folders for easy identification
   - Item count tracking per folder

3. **Secure Sharing**
   - Share individual items or entire folders
   - Permission-based access (View Only / Can Edit)
   - Multi-recipient sharing
   - Real-time sharing notifications
   - Revoke access anytime
   - Update permissions after sharing

4. **Two-Factor Authentication (2FA)**
   - TOTP-based authentication
   - QR code setup
   - Backup codes for recovery
   - Optional 2FA enforcement

5. **Security Features**
   - Auto-lock vault after inactivity
   - Biometric unlock support
   - Session management
   - Activity tracking
   - Secure password storage

6. **User Preferences**
   - Theme customization (Light/Dark)
   - Language selection (English, Hindi, Marathi)
   - Time format preferences
   - Notification settings
   - UI preferences

7. **Search & Filter**
   - Global search across all items
   - Filter by category
   - Filter by favorites
   - Sort by date, name, or category

---

## 🛠️ Tech Stack

### Frontend

- **Framework**: React 18.3.1 with TypeScript
- **Build Tool**: Vite 5.4.19
- **UI Library**: Radix UI components
- **Styling**: Tailwind CSS 3.4.17
- **State Management**: Redux Toolkit 2.9.0
- **Data Fetching**: TanStack React Query 5.83.0
- **Routing**: React Router DOM 6.30.1
- **Forms**: React Hook Form 7.61.1 with Zod validation
- **Animations**: Framer Motion 12.23.24
- **Icons**: Lucide React, React Icons
- **Internationalization**: i18next & react-i18next
- **Theme**: next-themes
- **Notifications**: Sonner (Toast notifications)

### Backend

- **Runtime**: Node.js
- **Framework**: Express.js
- **Database**: MongoDB with Mongoose
- **Authentication**: JWT (JSON Web Tokens)
- **Encryption**: Web Crypto API (RSA-OAEP, AES)
- **2FA**: TOTP (Time-based One-Time Password)

### Development Tools

- **Language**: TypeScript 5.8.3
- **Linting**: ESLint 9.32.0
- **Package Manager**: npm/yarn

---

## 🚀 Installation & Setup

### Prerequisites

- Node.js 18+ and npm/yarn
- MongoDB database (local or cloud)
- Google OAuth 2.0 credentials (for authentication)

### Frontend Setup

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd vault-ui
   ```

2. **Install dependencies**
   ```bash
   npm install
   # or
   yarn install
   ```

3. **Configure environment variables**
   Create a `.env` file in the root directory:
   ```env
   VITE_GOOGLE_CLIENT_ID=your-google-client-id
   VITE_AUTH_MOCK_MODE=false
   ```

4. **Start development server**
   ```bash
   npm run dev
   # or
   yarn dev
   ```

   The application will be available at `http://localhost:5173` (or the port Vite assigns)

### Backend Setup

1. **Navigate to backend directory**
   ```bash
   cd ../vault-backend/services/vault
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Configure environment variables**
   Create a `.env` file:
   ```env
   PORT=3123
   MONGODB_URI=mongodb://localhost:27017/vault
   JWT_SECRET=your-secret-key
   NODE_ENV=development
   ```

4. **Start backend server**
   ```bash
   npm run dev
   ```

   The API will be available at `http://localhost:3123`

### Database Setup

1. **Install MongoDB** (if not already installed)
2. **Create database**: The application will automatically create the database on first connection
3. **Collections**: The following collections are created automatically:
   - `vaultUsers` - User accounts
   - `vaultItems` - Vault items
   - `folders` - Folders/Safes
   - `shares` - Shared items and folders
   - `userKeys` - User public/private keys for sharing
   - `sessions` - Active user sessions

---

## ⚙️ Configuration

### App Configuration

The main configuration file is located at `src/config/app.config.ts`. Key configurations include:

#### App Metadata
```typescript
export const APP_CONFIG = {
  name: 'NovaSafe',
  tagline: 'Your Family\'s Digital Safe',
  defaultTheme: 'light',
  defaultLanguage: 'en',
  version: '1.0.0',
  // ...
};
```

#### Backend Configuration
```typescript
export const BACKEND_CONFIG: BackendConfig = {
  apiUrl: isProd 
    ? 'https://your-domain.com/api/vault/v' 
    : 'http://localhost:3123/v',
  timeout: 5000,
};
```

#### Authentication Configuration
```typescript
export const AUTH_CONFIG: AuthConfig = {
  googleClientId: 'your-google-client-id',
  authApiUrl: API_BASE_URL,
  mockMode: false,
  tokenStorageKey: 'vault_auth_token',
  userStorageKey: 'vault_user_data',
  tokenExpiration: '7d',
};
```

#### Primary Color Configuration
```typescript
export const PRIMARY_COLOR: PrimaryColorConfig = {
  hex: '#2563eb', // Blue
  hsl: '221 83 53',
};
```

### Feature Flags

Enable/disable features in `APP_CONFIG.features`:
```typescript
features: {
  enableFavorites: true,
  enableSearch: false,
  enableThemeSwitcher: true,
  enableLanguageSwitcher: true,
  enableExport: false,
  enableImport: false,
  enableEncryption: false,
}
```

---

## 🏗️ Architecture

### Frontend Architecture

```
vault-ui/
├── src/
│   ├── components/          # Reusable UI components
│   │   ├── ui/              # Shadcn UI components
│   │   ├── vault/           # Vault-specific components
│   │   └── folders/        # Folder-related components
│   ├── pages/               # Page components
│   │   └── settings/       # Settings page sections
│   ├── services/           # API services
│   ├── store/              # Redux store
│   ├── contexts/           # React contexts
│   ├── hooks/              # Custom React hooks
│   ├── types/              # TypeScript types
│   ├── lib/                # Utility functions
│   ├── config/             # Configuration files
│   └── i18n/               # Internationalization
└── public/                 # Static assets
```

### State Management

- **Redux Toolkit**: Global application state (vault items, folders, user preferences)
- **React Query**: Server state management (API data, caching, synchronization)
- **React Context**: Authentication state and theme management
- **Local Storage**: User preferences, theme, language settings

### Routing Structure

```
/                    → Redirects to /vault
/login              → Login page
/vault              → Main vault page (protected)
/folders            → Folders/Safes page (protected)
/folders/:id        → Folder details page (protected)
/shared             → Shared items page (protected)
/settings           → Settings page (protected)
/setup-2fa          → 2FA setup page (protected)
/verify-2fa         → 2FA verification page
/confirm-2fa        → 2FA confirmation page (protected)
```

---

## 🔑 Key Features in Detail

### 1. Vault Items Management

#### Supported Categories
- **Passwords**: Username, password, website URL, notes
- **Personal Documents**: ID numbers, issue/expiry dates, document scans
- **Property Documents**: Property addresses, registration dates, documents
- **Financial Records**: Account types, account numbers, institution names
- **Medical Records**: Record types, dates, providers, notes
- **Photos**: Albums, dates, descriptions
- **Notes**: Text content, tags, attachments
- **Miscellaneous**: Custom fields

#### Item Operations
- **Create**: Add new items with custom fields
- **Edit**: Modify existing items
- **Delete**: Remove items (soft delete)
- **View**: View item details in modal
- **Favorite**: Mark items as favorites
- **Share**: Share items with other users
- **Copy**: Copy field values to clipboard

### 2. Folder Management (Safes)

Folders help organize vault items into logical groups.

#### Folder Features
- **Create**: Create custom folders with names and descriptions
- **Rename**: Edit folder names inline
- **Delete**: Delete folders (with confirmation)
- **Color Coding**: Automatic color assignment based on folder name
- **Item Count**: Track number of items in each folder
- **Access Count**: Track how often folders are accessed
- **Share**: Share entire folders with permissions

### 3. Secure Sharing System

#### Sharing Features
- **Multi-recipient Sharing**: Share with multiple users at once
- **Permission Levels**:
  - **View Only**: Recipients can view but not edit
  - **Can Edit**: Recipients can view and edit items
- **Real-time Updates**: Changes reflect immediately
- **Permission Management**: Update permissions after sharing
- **Revoke Access**: Remove sharing access anytime
- **Shared Folders**: Add new items to shared folders

#### Sharing Flow
1. User selects item or folder to share
2. Enters recipient email(s)
3. System fetches recipient's public key
4. Item's encryption key is wrapped with recipient's public key
5. Share record is created in database
6. Recipient receives notification
7. Recipient can access shared item using their private key

#### Encryption Details
- **Key Wrapping**: RSA-OAEP encryption for sharing keys
- **End-to-End**: Only recipients can decrypt shared items
- **Integrity**: SHA-256 hashing for data integrity verification

### 4. Two-Factor Authentication (2FA)

#### 2FA Features
- **TOTP Setup**: QR code-based setup
- **Backup Codes**: Recovery codes for account access
- **Optional Enforcement**: Can be required or optional
- **Verification**: Time-based one-time password verification
- **Recovery**: Backup codes for account recovery

#### Setup Flow
1. User navigates to Settings → Security
2. Clicks "Enable 2FA"
3. QR code is generated
4. User scans with authenticator app (Google Authenticator, Authy, etc.)
5. User enters verification code
6. Backup codes are generated and displayed
7. 2FA is enabled

### 5. Auto-Lock Feature

#### Auto-Lock Configuration
- **Inactivity Timer**: Lock vault after specified minutes of inactivity
- **Activity Detection**: Monitors mouse, keyboard, scroll, and touch events
- **Lock Screen**: Password or biometric unlock
- **Configurable**: Set timer from 1 minute to several hours

#### How It Works
1. User sets auto-lock timer in settings
2. System monitors user activity
3. Timer resets on any activity
4. After inactivity period, vault locks automatically
5. User must enter password or use biometric to unlock

### 6. Search & Filter

#### Search Features
- **Global Search**: Search across all items
- **Real-time**: Results update as you type
- **Category Filter**: Filter by item category
- **Favorites Filter**: Show only favorited items
- **Sort Options**: Sort by date, name, or category

### 7. Settings & Preferences

#### Settings Sections

1. **Profile**
   - View user information
   - Update profile picture
   - Manage account details

2. **Vault Security**
   - Auto-lock configuration
   - Biometric unlock settings
   - Auto-backup preferences

3. **Two-Factor Authentication**
   - Enable/disable 2FA
   - View backup codes
   - Regenerate backup codes

4. **App Preferences**
   - Theme selection (Light/Dark)
   - Language selection
   - Time format preferences
   - Notification settings

5. **Connectivity**
   - Active sessions management
   - Device information
   - Session termination

6. **About**
   - App version
   - License information
   - Links to documentation

---

## 📡 API Documentation

### Authentication Endpoints

#### POST `/v/auth/google`
Google OAuth authentication
- **Request**: Google OAuth token
- **Response**: JWT token, user data

#### GET `/v/auth/me`
Get current user information
- **Headers**: `Authorization: Bearer <token>`
- **Response**: User object

#### POST `/v/auth/logout`
Logout current session
- **Headers**: `Authorization: Bearer <token>`

### Vault Items Endpoints

#### GET `/v/items`
Get all vault items for current user
- **Query Params**: `category`, `folderId`, `favorites`
- **Response**: Array of vault items

#### GET `/v/items/:id/getItem`
Get specific vault item
- **Response**: Vault item object

#### POST `/v/items/create`
Create new vault item
- **Request Body**: Item data (title, category, fields, etc.)
- **Response**: Created item

#### PUT `/v/items/:id`
Update vault item
- **Request Body**: Updated item data
- **Response**: Updated item

#### DELETE `/v/items/:id`
Delete vault item
- **Response**: Success message

#### POST `/v/items/:id/track`
Track item access
- **Response**: Updated access count

### Folder Endpoints

#### GET `/v/folders/list`
Get all folders for current user
- **Response**: Array of folders

#### GET `/v/folders/:id`
Get folder by ID with items
- **Response**: Folder object with items array

#### POST `/v/folders/create`
Create new folder
- **Request Body**: `{ name, description }`
- **Response**: Created folder

#### PUT `/v/folders/:id`
Update folder
- **Request Body**: Updated folder data
- **Response**: Updated folder

#### DELETE `/v/folders/:id`
Delete folder
- **Response**: Success message

### Sharing Endpoints

#### POST `/v/share/create`
Create a share
- **Request Body**: 
  ```json
  {
    "recipientEmail": "user@example.com",
    "shareType": "item" | "folder",
    "resourceId": "item-or-folder-id",
    "permission": "view" | "edit",
    "wrappedKey": "encrypted-key",
    "wrappedKeyIV": "iv",
    "message": "Optional message"
  }
  ```
- **Response**: Share object

#### GET `/v/share/list?type=received`
Get shares received by current user
- **Response**: Array of shares

#### GET `/v/share/list?type=sent`
Get shares sent by current user
- **Response**: Array of shares

#### POST `/v/share/revoke`
Revoke a share
- **Request Body**: `{ shareId }`
- **Response**: Success message

#### PATCH `/v/share/update`
Update share permission
- **Request Body**: `{ shareId, permission }`
- **Response**: Updated share

#### GET `/v/share/keys/public?email=user@example.com`
Get user's public key
- **Response**: Public key object

#### POST `/v/share/keys/public`
Save user's public key
- **Request Body**: `{ publicKey, keyAlgorithm }`
- **Response**: Success message

### Session Endpoints

#### GET `/v/sessions/active`
Get active sessions
- **Response**: Array of active sessions

#### POST `/v/sessions/terminate`
Terminate a session
- **Request Body**: `{ sessionId }`
- **Response**: Success message

---

## 🔒 Security Features

### Encryption

- **End-to-End Encryption**: All sensitive data is encrypted before storage
- **Key Management**: RSA-OAEP for key wrapping, AES for data encryption
- **Client-Side Encryption**: Encryption happens in the browser before sending to server
- **Secure Key Sharing**: Public key cryptography for sharing encrypted keys

### Authentication

- **Google OAuth 2.0**: Secure third-party authentication
- **JWT Tokens**: Stateless authentication with token expiration
- **Two-Factor Authentication**: TOTP-based 2FA for enhanced security
- **Session Management**: Track and manage active sessions

### Data Protection

- **Auto-Lock**: Automatic vault locking after inactivity
- **Biometric Unlock**: Support for biometric authentication
- **Secure Storage**: Encrypted storage of sensitive data
- **Access Control**: Permission-based access to shared items

### Best Practices

- **HTTPS Only**: All API communication over HTTPS
- **Token Expiration**: JWT tokens expire after 7 days
- **Input Validation**: All inputs validated on client and server
- **XSS Protection**: React's built-in XSS protection
- **CSRF Protection**: Token-based CSRF protection

---

## 🎨 UI/UX Features

### Design System

- **Modern UI**: Clean, modern interface inspired by 1Password, Notion, and Linear
- **Responsive Design**: Mobile-first approach with breakpoints for all devices
- **Dark Mode**: Full dark theme support with consistent styling
- **Animations**: Smooth transitions and micro-interactions
- **Accessibility**: WCAG compliant with keyboard navigation support

### Components

- **Shadcn UI**: High-quality, accessible component library
- **Custom Components**: Vault-specific components with consistent styling
- **Icons**: Lucide React icons throughout the application
- **Typography**: Consistent typography hierarchy
- **Colors**: Semantic color system with theme support

### User Experience

- **Intuitive Navigation**: Clear navigation structure
- **Quick Actions**: Floating action button for quick item creation
- **Empty States**: Helpful empty states with guidance
- **Loading States**: Skeleton loaders and progress indicators
- **Error Handling**: User-friendly error messages
- **Toast Notifications**: Non-intrusive notifications

---

## 📁 Project Structure

```
vault-ui/
├── public/                 # Static assets
│   ├── logo.png           # App logo
│   └── favicon.ico        # Favicon
├── src/
│   ├── components/        # React components
│   │   ├── ui/           # Shadcn UI components
│   │   ├── vault/        # Vault-specific components
│   │   └── folders/      # Folder components
│   ├── pages/            # Page components
│   │   └── settings/     # Settings sections
│   ├── services/         # API services
│   │   ├── api.ts        # Axios instance
│   │   ├── authAPI.ts    # Auth API
│   │   ├── folderAPI.ts  # Folder API
│   │   ├── shareAPI.ts   # Sharing API
│   │   └── shareCryptoService.ts  # Crypto operations
│   ├── store/            # Redux store
│   │   ├── index.ts      # Store configuration
│   │   ├── vaultSlice.ts # Vault state
│   │   └── vaultService.ts  # Vault actions
│   ├── contexts/         # React contexts
│   │   └── AuthContext.tsx  # Auth context
│   ├── hooks/            # Custom hooks
│   │   ├── useAutoLock.ts  # Auto-lock hook
│   │   └── useClipboard.ts  # Clipboard hook
│   ├── types/            # TypeScript types
│   │   └── vault.ts      # Vault types
│   ├── lib/              # Utilities
│   │   ├── icons.tsx     # Icon mappings
│   │   ├── theme.ts      # Theme utilities
│   │   └── utils.ts      # General utilities
│   ├── config/           # Configuration
│   │   └── app.config.ts # App configuration
│   ├── i18n/             # Internationalization
│   │   ├── locales/      # Translation files
│   │   └── index.ts      # i18n setup
│   ├── App.tsx           # Main app component
│   ├── main.tsx          # Entry point
│   └── index.css         # Global styles
├── .env                  # Environment variables
├── package.json          # Dependencies
├── tsconfig.json         # TypeScript config
├── tailwind.config.js    # Tailwind config
├── vite.config.ts        # Vite config
└── README.md             # This file
```

---

## 💻 Development

### Available Scripts

```bash
# Start development server
npm run dev

# Build for production
npm run build

# Build for development
npm run build:dev

# Preview production build
npm run preview

# Run linter
npm run lint
```

### Code Style

- **TypeScript**: Strict mode enabled
- **ESLint**: Code linting with React hooks rules
- **Prettier**: Code formatting (if configured)
- **Conventions**: 
  - PascalCase for components
  - camelCase for functions and variables
  - kebab-case for file names

### Adding New Features

1. **Create Component**: Add to `src/components/`
2. **Create Page**: Add to `src/pages/`
3. **Add API Service**: Add to `src/services/`
4. **Update Types**: Add types to `src/types/`
5. **Add Route**: Update `src/App.tsx`
6. **Add Translation**: Update `src/i18n/locales/`

### Testing

- Manual testing recommended
- Test on multiple browsers
- Test responsive design on different screen sizes
- Test dark/light themes
- Test with different user roles

---

## 🚢 Deployment

### Frontend Deployment

1. **Build the application**
   ```bash
   npm run build
   ```

2. **Deploy to hosting service**
   - Vercel, Netlify, or similar
   - Upload `dist/` folder contents
   - Configure environment variables

3. **Update API URL**
   - Update `BACKEND_CONFIG.apiUrl` in production
   - Or use environment variables

### Backend Deployment

1. **Set up server**
   - Node.js server (AWS, DigitalOcean, etc.)
   - MongoDB database (MongoDB Atlas recommended)

2. **Configure environment**
   - Set `NODE_ENV=production`
   - Configure MongoDB connection string
   - Set JWT secret

3. **Deploy**
   - Use PM2 or similar process manager
   - Configure reverse proxy (nginx)
   - Set up SSL certificate

### Environment Variables

**Frontend (.env)**
```env
VITE_GOOGLE_CLIENT_ID=your-client-id
VITE_AUTH_MOCK_MODE=false
```

**Backend (.env)**
```env
PORT=3123
MONGODB_URI=mongodb://...
JWT_SECRET=your-secret-key
NODE_ENV=production
```

---

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

### Contribution Guidelines

- Follow the existing code style
- Write clear commit messages
- Add comments for complex logic
- Update documentation as needed
- Test your changes thoroughly

---

## 📝 License

This project is proprietary software. All rights reserved.

---

## 📞 Support

For support, please contact the development team or open an issue in the repository.

---

## 🎯 Roadmap

### Planned Features

- [ ] Export/Import functionality
- [ ] Advanced encryption options
- [ ] Mobile app (React Native)
- [ ] Browser extension
- [ ] Team collaboration features
- [ ] Advanced analytics
- [ ] Backup and restore
- [ ] Password generator
- [ ] Security audit
- [ ] Breach monitoring

---

## 🙏 Acknowledgments

- **Shadcn UI** - Beautiful component library
- **Radix UI** - Accessible component primitives
- **Tailwind CSS** - Utility-first CSS framework
- **React** - UI library
- **TypeScript** - Type safety

---

<div align="center">

**Made with ❤️ for secure digital storage**

© 2024 NovaSafe. All rights reserved.

</div>
