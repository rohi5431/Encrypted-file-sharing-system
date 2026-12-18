# Secure File Sharing System with AI-Powered Security

A secure file-sharing platform that enables users to upload, encrypt, store, and share files with controlled access. The system combines authentication, authorization, AES-256 encryption, OTP-based verification, and AI-powered security mechanisms to protect sensitive information and detect suspicious activities.

The platform also incorporates an intelligent security layer featuring Data Loss Prevention (DLP), behavioral anomaly detection, and real-time administrative alerts.

---

## Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [Technology Stack](#technology-stack)
- [System Architecture](#system-architecture)
- [AI-Powered Security Layer](#ai-powered-security-layer)
- [Core Application Workflows](#core-application-workflows)
- [API Overview](#api-overview)
- [Error Handling](#error-handling)
- [Screenshots](#screenshots)
- [Project Structure](#project-structure)
- [Environment Configuration](#environment-configuration)
- [Installation and Setup](#installation-and-setup)
- [Future Improvements](#future-improvements)
- [Author](#author)

---

## Overview

The Secure File Sharing System is designed to provide a reliable and secure environment for managing and sharing sensitive files.

Unlike conventional file-sharing applications, the platform integrates multiple security mechanisms throughout the file lifecycle, from upload and validation to encryption, storage, and authorized access.

### Key Highlights

- Secure authentication using JWT and Google OAuth 2.0.
- Role-based access control for users and administrators.
- AES-256 streaming encryption for file protection.
- OTP-based verification for controlled file sharing.
- AI-powered sensitive information detection.
- Behavioral anomaly detection using a custom heuristic engine.
- Real-time security notifications through Socket.io.
- Secure file storage using local storage or AWS S3.
- Centralized application security and error handling.

---

## Key Features

### 1. Authentication and Authorization

- JWT-based authentication.
- Secure user registration and login.
- Google OAuth 2.0 integration.
- Password hashing using bcrypt.
- Role-based access control (User and Admin).
- Protected frontend and backend routes.

### 2. Secure File Management

- Secure file upload and download.
- AES-256 streaming encryption before storage.
- Encrypted file storage using local storage or AWS S3.
- Secure file decryption for authorized users.
- Unique encrypted file identifiers.
- Controlled file-sharing functionality.

### 3. OTP-Based Secure Sharing

- OTP verification for shared file access.
- Email-based identity verification.
- Time-bound access tokens.
- Controlled access to shared resources.

### 4. AI-Powered Security

- AI-based Data Loss Prevention (DLP) scanning.
- Detection of sensitive information before file encryption.
- Regex-based fallback scanning.
- Custom heuristic engine for suspicious activity detection.
- Real-time administrative security alerts.

### 5. Administrative Dashboard

- View registered users.
- Monitor uploaded files.
- Access administrative security notifications.
- Monitor suspicious user activities.
- Scheduled administrative reports using cron jobs.
- Role-restricted administrative endpoints.

### 6. Application Security

- API rate limiting.
- HTTP security headers using Helmet.
- CORS protection.
- Input validation.
- Centralized error handling.
- Secure authentication and authorization middleware.

---

## Technology Stack

### Frontend

| Technology | Purpose |
|---|---|
| React.js | Component-based user interface |
| Vite | Frontend development and build tooling |
| React Router | Client-side routing |
| Tailwind CSS | UI styling |
| Axios | HTTP communication |
| Socket.io-client | Real-time notifications |

### Backend

| Technology | Purpose |
|---|---|
| Node.js | Server-side JavaScript runtime |
| Express.js | Backend application framework |
| MongoDB | Database |
| Mongoose | MongoDB object modeling |
| Passport.js | Google OAuth authentication |
| JWT | Authentication and authorization |

### Security and Infrastructure

| Technology | Purpose |
|---|---|
| AES-256 | File encryption |
| bcrypt | Password hashing |
| Multer | File upload handling |
| Helmet | HTTP security headers |
| Express Rate Limit | API rate limiting |
| Nodemailer | Email and OTP delivery |
| AWS S3 | Cloud file storage |
| Cron Jobs | Scheduled administrative tasks |

### AI and Real-Time Processing

| Technology | Purpose |
|---|---|
| Google Gemini AI | AI-powered sensitive data detection |
| Socket.io | Real-time administrative alerts |
| Custom Heuristic Engine | Behavioral anomaly detection |
| Regex Scanner | Fallback sensitive data detection |
| MongoDB Aggregation | Event and activity analysis |

---

## System Architecture

The application follows a layered architecture that separates client-side interactions, authentication, backend business logic, security processing, and persistent storage.

### 1. Client Layer

The frontend provides the user interface for secure file management and administrative operations.

**Responsibilities:**

- User registration and authentication.
- File upload and download.
- File-sharing operations.
- OTP verification.
- User dashboard.
- Administrative dashboard.
- Real-time security notifications.

**Technologies:** React.js, Tailwind CSS, Axios, Socket.io-client.

### 2. Authentication Layer

Responsible for validating user identities and controlling access to application resources.

**Responsibilities:**

- JWT-based authentication.
- Google OAuth 2.0 integration.
- Password hashing and verification.
- Role-based authorization.
- Protected route validation.

**Technologies:** JWT, Passport.js, bcrypt.

### 3. API and Business Logic Layer

The Node.js and Express.js backend processes application requests and coordinates the core business logic.

**Responsibilities:**

- REST API request processing.
- File upload and download management.
- File-sharing operations.
- OTP generation and verification.
- Authentication and authorization middleware.
- Database operations.

**Technologies:** Node.js, Express.js, Multer.

### 4. AI and Security Layer

This layer provides intelligent security checks and encryption mechanisms.

**Components:**

**Data Loss Prevention Scanner**

- Analyzes uploaded document content.
- Detects potentially sensitive information.
- Uses Google Gemini for AI-based detection.
- Falls back to regex-based scanning when the AI service is unavailable.

**Encryption Engine**

- Encrypts validated files using AES-256 streaming encryption.
- Protects stored file contents.
- Supports authorized file decryption.

**Anomaly Detection Engine**

- Monitors user activity through event logs.
- Identifies unusual download and access patterns.
- Detects repeated verification failures.
- Generates security alerts.

### 5. Data and Storage Layer

Responsible for maintaining application metadata and encrypted file storage.

**MongoDB stores:**

- User profiles.
- File metadata.
- Authentication-related records.
- Audit logs.
- Anomaly alerts.
- Event records.

**File Storage:**

- AWS S3 or local storage.
- Encrypted file objects.

---

## System Architecture Diagram

```text
                       CLIENT LAYER
                React.js + Tailwind CSS
               Axios + Socket.io Client
                          |
                          | HTTPS / REST API
                          | WebSocket
                          |
                          v
                  BACKEND API LAYER
                   Node.js + Express
                          |
           +--------------+--------------+
           |              |              |
           v              v              v
     Authentication   File Manager   Security
        Service         Service      Middleware
           |              |              |
           |         +----+------+       |
           |         |           |       |
           |         v           v       |
           |     DLP Scanner  Encryption |
           |         |         Engine    |
           |         v                   |
           |      Gemini AI              |
           |      Regex Fallback         |
           |                             |
           +-----------------------------+
                          |
                          v
                  DATA AND STORAGE LAYER
                         MongoDB
                 +----------------------+
                 | User Profiles        |
                 | File Metadata        |
                 | Audit Logs           |
                 | Event Records        |
                 | Security Alerts      |
                 +----------------------+
                          |
                          v
                     FILE STORAGE
                    AWS S3 / Local
                    Encrypted Files
                          |
                          v
                 ANOMALY DETECTION
                  Heuristic Engine
                          |
                          v
                  SOCKET.IO ALERTS
                          |
                          v
                  ADMIN DASHBOARD
```

---

## AI-Powered Security Layer

The AI security layer extends traditional file protection by introducing sensitive-data detection and behavioral monitoring.

### 1. AI-Powered Data Loss Prevention

Before a file is encrypted and stored, its supported content is analyzed for potentially sensitive information using an AI model such as Google Gemini.

The scanner identifies information such as:

- Credit card numbers.
- Passwords.
- Aadhaar numbers.
- Social Security Numbers.
- Secret tokens and private keys.

When potentially sensitive information is detected, the application displays a warning to the user.

### 2. Behavioral Anomaly Detection

A custom heuristic engine analyzes user activity and application event logs to identify unusual behavior.

**Examples of suspicious activities:**

- Unusually high download frequency.
- Repeated failed verification attempts.
- Access from unusual locations.
- Abnormal file-access patterns.
- Suspicious activity outside normal usage periods.

Detected anomalies are forwarded to the administrative notification system.

### 3. Real-Time Security Alerts

Socket.io provides real-time communication between the backend and the administrative dashboard.

**Workflow:**

1. The system records user activity.
2. The anomaly detection engine evaluates the event.
3. Suspicious behavior is identified and flagged.
4. A security notification is generated.
5. The administrator receives a real-time alert.

### 4. Regex-Based Fallback Scanner

The application maintains a regex-based fallback mechanism when the external AI service is unavailable.

It supports pattern-based detection of:

- Aadhaar number formats.
- SSNs.
- Credit card number patterns.
- Password-like strings.

This provides an additional detection mechanism without depending entirely on an external AI service.

---

## Core Application Workflows

### 1. Authentication Workflow

1. The user registers or logs in.
2. The backend validates the supplied credentials.
3. Password verification is performed using bcrypt when applicable.
4. A JWT is issued after successful authentication.
5. Protected API endpoints validate the authentication token.
6. Administrative endpoints additionally verify the user's role.

### 2. File Upload and Encryption Workflow

1. An authenticated user uploads a file.
2. The backend receives the file through Multer middleware.
3. The DLP scanner analyzes supported file content.
4. Potentially sensitive information is identified and reported.
5. The file is encrypted using AES-256 streaming encryption.
6. The encrypted file is stored locally or in AWS S3.
7. File metadata is stored in MongoDB.
8. The file becomes available for authorized operations.

### 3. Secure File Sharing Workflow

1. The file owner initiates a sharing request.
2. The backend generates a controlled sharing mechanism.
3. An OTP is sent to the intended recipient.
4. The recipient completes OTP verification.
5. The backend validates the verification request and access token.
6. Authorized access to the shared file is granted.

### 4. File Download and Decryption Workflow

1. The user requests access to a file.
2. The backend validates authentication and authorization.
3. Sharing and verification requirements are checked where applicable.
4. The encrypted file is retrieved from storage.
5. The file is decrypted for authorized access.
6. The requested file is returned to the user.

### 5. Anomaly Detection Workflow

1. User activities are recorded in MongoDB event logs.
2. The heuristic engine evaluates activity patterns.
3. Unusual behavior is identified.
4. Suspicious events are flagged.
5. Socket.io sends real-time notifications to the admin dashboard.

---

## API Overview

The following endpoints represent the primary application APIs.

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/register` | Register a new user |
| POST | `/api/auth/login` | Authenticate a user |
| POST | `/api/files/upload` | Upload a file |
| GET | `/api/files/:id` | Retrieve a file |
| POST | `/api/files/share` | Initiate file sharing |
| POST | `/api/otp/verify` | Verify OTP |
| GET | `/api/admin/users` | Retrieve registered users |

---

## Error Handling

The backend implements centralized error handling to maintain consistent API behavior.

Key mechanisms include:

- Centralized Express error-handling middleware.
- Appropriate HTTP status codes.
- Request validation.
- Authentication and authorization error handling.
- Secure error responses.
- Prevention of sensitive information exposure.

---

## Screenshots

The following screenshots showcase the application's authentication, file management, secure sharing, and administrative monitoring interfaces.

### 1. Authentication

<table>
  <tr>
    <td align="center" width="50%">
      <b>Login Page</b>
      <br/><br/>
      <img src="screenshots/auth-login-wide.png" width="100%" alt="Login Page"/>
    </td>
    <td align="center" width="50%">
      <b>Registration Page</b>
      <br/><br/>
      <img src="screenshots/auth-register-new.png" width="100%" alt="Registration Page"/>
    </td>
  </tr>
</table>

### 2. User Dashboard

<p align="center">
  <b>Main Dashboard</b>
  <br/><br/>
  <img src="screenshots/preview-dashboard.png" width="90%" alt="User Dashboard"/>
</p>

### 3. File Management

<table>
  <tr>
    <td align="center" width="50%">
      <b>File Upload</b>
      <br/><br/>
      <img src="screenshots/preview-upload.png" width="100%" alt="File Upload Interface"/>
    </td>
    <td align="center" width="50%">
      <b>File Download</b>
      <br/><br/>
      <img src="screenshots/file-download.png" width="100%" alt="File Download Interface"/>
    </td>
  </tr>
</table>

### 4. Secure File Sharing and OTP Verification

<p align="center">
  <b>OTP Verification</b>
  <br/><br/>
  <img src="screenshots/otp-verify.png" width="65%" alt="OTP Verification"/>
</p>

### 5. Administrative Dashboard

<p align="center">
  <b>Admin Dashboard and Security Monitoring</b>
  <br/><br/>
  <img src="screenshots/admin-dashboard.png" width="90%" alt="Admin Dashboard"/>
</p>

### 6. User and File Administration

<table>
  <tr>
    <td align="center" width="50%">
      <b>User Management</b>
      <br/><br/>
      <img src="screenshots/users-data.png" width="100%" alt="Registered Users"/>
    </td>
    <td align="center" width="50%">
      <b>File Management</b>
      <br/><br/>
      <img src="screenshots/files.png" width="100%" alt="Administrative File Management"/>
    </td>
  </tr>
</table>

### 7. System Architecture

<p align="center">
  <img src="screenshots/Architecture.png" width="100%" alt="Secure File Sharing System Architecture"/>
</p>
---

## Project Structure

### Backend

```text
backend/
├── config/
│   ├── db.js
│   └── passport.js
├── controllers/
│   ├── auth.controller.js
│   ├── file.controller.js
│   ├── share.controller.js
│   ├── otp.controller.js
│   ├── admin.controller.js
│   └── downloadFileById.controller.js
├── middleware/
│   ├── auth.middleware.js
│   ├── admin.middleware.js
│   ├── rateLimit.middleware.js
│   ├── error.middleware.js
│   └── upload.middleware.js
├── models/
│   ├── User.js
│   ├── file.js
│   ├── OTP.js
│   ├── shareLink.js
│   ├── AuditLog.js
│   ├── AdminNotification.js
│   └── EventStream.js
├── routes/
│   ├── auth.routes.js
│   ├── file.routes.js
│   ├── share.routes.js
│   ├── otp.routes.js
│   └── admin.routes.js
├── utils/
│   ├── crypto_utils.js
│   ├── encryption.js
│   ├── generateToken.js
│   ├── sendEmail.js
│   ├── s3upload.js
│   ├── storage.js
│   ├── tokenGenerator.js
│   ├── dlpScanner.js
│   ├── anomalyEngine.js
│   └── regexFallback.js
├── cron/
│   └── adminReports.cron.js
├── uploads_encrypted/
├── server.js
└── package.json
```

### Frontend

```text
frontend/
├── public/
├── src/
│   ├── api/
│   │   ├── axios.js
│   │   └── admin.api.js
│   ├── auth/
│   │   └── ProtectedRoute.jsx
│   ├── components/
│   │   ├── Navbar.jsx
│   │   ├── FileCard.jsx
│   │   ├── UploadBox.jsx
│   │   ├── OTPInput.jsx
│   │   ├── Loader.jsx
│   │   └── LiveAlerts.jsx
│   ├── context/
│   │   └── AuthContext.jsx
│   ├── hooks/
│   │   └── useIdleLogout.js
│   ├── pages/
│   │   ├── Dashboard.jsx
│   │   ├── Upload.jsx
│   │   ├── MyFiles.jsx
│   │   ├── ShareFile.jsx
│   │   ├── Download.jsx
│   │   ├── VerifyOTP.jsx
│   │   └── admin/
│   │       ├── AdminDashboard.jsx
│   │       ├── AdminUsers.jsx
│   │       ├── AdminFiles.jsx
│   │       └── AdminAlerts.jsx
│   ├── App.jsx
│   └── main.jsx
├── vite.config.js
└── package.json
```

---

## Environment Configuration

### Backend Environment Variables

Create a `.env` file inside the backend directory.

```env
PORT=5000

MONGO_URI=your_mongodb_connection_string

JWT_SECRET=your_secure_jwt_secret

ENCRYPTION_KEY=your_base64_encryption_key

CLIENT_URL=http://localhost:5181
FRONTEND_URL=http://localhost:5181
SERVER_URL=http://localhost:5000

GOOGLE_CLIENT_ID=your_google_client_id
GOOGLE_CLIENT_SECRET=your_google_client_secret

GEMINI_API_KEY=your_gemini_api_key

STORAGE=local
```

### Configuration Notes

| Variable | Description |
|---|---|
| `PORT` | Backend server port |
| `MONGO_URI` | MongoDB connection string |
| `JWT_SECRET` | JWT signing secret |
| `ENCRYPTION_KEY` | Base64-encoded encryption key |
| `CLIENT_URL` | Frontend client URL |
| `FRONTEND_URL` | Frontend application URL |
| `SERVER_URL` | Backend server URL |
| `GOOGLE_CLIENT_ID` | Google OAuth client ID |
| `GOOGLE_CLIENT_SECRET` | Google OAuth client secret |
| `GEMINI_API_KEY` | Google Gemini API key |
| `STORAGE` | Storage provider (`local` or `s3`) |

Important configuration guidelines:

- Use a cryptographically secure key for file encryption.
- Use a strong, randomly generated JWT secret.
- Configure Google OAuth credentials before enabling Google login.
- Configure the Gemini API key for AI-based scanning.
- Set `STORAGE=s3` when using AWS S3.
- Never commit `.env` files or sensitive credentials to GitHub.

---

## Installation and Setup

### Prerequisites

Ensure the following tools and services are available:

- Node.js
- npm
- MongoDB
- Google OAuth credentials
- Google Gemini API key (for AI-based scanning)
- AWS S3 credentials (only when using S3 storage)

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/encrypted-file-share.git

cd encrypted-file-share
```

### 2. Backend Setup

Navigate to the backend directory:

```bash
cd backend
```

Install dependencies:

```bash
npm install
```

Configure the backend `.env` file and start the development server:

```bash
npm run dev
```

### 3. Frontend Setup

Open another terminal and navigate to the frontend directory:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Start the frontend development server:

```bash
npm run dev
```

### 4. Access the Application

| Service | URL |
|---|---|
| Frontend | http://localhost:5181 |
| Backend API | http://localhost:5000 |

---

## Future Improvements

Potential enhancements to extend the platform include:

- End-to-end encryption with client-side key management.
- File versioning and recovery.
- Malware and virus scanning for uploaded files.
- Configurable download limits and expiration policies.
- Advanced security analytics and activity monitoring.
- Improved anomaly detection using machine learning.
- Enhanced key management and rotation.

---

## Author

**Rohit Kumar**

Computer Science and Engineering  
IIIT Nagpur

Areas of Interest: Backend Development, Distributed Systems, Application Security, and Applied AI.

- GitHub: [rohi5431](https://github.com/rohi5431)
- LinkedIn: [Rohit Kumar](https://www.linkedin.com/in/rohit-kumar-3707382a2/)
- Email: [rohitk60316@gmail.com](mailto:rohitk60316@gmail.com)

---

