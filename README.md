# CampusConnect — Integrated Campus Management System

CampusConnect is a campus management solution built with Flutter and Firebase. It provides mobile and web management capabilities for campus communities, featuring role-based access control (Student, Staff, Admin), issue/complaint reporting with priority scoring and duplicate detection, event management, and automated notifications.

---

## 🏛️ Project Architecture

```
CampusConnect/
├── campus_connect_mobile/      # Flutter Mobile Application (Students & Staff)
├── campus_connect_admin/       # Flutter Web Application (Campus Administrators)
└── backend/                    # Firebase Suite
    ├── functions/              # Cloud Functions (Node.js 22 / TypeScript)
    ├── test/                   # Security Rules & Cloud Functions Unit Tests
    ├── firestore.rules         # Security Rules for Firestore
    ├── storage.rules           # Security Rules for Firebase Storage
    └── firebase.json           # Firebase CLI & Local Emulator Suite Configuration
```

- **`campus_connect_mobile`**: Cross-platform mobile app (Android / iOS) for students to submit complaints, track issue resolution statuses, view events, and receive push notifications; and for staff to manage events and departmental issues.
- **`campus_connect_admin`**: Web management dashboard for administrators to view campus metrics, manage users, triage and update complaint lifecycles, and publish campus-wide events.
- **`backend`**: Serverless backend powered by Firebase Firestore, Firebase Storage, Firebase Authentication, and Cloud Functions (user provisioning, automated welcome emails, duplicate complaint detection, automated priority calculation, and push notifications via FCM).

---

## ⚙️ Prerequisites

Ensure your development workstation has the following tools installed:

1. **Flutter SDK**: Version `3.12.x` or higher (compatible with Dart `^3.12.2`). Verify with:
   ```bash
   flutter doctor
   ```
2. **Node.js & npm**: Node.js `v20.x` or `v22.x` (LTS recommended) and npm `v10.x`+. Verify with:
   ```bash
   node -v
   npm -v
   ```
3. **Firebase CLI**: Install globally via npm:
   ```bash
   npm install -g firebase-tools
   ```
   Verify authentication with `firebase login`.
4. **Java Development Kit (JDK)**: JDK 17 or higher (required by the Firebase Emulator Suite and Android builds).
5. **Google Chrome**: For running the Flutter Web Admin Panel.
6. **Android Studio / Xcode**: For running the mobile application on Android Emulator or iOS Simulator.

---

## 🚀 Quick Start: Local Development Workflow

The repository is configured to run fully locally using the **Firebase Local Emulator Suite**. No cloud deployment or billing account is required for development and testing.

### 1. Clone the Repository

```bash
git clone https://github.com/<your-username>/CampusConnect.git
cd CampusConnect
```

### 2. Set Up the Backend & Cloud Functions

```bash
# Install root test dependencies
cd backend
npm install

# Install and build Cloud Functions
cd functions
npm install
npm run build
cd ..
```

#### Email & Environment Configuration
Cloud Functions include an email notification service (for user onboarding and verification). 
1. In `backend/functions/`, copy `.env.example` to create `.env`:
   ```bash
   cp functions/.env.example functions/.env
   ```
2. For local testing without external email servers, use the mock provider:
   ```env
   SMTP_HOST=mock
   SMTP_PORT=587
   SMTP_USER=mock-user
   SMTP_PASSWORD=mock-pass
   EMAIL_FROM="CampusConnect <no-reply@campusconnect.local>"
   ```
   *(Setting `SMTP_HOST=mock` simulates successful email delivery in emulator logs without sending actual network requests).*

### 3. Launch Firebase Emulators

From the `backend/` directory, start the Firebase Emulator Suite:

```bash
cd backend
firebase emulators:start
```

The emulators expose the following services locally:
| Service | Local URL / Port | Notes |
|---|---|---|
| **Emulator UI** | `http://127.0.0.1:4000` | Web dashboard to view Auth, Firestore, and Storage |
| **Authentication** | `127.0.0.1:9099` | User identity & authentication |
| **Cloud Functions** | `127.0.0.1:5001` | Express / TypeScript HTTP and background functions |
| **Cloud Firestore** | `127.0.0.1:8080` | Document database |
| **Cloud Storage** | `127.0.0.1:9199` | File and poster storage bucket |

---

## 💻 Running the Applications

### A. Admin Web Portal (`campus_connect_admin`)

The Admin Portal runs in Google Chrome and connects automatically to the local emulators when run in debug mode.

```bash
cd campus_connect_admin
flutter pub get
flutter run -d chrome
```

> **Emulator Connection**: The Admin Portal uses `127.0.0.1` to communicate with the local Firebase Auth, Firestore, Functions, and Storage emulators.

### B. Mobile Application (`campus_connect_mobile`)

Launch an Android Emulator or iOS Simulator, then:

```bash
cd campus_connect_mobile
flutter pub get
flutter run
```

> **Android Emulator Networking**: In `campus_connect_mobile/lib/main.dart`, the app routes Firebase connections through `10.0.2.2` when running on an Android emulator (which maps to the host machine's `127.0.0.1`). When running on physical devices or iOS simulators, configure the host IP appropriately.

---

## 🧪 Testing and Quality Assurance

### 1. Firestore Security Rules Tests
Unit tests validate role-based security rules (Students, Staff, Admin):

```bash
cd backend
# Run test suite with emulators running:
npm run test:rules

# Or automatically spin up emulators, execute rules tests, and tear down:
npm run test:rules:emulators
```

### 2. Cloud Functions & Logic Tests
Execute unit tests for complaint deduplication, priority calculation, and account provisioning:

```bash
cd backend
node --test test/test_account_creation.mjs
node --test test/test_priority_scoring.mjs
node --test test/test_complaint_duplicate_detection.mjs
```

### 3. Flutter Code Analysis & Tests

```bash
# Mobile application
cd campus_connect_mobile
flutter analyze
flutter test

# Admin Web portal
cd campus_connect_admin
flutter analyze
flutter test
```

---

## 🔐 Security & Configuration Guidelines

- **Firebase Client Configuration**:
  - `campus_connect_mobile/lib/firebase_options.dart`
  - `campus_connect_admin/lib/firebase_options.dart`
  - `android/app/google-services.json`
  These files provide standard client-side project identifiers. Server-side security is strictly enforced through `backend/firestore.rules` and `backend/storage.rules`. To connect to your own production Firebase instance, run `flutterfire configure`.
- **Private Credentials**:
  - Never commit service account private keys (`serviceAccountKey.json`) or real `.env` files with production SMTP credentials.
  - The repository's `.gitignore` rules prevent staging credentials, logs, and build artifacts.
- **Cloud Functions Deployments**:
  - Functions are configured for Node.js 22 runtime with strict ESLint linting before builds (`npm run lint` and `npm run build`).

---

## 📄 License

This project is licensed under the MIT License — see the repository license details for more information.
