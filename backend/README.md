# CampusConnect — Backend Suite

The **CampusConnect Backend Suite** comprises Firebase security rules, Cloud Functions, and an automated test suite verifying rules and serverless workflows.

---

## 🏗️ Architecture

```
backend/
├── functions/               # Node.js 22 TypeScript Cloud Functions
│   ├── src/                 # Function sources (services, triggers, HTTPS endpoints)
│   ├── package.json         # Functions dependencies and scripts
│   ├── tsconfig.json        # TypeScript configuration
│   └── .env.example         # Environment variable template
├── test/                    # Security rules and unit tests
│   ├── firestore-rules.test.mjs
│   ├── test_account_creation.mjs
│   ├── test_complaint_duplicate_detection.mjs
│   └── test_priority_scoring.mjs
├── firestore.rules          # Firestore role-based security rules
├── storage.rules            # Firebase Storage security rules
├── firestore.indexes.json   # Composite index definitions
└── firebase.json            # Emulators and deployment configuration
```

---

## ⚙️ Prerequisites

- **Node.js**: `v20.x` or `v22.x` (LTS)
- **Firebase CLI**: `npm install -g firebase-tools`
- **Java JRE/JDK 17+**: Required by Firebase Local Emulator Suite

---

## 📦 Installation & Setup

1. **Install backend test dependencies**:
   ```bash
   cd backend
   npm install
   ```

2. **Install and build Cloud Functions**:
   ```bash
   cd backend/functions
   npm install
   npm run build
   ```

3. **Configure Environment Variables**:
   In `backend/functions/`:
   ```bash
   cp .env.example .env
   ```
   For local testing without an external SMTP provider, configure `SMTP_HOST=mock`:
   ```env
   SMTP_HOST=mock
   SMTP_PORT=587
   SMTP_USER=mock
   SMTP_PASSWORD=mock
   EMAIL_FROM="CampusConnect Admin <no-reply@campusconnect.local>"
   ```

---

## 🚀 Running Local Emulators

Start all emulators (Auth, Functions, Firestore, Storage, and UI):

```bash
cd backend
firebase emulators:start
```

- **Emulator UI**: [http://127.0.0.1:4000](http://127.0.0.1:4000)
- **Auth**: `127.0.0.1:9099`
- **Firestore**: `127.0.0.1:8080`
- **Functions**: `127.0.0.1:5001`
- **Storage**: `127.0.0.1:9199`

---

## 🧪 Testing

### 1. Firestore Security Rules
```bash
# Run tests against an active emulator
npm run test:rules

# Or run automated emulator spin-up, test execution, and teardown
npm run test:rules:emulators
```

### 2. Functional & Serverless Tests (Requires running emulators)
```bash
node --test test/test_account_creation.mjs
node --test test/test_priority_scoring.mjs
node --test test/test_complaint_duplicate_detection.mjs
```

### 3. Cloud Functions Linting
```bash
cd functions
npm run lint
```
