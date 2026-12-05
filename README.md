# ♿ AccessAble – A Universal Accessibility Platform

**Making digital information more accessible, inclusive, and easier to use.**

AccessAble is an AI-powered assistive technology platform designed to support people with visual impairments. It brings together multiple accessibility features in one platform through a Flutter mobile application and a React web application.

The platform aims to make digital information easier to access through AI assistance, audio interaction, document reading, haptic feedback, and voice-based navigation.

## 🌟 Key Features

### 1. AI Assistant
- AI-powered conversational assistance.
- Answers natural-language questions.
- Helps users understand information through text-based interaction.

### 2. Text-to-Speech
- Converts text into spoken audio.
- Helps users access written information through listening.

### 3. Document Reader
- Provides a way to access supported digital document content.
- Helps users listen to document information.

### 4. Haptic Learning
- Introduces vibration-based learning patterns.
- Uses tactile feedback to communicate predefined patterns.

### 5. Voice Navigation
- Supports voice-based interaction and hands-free navigation where speech recognition is available.

### 6. User Authentication
- User registration and login.
- Password hashing.
- JWT-based authentication.

## 🛠️ Technology Stack

| Component | Technologies |
|---|---|
| Mobile Application | Flutter, Dart |
| Web Application | React.js, Vite, Tailwind CSS |
| Backend | Node.js, Express.js |
| Database | MongoDB, Mongoose |
| Authentication | JWT, bcryptjs |
| API Communication | REST API, HTTP, JSON |
| Development Tools | VS Code, Android Studio, Postman, MongoDB Compass |

## 🏗️ System Architecture

AccessAble follows a client-server architecture.

```text
       Flutter Mobile App
               |
               |
               v
          REST API
               |
               |
       Node.js + Express
               |
          -------------
          |           |
          v           v
       MongoDB     AI API
          ^
          |
       REST API
          |
          |
       React Web App
```

Both the mobile and web applications communicate with a shared backend.

## 📁 Project Structure

```text
AccessAble/
│
├── frontend-web/
│   ├── src/
│   ├── public/
│   ├── package.json
│   └── vite.config.js
│
├── mobile-app/
│   ├── lib/
│   ├── android/
│   ├── pubspec.yaml
│   └── ...
│
├── backend/
│   ├── config/
│   ├── controllers/
│   ├── models/
│   ├── routes/
│   ├── server.js
│   └── package.json
│
├── .gitignore
└── README.md
```

*Note: Folder names may vary according to the final project structure.*

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/Shana-sherin/AccessAble.git
```

```bash
cd AccessAble
```

### 2. Backend Setup

```bash
cd backend
npm install
```

Create a `.env` file inside the backend folder and configure the required environment variables.

Example:

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
OPENAI_API_KEY=your_api_key
```

Use the actual variable names expected by your backend configuration.

Start the backend:

```bash
npm run dev
```

### 3. Web Application Setup

Open another terminal:

```bash
cd frontend-web
npm install
npm run dev
```

### 4. Mobile Application Setup

Open another terminal:

```bash
cd mobile-app
flutter pub get
flutter run
```

Make sure Flutter and the Android development environment are configured.

## 🔐 Security

- Passwords are protected using hashing.
- JWT is used for authentication.
- API keys and sensitive configuration values must be stored in environment variables.
- Environment files are excluded from Git.

**Never upload API keys, passwords or private credentials to GitHub.**

## 🎯 Project Objectives

- Improve access to digital information for people with visual impairments.
- Integrate multiple assistive features into one platform.
- Provide audio-based access to written information.
- Explore tactile and voice-based interaction.
- Develop accessible mobile and web interfaces.

## 🚀 Future Enhancements

- OCR support for scanned documents.
- Enhanced AI-powered assistance.
- Improved voice navigation.
- Real-time haptic feedback.
- Better accessibility testing and device compatibility.
- Cloud deployment and scalability improvements.

## 👩‍💻 Contributors

- **Shana Sherin** – Project Developer
- **Nihal V K** – Project Contributor

## 📌 Project Information

**Project Name:** AccessAble – A Universal Accessibility Platform

**Project Type:** AI-Powered Assistive Technology Platform

**Course:** Master of Computer Applications (MCA)

**Institution:** Presidency University, Bengaluru

---

**AccessAble – Technology should be accessible to everyone.** ♿
