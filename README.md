# CampusConnect

**Campus complaint management and event communication with AI-assisted duplicate detection.**

CampusConnect is a Flutter and Firebase application that connects students, staff, and campus administrators. It centralizes campus issue reporting, complaint resolution tracking, and event announcements through a mobile application and a web administration portal.

## Overview

Campus maintenance issues may be reported by several people independently, making it difficult for administrators to identify recurring problems and prioritize unresolved complaints.

CampusConnect addresses this by evaluating incoming complaints for potential duplicates, linking related reports to a shared issue, and calculating priority based on the number of affected users, the age of the issue, and detected safety risks. Users can follow the resolution progress while administrators manage complaints and campus events from a central dashboard.

## Key Features

### Mobile Application

- Sign in using an email address or institutional member code and password.
- Report campus issues with a title, description, location, and optional photo captured using the camera or selected from the gallery.
- View personal complaint history, filter complaints by status, and follow the resolution timeline.
- Browse published campus events, including posters, dates, times, and venues.
- Receive in-app notifications and Firebase Cloud Messaging push notifications for event and complaint updates.
- View profile information, change passwords, and sign out.
- Staff can create and manage their own campus events.

### Web Administration Portal

- Dashboard with user and complaint counts, pending and resolved complaints, and recent activity.
- Register student and staff accounts, with temporary passwords delivered through welcome emails.
- Search and view registered campus members.
- Monitor complaints, priority levels, associated reports, and affected users.
- Update complaint status through **Open**, **In Progress**, and **Closed**.
- View closed complaints and status history.
- Create, edit, publish, cancel, and delete campus events with poster images.

## AI-Assisted Complaint Processing

A key technical component is the hybrid duplicate detection and priority calculation implemented in the Firebase Cloud Functions backend.

### Duplicate Detection

1. Extract complaint entities, including asset, fault type, category, and normalized location.
2. Generate a semantic embedding of the complaint using Google's Gemini embedding model (`gemini-embedding-001`).
3. Compare the complaint against active issues using semantic similarity, token similarity, and entity compatibility checks.
4. Link a report to an existing issue when the matching criteria are satisfied; otherwise, create a new issue.
5. Use a Firestore transaction to record the report and update the associated issue.

If embedding generation is unavailable, the matching process can continue using deterministic entity and token evaluation. Closed issues are excluded from duplicate matching.

### Automatic Priority Calculation

Complaint priority is calculated using the following rule-based score:

```text
Priority score = (distinct reporter count × 10)
               + (min(elapsed whole days, 30) × 2)
               + (50 if a safety risk is detected)
```

| Priority | Condition |
| --- | --- |
| High | A safety risk is detected or the score is at least 50 |
| Medium | Score is at least 20 and below 50, without a detected safety risk |
| Low | Score is below 20, without a detected safety risk |

The elapsed-day component is bounded between 0 and 30 days. A scheduled Cloud Function recalculates priority every 12 hours for unresolved issues. This helps surface aging complaints even when no new reports are submitted.

> The Gemini integration is used for semantic similarity; priority scoring and safety-keyword detection are rule-based. Matching accuracy has not been quantified here.

## User Roles

| Role | Responsibilities |
| --- | --- |
| Student | Report issues, track submitted complaints, browse events, and receive notifications. |
| Staff | Access student-facing complaint and communication features; create, edit, and delete events they own. |
| Admin | Access the web administration portal, register campus members, oversee complaints and resolution history, and manage all events. |

The administration portal requires an active account with the `Admin` role. Event ownership is enforced for staff through Firestore and Storage rules.

## System Architecture

```mermaid
flowchart TD
    M["Mobile application<br/>Flutter / Dart"]
    A["Admin portal<br/>Flutter Web / Dart"]
    Auth["Firebase Authentication"]
    DB["Cloud Firestore"]
    S["Firebase Storage"]
    F["Cloud Functions<br/>TypeScript / Node.js"]
    G["Gemini Embeddings"]
    E["SMTP / Nodemailer"]
    N["Firebase Cloud Messaging"]

    M --> Auth
    A --> Auth
    M --> DB
    A --> DB
    M --> S
    A --> S
    M --> F
    A --> F
    F --> Auth
    F <--> DB
    F --> G
    F --> E
    F --> N
    N --> M
```

The two Flutter applications share a Firebase backend. Firestore snapshot listeners provide live updates for relevant application data, while Cloud Functions handle privileged account creation, complaint processing, notification delivery, and scheduled priority recalculation.

### Main Firestore Collections

| Collection | Purpose |
| --- | --- |
| `USERS` | User profiles, roles, account status, and notification tokens |
| `ISSUES` | Shared campus issues, priority, and resolution status |
| `ISSUE_REPORTS` | Individual reports associated with issues |
| `ISSUE_STATUS_HISTORY` | Issue status changes and timestamps |
| `EVENTS` | Campus event details and poster references |
| `NOTIFICATIONS` | User-specific event and complaint notifications |

Separating individual reports from shared issues allows multiple affected users to follow the same complaint resolution process.

## Technology Stack

| Layer | Technologies |
| --- | --- |
| Mobile application | Flutter, Dart |
| Administration portal | Flutter Web, Dart |
| Backend | Firebase Cloud Functions (2nd generation), TypeScript, Node.js 22 |
| Authentication | Firebase Authentication |
| Database | Cloud Firestore |
| File storage | Firebase Storage |
| Notifications | Firebase Cloud Messaging, Flutter Local Notifications |
| AI integration | Google Gemini Embeddings, Google Gen AI SDK |
| Email | Nodemailer, SMTP |
| Local development | Firebase Local Emulator Suite |
| Security rule testing | Node.js test runner, Firebase Rules Unit Testing |

## Security and Access Control

The repository includes Firestore and Storage security rules, together with server-side authorization checks for privileged Cloud Functions.

- Password verification is handled by Firebase Authentication.
- Client writes to user roles and account statuses are blocked; account creation is performed through an authorized backend function.
- The account creation function checks the administrator's role and active status, validates input, and checks for existing email addresses and member codes.
- Notifications are restricted to their respective owners for reading, marking as read, and deletion.
- Administrators can manage all events; staff event writes are restricted to events and poster directories they own.
- Complaint processing checks authentication and active account status before accepting a report.
- Sensitive environment files and service account credentials are excluded by the repository's Git ignore rules.

### Current Security Scope

This is a development project, not a security-audited production deployment. The current rules allow authenticated users to read complaint issues, reports, and status history, and to read and write complaint image objects. Per-reporter access restrictions for these resources and additional protections for the public member-code lookup should be reviewed before a production deployment.

## Repository Structure

```text
CampusConnect/
├── campus_connect_mobile/       # Flutter mobile application
│   └── lib/
│       ├── core/               # Models, services, and application theme
│       ├── screens/            # Authentication, complaints, events, profile
│       └── widgets/
├── campus_connect_admin/        # Flutter web administration portal
│   └── lib/
│       ├── core/               # Models, repository, and application theme
│       ├── screens/            # Dashboard, users, complaints, events
│       └── widgets/
└── backend/
    ├── functions/
    │   ├── src/
    │   │   ├── config/
    │   │   ├── services/
    │   │   ├── utils/
    │   │   └── index.ts
    │   └── .env.example
    ├── test/
    ├── firebase.json
    ├── firestore.rules
    ├── firestore.indexes.json
    └── storage.rules
```

## Getting Started

### Prerequisites

- Flutter SDK with Dart SDK compatible with `^3.12.2`
- Android Studio and an Android emulator for the mobile application
- Google Chrome for the administration portal
- Node.js 22 and npm
- Firebase CLI and a Java runtime compatible with the Firestore emulator
- Git

Verify the Flutter installation with `flutter doctor`.

### 1. Clone the Repository

```bash
git clone https://github.com/shyamsundar-ks/CampusConnect.git
cd CampusConnect
```

### 2. Configure the Firebase Backend

Install the backend and Cloud Functions dependencies from the repository root:

```bash
cd backend
npm install
cd functions
npm install
```

Copy the provided `backend/functions/.env.example` file to `backend/functions/.env` and configure your local environment:

```dotenv
SMTP_HOST=mock
SMTP_PORT=587
SMTP_USER=
SMTP_PASSWORD=
EMAIL_FROM=
GEMINI_API_KEY=your_api_key
```

- `SMTP_HOST=mock` simulates successful welcome email delivery without sending real emails.
- Configure a real SMTP provider to send welcome emails.
- Supply your own Gemini API key for semantic embedding generation. The complaint matching code includes a deterministic fallback for embedding failures.
- Do not commit your `.env` file or service account credentials. Use synthetic complaint data when testing the external embedding service.

The repository includes Firebase configuration files for an existing Firebase project. To use an independent Firebase project, configure the Firebase project in `backend/.firebaserc` and regenerate `lib/firebase_options.dart` for both Flutter applications using FlutterFire CLI. Ensure the project IDs match.

### 3. Start the Firebase Emulators

From `backend/functions/`:

```bash
npm run build
cd ..
firebase emulators:start
```

| Emulator | Port |
| --- | --- |
| Emulator UI | 4000 |
| Authentication | 9099 |
| Firestore | 8080 |
| Cloud Functions | 5001 |
| Storage | 9199 |

Open the Emulator UI at [http://localhost:4000](http://localhost:4000).

For the initial admin account, create an email/password user in the Authentication emulator and create a matching `USERS/{uid}` Firestore document with its Authentication UID, email, name, member code, department, phone, `role: "Admin"`, `status: "Active"`, and `created_at` timestamp. The admin can then register students and staff through the portal. With mock email enabled, no welcome email reaches the new user; for local login testing, set a known test password for the account in the Authentication emulator (or use a configured SMTP provider).

### 4. Run the Admin Portal

Open a separate terminal at the repository root:

```bash
cd campus_connect_admin
flutter pub get
flutter run -d chrome
```

### 5. Run the Mobile Application

Start an Android emulator and open another terminal at the repository root:

```bash
cd campus_connect_mobile
flutter pub get
flutter devices
flutter run -d <android-device-id>
```

Replace `<android-device-id>` with the device identifier shown by `flutter devices`.

Both apps default to local Firebase emulators in development builds. The Android emulator connects using `10.0.2.2`, while the web admin portal connects using `127.0.0.1`.

### Firebase Cloud Mode

For a separately configured Firebase cloud project, the apps support opting out of local emulators using:

```bash
flutter run --dart-define=USE_FIREBASE_EMULATOR=false
```

Cloud operation requires properly configured Firebase services, deployed Functions and security rules, required Firestore indexes, email credentials, and Firebase Cloud Messaging setup. Push notification delivery needs an appropriately configured cloud messaging environment; the local emulators alone do not reproduce the full FCM service.

## Testing

The backend includes automated Firestore security rule tests covering access to profiles, events, notifications, complaints, and status history.

With the Firestore emulator running on port 8080:

```bash
cd backend
npm install
npm run test:rules
```

On Windows, an additional repository script starts the Firestore emulator and runs the tests:

```bash
npm run test:rules:emulators
```

To compile the TypeScript backend:

```bash
cd backend/functions
npm run build
```

The committed Firestore index definition is currently empty. Cloud deployments may require composite indexes for the application's multi-field queries. The setup and tests above are based on the repository configuration; they have not been executed as part of this documentation review.

## Screenshots

### Mobile Application

<p align="center">
  <img src="screenshots/mobile-home.png" width="23%">
  <img src="screenshots/report-issue.png" width="23%">
  <img src="screenshots/my-complaints.png" width="23%">
  <img src="screenshots/campus-events.png" width="23%">
</p>

### Admin Portal

#### Dashboard

![Admin Dashboard](screenshots/admin-dashboard.png)

#### Complaint Management

![Complaint Management](screenshots/admin-complaints.png)


## Project Status

CampusConnect brings together mobile issue reporting, shared complaint tracking, event management, and AI-assisted duplicate matching in a single project. Further work should focus on production access control, deployment configuration, and end-to-end validation.

