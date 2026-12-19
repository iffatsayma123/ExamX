# ExamX — Smart MCQ Practice & Performance Tracking Application

**A Full-Stack Cloud-Connected Mobile Application for Interactive Exam Preparation**

[![React Native](https://img.shields.io/badge/React_Native-Mobile-61DAFB?logo=react)](https://reactnative.dev/)
[![Expo](https://img.shields.io/badge/Expo-Framework-000020?logo=expo)](https://expo.dev/)
[![Node.js](https://img.shields.io/badge/Node.js-Backend-339933?logo=nodedotjs)](https://nodejs.org/)
[![Express.js](https://img.shields.io/badge/Express.js-REST_API-000000?logo=express)](https://expressjs.com/)
[![MongoDB](https://img.shields.io/badge/MongoDB-Atlas-47A248?logo=mongodb)](https://www.mongodb.com/)
[![Render](https://img.shields.io/badge/Render-Cloud_Hosting-46E3B7?logo=render)](https://render.com/)
![Status](https://img.shields.io/badge/Status-Prototype_Completed-success)
![Deployment](https://img.shields.io/badge/Backend-Deployed-success)
![Testing](https://img.shields.io/badge/iPhone-Functionally_Tested-success)

---

## 1. Project Overview

ExamX is a full-stack, mobile-based Multiple Choice Question (MCQ) practice application developed as a university software development project.

The application provides students with an interactive platform for practicing examination questions, evaluating their knowledge and monitoring their academic performance.

Students can register, log in, participate in timed quizzes, receive immediate results, review answers and track their previous quiz performance.

ExamX uses React Native with Expo for the mobile application, Node.js and Express.js for backend services, MongoDB Atlas for cloud-based data storage and Render for backend hosting.

### Project Highlights

- Mobile-first examination practice platform
- Full-stack JavaScript development
- JWT-based student authentication
- Timed MCQ examinations
- Automatic result calculation
- Detailed answer review
- Cloud-based quiz history
- Student-specific performance tracking
- HTTPS REST API integration
- Deployed cloud backend
- Functional testing on a physical iPhone

### Live Backend

- API Base URL: https://examx-domq.onrender.com
- Health Check: https://examx-domq.onrender.com/health

The mobile application communicates with the deployed backend without requiring a locally running Node.js server.

---

## 2. Problem Statement

Traditional examination preparation methods often lack a unified mechanism for evaluating and tracking student performance.

Common challenges include:

1. Limited performance tracking across practice sessions.
2. Time-consuming manual result calculation.
3. Lack of structured examination history.
4. Difficulty identifying and reviewing mistakes.
5. Fragmented learning resources.
6. Limited accessibility to previous performance records.

ExamX addresses these challenges through a centralized mobile application integrating examination practice, automated evaluation and cloud-based performance monitoring.

---

## 3. Project Objectives

### Primary Objective

To develop a functional mobile MCQ practice application that enables students to prepare for examinations, evaluate their performance and maintain personal quiz records.

### Specific Objectives

- Develop a user-friendly mobile interface.
- Implement student registration and authentication.
- Protect API access using JSON Web Tokens.
- Create an interactive MCQ examination interface.
- Introduce countdown-based quiz sessions.
- Automatically calculate examination results.
- Provide correct and incorrect answer review.
- Store quiz attempts in MongoDB Atlas.
- Retrieve student-specific examination history.
- Present individual performance statistics.
- Deploy the backend to a cloud hosting platform.
- Test the integrated application on a physical mobile device.

---

## 4. Core Features

### 4.1 Student Registration

New students can create accounts through the registration interface. The backend validates submitted information and creates student records.

### 4.2 Student Login

Registered students can authenticate using their credentials. The backend issues a JWT for subsequent authenticated requests.

### 4.3 Student Dashboard

The home screen provides access to the quiz workflow and student-related information.

### 4.4 Quiz Instructions

Students can review examination instructions before starting a quiz.

### 4.5 Interactive MCQ Examination

The examination interface supports:

- Multiple-choice questions
- Answer selection
- Question navigation
- Quiz progress monitoring
- Countdown timer
- Quiz submission

### 4.6 Countdown Timer

The integrated countdown timer simulates a time-constrained examination environment and encourages effective time management.

### 4.7 Automatic Result Calculation

The application evaluates student responses and displays the calculated score after quiz submission.

### 4.8 Answer Review

Students can compare their submitted answers with the correct answers and identify mistakes.

### 4.9 Quiz History

Completed quiz attempts are stored in MongoDB Atlas through the deployed backend. Students can retrieve their previous examination records.

### 4.10 Performance Statistics

Student-specific statistics are calculated from stored quiz attempts, allowing students to monitor their performance.

### 4.11 Student Profile

The profile screen displays authenticated student information, quiz history and relevant performance statistics.

### 4.12 Logout

Students can log out, ending their locally authenticated session.

### 4.13 Cloud Connectivity

The mobile application communicates with the Render-hosted backend over HTTPS. Authentication, quiz storage and history retrieval operate through cloud services.

---

## 5. Technology Stack

| Layer | Technology | Purpose |
|---|---|---|
| Mobile frontend | React Native | Cross-platform mobile interface |
| Development framework | Expo SDK 58 | Mobile development and testing |
| Programming language | JavaScript | Frontend and backend logic |
| Backend runtime | Node.js | Server-side execution |
| Web framework | Express.js | REST API development |
| Database | MongoDB Atlas | Cloud-based data storage |
| Data modeling | Mongoose | Database schemas and models |
| Authentication | JWT | Authenticated API access |
| Token storage | Expo SecureStore | Secure local token storage |
| Cloud hosting | Render | Backend deployment |
| Communication | HTTPS / JSON | Client-server communication |
| Package management | npm | Dependency management |
| Version control | Git | Source code management |
| Source hosting | GitHub | Repository hosting |
| Device testing | Expo Go | Physical mobile testing |

---

## 6. System Architecture

ExamX follows a three-layer client-server architecture.

### Presentation Layer

React Native mobile application responsible for student interaction, quiz participation, results and profile presentation.

### Application Layer

Node.js and Express.js backend hosted on Render, responsible for authentication, request processing and database communication.

### Data Layer

MongoDB Atlas cloud database responsible for storing student accounts and quiz attempts.

### Architecture Diagram

```mermaid
flowchart TD
    A[Student / User] --> B[React Native Mobile App]
    B -->|HTTPS REST API| C[Render Cloud Server]
    C --> D[Node.js and Express.js]
    D --> E[JWT Authentication]
    D --> F[Mongoose]
    F --> G[(MongoDB Atlas)]
    G --> H[Student Accounts]
    G --> I[Quiz Attempts]
```

### Communication Flow

1. A student performs an action through the mobile application.
2. The application sends an HTTPS request to the deployed backend.
3. Protected requests include an authentication token.
4. The backend validates the request.
5. MongoDB Atlas stores or retrieves the required information.
6. The backend returns a JSON response.
7. The application displays the resulting information.

---

## 7. Project Directory Structure

```text
ExamX/
|
|-- backend/
|   |-- models/
|   |   |-- User.js
|   |   `-- QuizAttempt.js
|   |-- index.js
|   |-- package.json
|   |-- package-lock.json
|   `-- .gitignore
|
|-- mobile/
|   |-- assets/
|   |-- App.js
|   |-- index.js
|   |-- api.js
|   |-- questions.js
|   |-- LoginScreen.js
|   |-- RegisterScreen.js
|   |-- HomeScreen.js
|   |-- QuizInstructionsScreen.js
|   |-- QuizScreen.js
|   |-- ResultsScreen.js
|   |-- ProfileScreen.js
|   |-- app.json
|   |-- package.json
|   |-- package-lock.json
|   `-- .gitignore
|
|-- .gitignore
`-- README.md
```

### Important Files

| File | Responsibility |
|---|---|
| backend/index.js | Express server, authentication and API logic |
| backend/models/User.js | Student account model |
| backend/models/QuizAttempt.js | Quiz attempt model |
| mobile/App.js | Main application and screen flow |
| mobile/api.js | Cloud API communication and token operations |
| mobile/questions.js | Quiz question data |
| mobile/LoginScreen.js | Login interface |
| mobile/RegisterScreen.js | Registration interface |
| mobile/HomeScreen.js | Student dashboard |
| mobile/QuizInstructionsScreen.js | Examination instructions |
| mobile/QuizScreen.js | Interactive MCQ examination |
| mobile/ResultsScreen.js | Results and answer review |
| mobile/ProfileScreen.js | Profile, history and statistics |

---

## 8. Database Design

ExamX uses MongoDB Atlas as its cloud database and Mongoose for defining and managing application data models.

### User Model

Represents registered student accounts and stores information required for identification and authentication.

### QuizAttempt Model

Represents completed quiz sessions and supports examination history and performance tracking.

### Data Relationship

```mermaid
erDiagram
    USER ||--o{ QUIZ_ATTEMPT : completes
```

One student can have multiple quiz attempts. Each attempt is associated with its respective student account.

This relationship enables student-specific history retrieval and performance monitoring.

---

## 9. REST API Overview

**Base URL:** https://examx-domq.onrender.com

| Method | Endpoint | Authentication | Purpose |
|---|---|---|---|
| GET | /health | No | Backend health check |
| POST | /api/register | No | Register a student |
| POST | /api/login | No | Authenticate a student |
| GET | /api/auth/me | JWT | Retrieve authenticated student |
| POST | /api/quiz-attempts | JWT | Save a completed quiz attempt |
| GET | /api/quiz-attempts | JWT | Retrieve student quiz history |

### Authentication Flow

```mermaid
flowchart TD
    A[Student enters credentials] --> B[Login request]
    B --> C[Backend validates credentials]
    C --> D[Generate JWT]
    D --> E[Store token using SecureStore]
    E --> F[Authenticated API request]
    F --> G[Backend verifies JWT]
    G --> H[Authorized data access]
```

Protected API endpoints use the authenticated student's identity when accessing student-specific records.

---

## 10. Installation and Setup

### 10.1 Prerequisites

- Node.js and npm
- Git
- Expo Go on a compatible smartphone
- Computer and smartphone with internet access

A separate MongoDB Atlas account is required only when running an independent backend instance.

### 10.2 Clone the Repository

```bash
git clone https://github.com/iffatsayma123/ExamX.git
cd ExamX
```

### 10.3 Install Mobile Dependencies

```bash
cd mobile
npm ci
```

### 10.4 Cloud API Configuration

The mobile application is already configured to use the deployed backend.

File: `mobile/api.js`

```javascript
const API_BASE_URL = 'https://examx-domq.onrender.com';
```

The API request timeout is configured to 60 seconds to accommodate potential cloud server startup delays.

No local Node.js backend is required when using the deployed service.

### 10.5 Run the Mobile Application

```bash
npx expo start --tunnel
```

1. Install Expo Go on a compatible smartphone.
2. Start the Expo development server.
3. Scan the generated QR code.
4. Open ExamX in Expo Go.
5. Register or log in to begin using the application.

The Expo development server must remain running while testing through Expo Go.

### 10.6 Optional Local Backend Setup

To run an independent backend instance, navigate to the backend directory:

```bash
cd backend
npm ci
```

Create a `.env` file inside the backend directory:

```env
MONGODB_URI=your_mongodb_atlas_connection_string
JWT_SECRET=your_128_character_hexadecimal_secret
PORT=5000
```

Generate a secure JWT secret:

```bash
node -e "console.log(require('crypto').randomBytes(64).toString('hex'))"
```

Start the backend:

```bash
node index.js
```

For local mobile testing, update the API base URL to the reachable LAN address of the computer hosting the backend.

Never publish actual database credentials or JWT secrets.

---

## 11. Application Workflow

```mermaid
flowchart TD
    A[Launch Application] --> B[Login or Register]
    B --> C[Home Dashboard]
    C --> D[Quiz Instructions]
    D --> E[Start Quiz]
    E --> F[Answer Questions]
    F --> G[Submit Quiz]
    G --> H[Results and Answer Review]
    H --> I[Save Quiz Attempt]
    I --> J[Cloud Database]
    J --> K[History and Statistics]
    C --> L[Student Profile]
    L --> K
    L --> M[Logout]
```

---

## 12. Security Implementation

### JWT Authentication

Protected API endpoints use JSON Web Tokens to authenticate students.

### Password Protection

The backend implements password hashing instead of storing plain-text passwords.

### Student Data Isolation

Student-specific information and quiz history are retrieved using the authenticated user's identity.

### Environment Variables

Sensitive configuration values are maintained through local environment files or Render environment variables.

### Secure Token Storage

The mobile application uses Expo SecureStore to store authentication tokens.

### HTTPS Communication

The deployed mobile API communicates with the Render backend using HTTPS.

### Database Network Access

MongoDB Atlas network access is configured to permit the authorized backend connection, including Render's configured outbound network ranges.

### Repository Protection

Git ignore rules exclude sensitive and unnecessary development files, including environment files and installed dependencies.

### Dependency Security Audit

Dependency security remediation was performed before final cloud-connected functional testing.

| Severity | Backend Remaining | Mobile Original | Mobile Remaining |
|---|---:|---:|---:|
| Critical | 0 | 1 | 0 |
| High | 0 | 1 | 0 |
| Moderate | 0 | 5 | 3 |
| Low | 0 | 1 | 0 |
| Total | 0 | 8 | 3 |

The mobile dependency audit findings were reduced by 62.5%.

Critical and high-severity findings were resolved. Three moderate mobile dependency findings remain because the available forced remediation proposes a breaking Expo downgrade.

The reported results reflect the development audit conducted on December 19, 2026. They do not constitute a comprehensive production security certification.

---

## 13. Testing and Validation

ExamX was functionally tested on a physical iPhone using Expo Go, with the backend deployed on Render and the database hosted on MongoDB Atlas.

### Functional Testing Results

| Test Case | Expected Result | Status |
|---|---|---|
| Backend health check | Server and database connected | Passed |
| Mobile application launch | Application opens successfully | Passed |
| Student registration | New account created | Passed |
| Student login | Valid credentials authenticated | Passed |
| Authenticated session | Protected application access works | Passed |
| Quiz instructions | Instructions displayed | Passed |
| Quiz interaction | Answers selected and submitted | Passed |
| Quiz timer | Countdown operates | Passed |
| Result calculation | Score displayed correctly | Passed |
| Answer review | Submitted answers displayed | Passed |
| Cloud quiz storage | Quiz attempt saved | Passed |
| Quiz history | Previous attempts retrieved | Passed |
| Performance statistics | Student-specific statistics displayed | Passed |
| Student profile | Account information retrieved | Passed |
| Account isolation | Separate student histories maintained | Passed |
| Logout | Local session ends | Passed |
| Re-login | Existing account records retrieved | Passed |

### Development Diagnostics

- Expo Doctor: 20/20 checks passed during dependency compatibility verification.
- Expo dependency compatibility: Passed.
- Backend dependency audit: Zero reported vulnerabilities.
- Mobile dependency audit: Zero critical and high-severity findings.
- Cloud-connected iPhone functional testing: Completed.

Testing results represent developer-confirmed prototype functionality rather than an independent security or performance audit.

---

## 14. Current Limitations

### Cloud Hosting Free Tier

The backend uses Render's free hosting tier. Inactivity may cause the service to suspend temporarily, resulting in a slower initial request.

### Internet Dependency

Authentication, quiz result storage and cloud history retrieval require internet connectivity.

### Expo Development Environment

The application currently runs through Expo Go and requires the Metro development server. A standalone APK or IPA has not been produced.

### Limited Question Management

Questions are maintained within the mobile application's question data file rather than through a complete administrative content management system.

### Offline Support

Automatic offline backup and synchronization of unsaved quiz attempts are not implemented.

### Remaining Dependency Findings

Three moderate mobile dependency audit findings remain unresolved to preserve framework compatibility.

### Production Readiness

Additional security reviews, automated testing, monitoring and infrastructure improvements would be required before large-scale public distribution.

---

## 15. Future Enhancements

- Dynamic database-driven question bank
- Subject-based and difficulty-based quizzes
- Administrative content management dashboard
- Advanced performance analytics
- Personalized practice recommendations
- Question randomization
- Offline quiz backup and synchronization
- Push notifications
- Enhanced accessibility and UI/UX
- Automated unit and integration testing
- Production monitoring and security hardening
- Standalone Android and iOS application builds
- App Store and Google Play distribution
- Scalable production cloud infrastructure

These enhancements are outside the completed university prototype scope.

---

## 16. Learning Outcomes

Developing ExamX provided practical experience in:

- React Native mobile application development
- Expo development and physical device testing
- Full-stack JavaScript programming
- REST API design and integration
- Node.js and Express.js backend development
- MongoDB Atlas database integration
- Mongoose data modeling
- JWT authentication
- Secure token storage
- Asynchronous API communication
- Cloud backend deployment using Render
- Environment variable management
- Dependency security auditing
- Git and GitHub version control
- Full-stack debugging and functional testing

---

## 17. Project Information

| Field | Details |
|---|---|
| Project Name | ExamX |
| Project Category | Educational Mobile Application |
| Project Type | University Software Development Prototype |
| Frontend | React Native / Expo |
| Programming Language | JavaScript |
| Backend | Node.js / Express.js |
| Database | MongoDB Atlas |
| Cloud Hosting | Render |
| Developer | Umme Iffat Sayma |
| University | East Delta University |
| GitHub Username | iffatsayma123 |
| Repository | https://github.com/iffatsayma123/ExamX |
| Backend URL | https://examx-domq.onrender.com |
| Development Status | Cloud-connected prototype completed |
| Device Testing | Physical iPhone using Expo Go |

---

## 18. Project Status

**ExamX University Prototype — Core Implementation and Cloud Deployment Completed**

Completed milestones:

- [x] Mobile application development
- [x] Backend API development
- [x] Student registration and authentication
- [x] Timed MCQ practice
- [x] Automatic result calculation
- [x] Answer review
- [x] Cloud-based quiz attempt storage
- [x] Student performance statistics
- [x] Profile and logout functionality
- [x] MongoDB Atlas integration
- [x] GitHub repository setup
- [x] Render cloud backend deployment
- [x] Critical and high-severity dependency remediation
- [x] Cloud-connected iPhone functional testing
- [x] Account data isolation testing

The project is maintained in this GitHub repository as a functional university software development prototype.

---

## 19. Acknowledgements

This project was developed as part of university-level practical learning in mobile application development, backend programming, database integration, cloud deployment and full-stack software engineering.

The project uses open-source technologies and development tools, including React Native, Expo, Node.js, Express.js, MongoDB and Git.

---

## 20. Developer

**Umme Iffat Sayma**

Computer Science and Engineering Student

East Delta University, Chattogram, Bangladesh

GitHub: [iffatsayma123](https://github.com/iffatsayma123)

---

**ExamX — Practice, Evaluate, Improve.**