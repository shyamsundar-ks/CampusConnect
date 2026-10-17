# CampusConnect — Mobile Application

The **CampusConnect Mobile Application** is built with Flutter and targets Android and iOS devices. It serves students and faculty/staff members for complaint filing, tracking, event viewing, and event management.

---

## 📱 Features

- **Authentication & Roles**: Student and Staff authentication with password change workflow on initial login.
- **Issue / Complaint Management**:
  - Submit issues with title, description, location, category, and image upload.
  - View individual issue timeline and live status changes (e.g. *Open*, *In Progress*, *Resolved*, *Closed*).
- **Event Hub**:
  - Browse campus-wide announcements and published events with poster thumbnails and full-screen preview.
  - Staff members can create, update, and manage departmental events with poster uploads.
- **Notifications**:
  - Live in-app notifications and background FCM notifications for status changes and event broadcasts.

---

## 🚀 Getting Started

### Prerequisites
- [Flutter SDK](https://docs.flutter.dev/get-started/install) (`^3.12.2` / Dart `^3.12.2`)
- Android Studio with Android SDK & Android Virtual Device (AVD), or Xcode (macOS only)
- Active Firebase Local Emulator Suite (or configured Firebase project)

### Installation

1. Install Flutter dependencies:
   ```bash
   flutter pub get
   ```

2. Run code analysis:
   ```bash
   flutter analyze
   ```

3. Run widget and unit tests:
   ```bash
   flutter test
   ```

### Running the App

Ensure the Firebase emulators are running on your host machine (see root `README.md`).

- **Android Emulator**:
  ```bash
  flutter run
  ```
  *Note: The app automatically connects to `10.0.2.2` for Firebase Auth, Firestore, Functions, and Storage when run in debug mode on an Android emulator.*

- **iOS Simulator / Physical Device**:
  If testing on physical devices, update the emulator host IP in `lib/main.dart` to your computer's local network IP.

---

## 📁 Project Structure

```
lib/
├── core/
│   ├── constants/       # App colors and styling constants
│   ├── models/          # Data models (Event, Complaint, Issue, User, Notification)
│   ├── services/        # Firebase Auth, Firestore, Storage, and Cloud Functions services
│   ├── theme/           # Material theme configuration
│   └── utils/           # Network image and URL utilities
├── screens/
│   ├── auth/            # Login, password reset, change password
│   ├── complaints/      # Issue reporting, list, and details
│   ├── events/          # Event feed, event form, poster viewer
│   ├── home/            # Dashboard landing
│   ├── main/            # Bottom navigation container
│   ├── notifications/   # User notifications
│   └── profile/         # User profile and account actions
└── widgets/             # Reusable UI widgets and components
```
