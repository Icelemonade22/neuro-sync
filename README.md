# NeuroSync 🧠

**An AI-assisted virtual study platform built with React Native, Expo and Firebase.**

NeuroSync is a mobile learning application designed to help students organise their studies, collaborate with study partners, access learning resources and monitor their academic progress.

The platform combines mobile application development, cloud-based backend services and generative AI to support a more interactive learning experience.

## Features

- **AI Study Assistant:** Provides personalised study guidance and academic explanations using Google Gemini.
- **AI Quiz Generator:** Generates multiple-choice revision quizzes from study notes with different difficulty levels.
- **Study Buddy Matching:** Helps students connect with other learners.
- **Shared Study Sessions:** Supports collaborative learning.
- **Progress Tracking:** Tracks study goals, sessions and learning progress.
- **Leaderboard and Rewards:** Encourages learning engagement through gamification.
- **Notes Management:** Supports organising and accessing study materials.
- **File Storage:** Stores learning resources such as PDF documents.
- **Notifications:** Supports application notifications.
- **User and Admin Tools:** Includes reporting and moderation functionality.

## 📱 Application Screenshots

Explore the main interfaces of NeuroSync, showcasing AI-powered study assistance, quiz generation, study notes and learning progress tracking.

| **Home Dashboard** | **AI Study Assistant** |
|:---:|:---:|
| Access study tools and navigate your learning workspace. | Get AI-assisted support for studying and understanding learning materials. |
| ![Home Dashboard](screenshots/Home%20Dashboard%20-%20NeuroSync.png) | ![AI Study Assistant](screenshots/AI%20Study%20Assistant%20-%20NeuroSync.png) |

| **AI-Generated Quiz** | **Study Notes List** |
|:---:|:---:|
| Generate quizzes to practise and test your knowledge. | Organise and access your saved study notes. |
| ![AI-Generated Quiz](screenshots/AI-Generated%20Quiz%20-%20NeuroSync.png) | ![Study Notes List](screenshots/Study%20Notes%20List%20-%20NeuroSync.png) |

### 📊 Progress Tracking

Monitor learning activity and track academic progress.

![Progress Tracking](screenshots/Progress%20Tracking%20-%20NeuroSync.png)

## Tech Stack

| Category | Technologies |
|---|---|
| Programming Languages | TypeScript, JavaScript |
| Mobile Development | React Native, Expo SDK 54 |
| Navigation | Expo Router |
| Authentication | Firebase Authentication |
| Database | Cloud Firestore |
| File Storage | Firebase Storage |
| Backend Services | Firebase Cloud Functions (2nd Gen) |
| AI Model | Google Gemini 2.5 Flash |
| AI Integration | Google GenAI SDK |
| Secret Management | Firebase Secret Manager |
| Local Data Persistence | AsyncStorage |

## Backend and AI Integration

NeuroSync uses Firebase Cloud Functions (2nd Gen) to handle server-side AI functionality.

### AI Study Assistant — `askStudyAssistantHttp`

- Implemented as an HTTP-triggered Firebase Cloud Function.
- Integrates Google Gemini 2.5 Flash using the Google GenAI SDK.
- Receives student questions and relevant study-related information.
- Generates personalised study guidance using student profiles, analytics and progress data.
- Securely accesses the Gemini API key through Firebase Secrets.

### AI Quiz Generator — `generateQuizHttp`

- Generates revision quizzes from students' study notes.
- Supports Easy, Medium and Hard difficulty levels.
- Uses Gemini to generate five multiple-choice questions, each containing four answer options.
- Returns structured quiz data in JSON format.
- Includes request validation and error handling.

### Cloud Deployment

- Uses Firebase Cloud Functions (2nd Gen).
- Configured to run in the `us-central1` region.
- Uses HTTP-triggered functions for server-side AI requests.

## Firebase Integration

NeuroSync uses Firebase services as its application backend:

- **Firebase Authentication** — Manages user authentication and accounts.
- **Cloud Firestore** — Stores application data.
- **Firebase Storage** — Stores uploaded learning resources.
- **Firebase Cloud Functions** — Handles server-side operations and AI integration.

## Project Structure

- `app/` — Application screens and routing.
- `components/` — Reusable UI components.
- `src/` — Application source code.
- `functions/` — Firebase Cloud Functions.
- `assets/` — Images and static resources.
- `config/` — Application configuration.
- `firestore.rules` — Firestore security rules.

## Getting Started

### Prerequisites

- Node.js
- npm
- Firebase CLI
- Expo development environment
- A Firebase project

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/Icelemonade22/neuro-sync.git
   ```

2. Navigate into the project directory:

   ```bash
   cd neuro-sync
   ```

3. Install application dependencies:

   ```bash
   npm install
   ```

4. Configure your Firebase project settings.

5. Configure the required Gemini API secret for Firebase Cloud Functions.

6. Start the Expo development server:

   ```bash
   npx expo start
   ```

## Developer

**Sulaiman Azman**

- GitHub: [Icelemonade22](https://github.com/Icelemonade22)
- LinkedIn: [Sulaiman Azman](https://www.linkedin.com/in/sulaiman-azman-8a1282293/)
