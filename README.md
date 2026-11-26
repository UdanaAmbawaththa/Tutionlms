# Tuition LMS — Learning Management System

A responsive, industry-standard Learning Management System built with **HTML, CSS, JavaScript (ES Modules)**, and **Firebase** (Authentication, Cloud Firestore, and Firebase Storage).

> Created by **Udana Ambawaththa**

---

## Key Features

- **Role-Based Access Control**
  - **Student Access:** Students sign in using **only a Student Access Password** and can only access the **Student Panel** (Admin Panel is completely hidden and blocked).
  - **Administrator Access:** Admins authenticate with email & password and can access **both** the **Admin Panel** and the **Student Panel** via the topbar panel switcher.
- **Student Learning Portal**
  - Search by title, topic, subject, or description.
  - Filter by Subject pills and Grade/Batch.
  - Sort by Newest, Title (A–Z), or Most Downloaded.
  - Built-in **PDF Preview Modal** and one-click **Download PDF** with download counter.
- **Administrative Control Panel**
  - **Publish Material:** Drag-and-drop `.pdf` upload with progress bar (or link an external PDF URL).
  - **Manage Materials:** View, edit metadata, or delete published PDFs.
  - **Subjects & Access:** Create/remove subjects dynamically.
- **Dual Backend Support**
  - **Local Demo Mode (Out-of-the-box):** Runs immediately using `IndexedDB` + `localStorage` with sample downloadable PDFs before Firebase keys are added.
  - **Firebase Live Mode:** Automatically activates once you replace the placeholder config in `js/firebase-config.js`.

---

## Connecting Your Firebase Project

1. Go to the [Firebase Console](https://console.firebase.google.com/) and create a project.
2. Register a **Web App** and copy your `firebaseConfig` object into `js/firebase-config.js` (`FIREBASE_CONFIG`).
3. Enable **Authentication → Sign-in method → Email/Password**.
4. In **Authentication → Users**, add two accounts:
   - **Admin account:** e.g. `admin@tuition.lms` (must match `AUTH_ROLES.ADMIN_EMAILS` in `js/firebase-config.js`).
   - **Student access account:** `student@tuition.lms` (must match `AUTH_ROLES.STUDENT_AUTH_EMAIL` in `js/firebase-config.js`). The password you set for this user is the single password students type into the Student Access screen.
5. Enable **Cloud Firestore** and publish the security rules from `firestore.rules`.
6. Enable **Firebase Storage** and publish the security rules from `storage.rules`.
7. Optionally add initial subjects in the `subjects` collection (or log in as Admin and add them via **Subjects & Access**).

---

## Running Locally

You can **double-click `index.html`** directly in Windows Explorer / your browser to open and test the LMS immediately in Local Demo Mode.

When using **Live Firebase Mode**, serve the project over HTTP/HTTPS (e.g., Firebase Hosting, `npx serve .`, or `python -m http.server 8080`).

### Demo Mode Credentials (when Firebase keys are not yet set)
- **Student Password:** `student123`
- **Admin Login:** `admin@tuition.lms` / `admin123`
