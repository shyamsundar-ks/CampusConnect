# CampusConnect — Admin Web Portal

The **CampusConnect Admin Portal** is a web-based dashboard built with Flutter Web for university administrators to monitor campus operations, oversee issues, manage user accounts, and publish official campus events.

---

## 💻 Features

- **Executive Dashboard**: Real-time KPI cards displaying Total Users, Total Complaints, Open Issues, and Upcoming Events.
- **User Management**:
  - Browse registered users across Student, Staff, and Admin roles.
  - Create new user accounts (dispatches automated welcome credentials email via Cloud Functions).
- **Complaint & Issue Resolution**:
  - Triage complaints across departments with automatic priority tags (*High*, *Medium*, *Low*).
  - Update issue status (*Open*, *In Progress*, *Resolved*, *Closed*) with status update logs.
- **Event Publishing**:
  - Create and publish campus-wide events with poster upload to Firebase Storage.
  - Cancel or update existing event schedules and venues.

---

## 🚀 Getting Started

### Prerequisites
- [Flutter SDK](https://docs.flutter.dev/get-started/install) (`^3.12.2` / Dart `^3.12.2`)
- Google Chrome browser
- Running Firebase Local Emulator Suite (or configured Firebase project)

### Installation

1. Install dependencies:
   ```bash
   flutter pub get
   ```

2. Run code analysis:
   ```bash
   flutter analyze
   ```

3. Run smoke / widget tests:
   ```bash
   flutter test
   ```

### Running the Admin Portal

Make sure the Firebase emulators are running (`firebase emulators:start` from the `backend/` folder).

Launch the Admin portal in Chrome:

```bash
flutter run -d chrome
```

> **Local Emulator Integration**: In debug mode on Web, the Admin Panel connects to `127.0.0.1` on ports `9099` (Auth), `8080` (Firestore), `5001` (Functions), and `9199` (Storage). Event poster URLs targeting emulator host configurations are automatically sanitized for web rendering.

---

## 📁 Project Structure

```
lib/
├── core/
│   ├── constants/       # App typography, spacing, and styling constants
│   ├── models/          # Admin models (AdminUser, Complaint, Event, Stats)
│   ├── services/        # Firebase Auth, Firestore, and Admin repository
│   └── utils/           # Image URL sanitizer and date formatting helpers
├── screens/
│   ├── auth/            # Admin sign-in screen
│   ├── complaints/      # Issue triage, filters, and status update modals
│   ├── dashboard/       # Overview metrics and charts
│   ├── events/          # Event management and creation
│   └── users/           # User listing and user invitation form
└── widgets/             # Reusable navigation drawers, cards, and data tables
```
