 <div align="center">

# 🛡️ SECURITY WARDEN

### Autonomous Agentic AI-Powered In-Line Proxy File Monitoring & Threat Mitigation Platform

**Intelligent File Monitoring | AI Threat Detection | Security Analysis**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![Groq AI](https://img.shields.io/badge/Groq-AI-orange?style=for-the-badge)

</div>

---

## 📌 About the Project

**Security Warden** is an Agentic AI-powered cybersecurity platform designed to monitor file transfers between a source (SRC) and a destination (DEST).

The platform analyzes incoming files, identifies suspicious indicators, performs threat classification using AI agents, and generates security alerts.

It combines automated security analysis with human-in-the-loop decision-making to support safer file-transfer operations.

## 🎯 Problem Statement

Traditional file-transfer systems may allow suspicious files to move between systems without sufficient security inspection.

Manual monitoring can be time-consuming and may fail to identify suspicious patterns consistently.

Security Warden addresses this challenge through intelligent file monitoring, anomaly analysis, AI-assisted threat classification, alert generation, and security review.

## ✨ Key Features

- 📂 **File Monitoring:** Monitors file-transfer requests between source and destination.
- 🔐 **SHA-256 Fingerprinting:** Generates unique file hashes for identification.
- 🔍 **Static Analysis:** Examines file characteristics and suspicious indicators without executing uploaded files.
- 📊 **Behavioral Analysis:** Evaluates configured behavioral and transfer-related indicators.
- 🤖 **Agentic AI Classification:** Uses Groq AI to assist in identifying and classifying potential threats.
- 🚨 **Security Alerts:** Generates alerts based on analysis results.
- 🗂️ **Quarantine Management:** Holds suspicious files for further review.
- 👤 **Role-Based Access:** Provides Admin and Security Analyst roles.
- ✅ **Human-in-the-Loop:** Requires authorized review for important security decisions.
- 📝 **Audit Logging:** Maintains records of relevant security actions.
- 🔑 **Session Management:** Supports JWT authentication and token revocation.

## ⚙️ System Architecture

```text
          SOURCE (SRC)
                |
                v
       File Transfer Request
                |
                v
        Backend Proxy API
                |
                v
       File Validation
                |
                v
        SHA-256 Hashing
                |
                v
       Threat Intelligence
                |
                v
        Static Analysis
                |
                v
      Behavioral Analysis
                |
                v
       Agentic AI Engine
                |
                v
       Threat Classification
                |
                v
       Security Alert
                |
                v
       Quarantine / Review
                |
                v
      Human Security Decision
                |
                v
        DESTINATION (DEST)
```

## 🔄 How It Works

1. A file-transfer request enters the Security Warden proxy.
2. The backend validates the submitted file.
3. SHA-256 hashing generates a unique file fingerprint.
4. The system checks configured trusted and flagged hash records.
5. Static and behavioral analysis identify suspicious indicators.
6. The Agentic AI component classifies the collected findings using Groq.
7. If the AI service is unavailable, a deterministic rule-based fallback is used.
8. The system generates a security result and holds selected files for review.
9. An authorized analyst reviews the findings and makes a decision.
10. Relevant actions are recorded for security auditing.

## 🧰 Technology Stack

| Component | Technology |
|---|---|
| Frontend | React |
| Programming Language | TypeScript |
| Styling | Tailwind CSS |
| Build Tool | Vite |
| Backend | Python, FastAPI |
| Database | SQLite |
| AI Integration | Groq API |
| AI Model | Llama 3.3 70B Versatile |
| Authentication | JWT |
| Password Security | Bcrypt |
| Deployment | Vercel |
| Testing | Pytest |

## 📁 Project Structure

```text
security-warden/
│
├── 📁 api/
│   └── index.py
│
├── 📁 backend/
│   ├── 📁 agents/
│   ├── 📁 ...
│
├── 📁 public/
│   └── Static Assets
│
├── 📁 src/
│   └── Frontend Source Code
│
├── 📁 tests/
│   └── Automated Tests
│
├── 📄 .env.example
├── 📄 .gitignore
├── 📄 index.html
├── 📄 package.json
├── 📄 package-lock.json
├── 📄 requirements.txt
├── 📄 postcss.config.js
├── 📄 tailwind.config.js
├── 📄 tsconfig.json
├── 📄 vercel.json
├── 📄 vite.config.ts
│
└── 📄 README.md
```

## 🚀 Installation and Setup

### Prerequisites

- Python
- Node.js and npm
- Git
- Groq API key (optional)

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/security-warden.git

cd security-warden
```

### 2. Configure Environment Variables

Create your environment file:

```bash
cp .env.example .env
```

On Windows, you can also copy `.env.example` to `.env` using File Explorer.

Configure the required environment variables:

```env
JWT_SECRET_KEY=your_secure_secret
GROQ_API_KEY=your_groq_api_key
```

Use the variable names and settings defined by the actual backend configuration. Never upload real API keys or passwords to GitHub.

### 3. Backend Setup

Create a virtual environment:

```bash
python -m venv .venv
```

Activate it on Windows:

```powershell
.\.venv\Scripts\Activate.ps1
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Start the backend:

```bash
uvicorn api.index:app --reload --port 8000
```

### 4. Frontend Setup

Install dependencies:

```bash
npm install
```

Start the frontend:

```bash
npm run dev
```

Open the local URL displayed in your terminal.

## 🧪 Testing

Run backend tests:

```bash
pytest -v
```

Build the frontend:

```bash
npm run build
```

## ☁️ Deployment

The project includes Vercel deployment configuration.

Live Project:

[🚀 Security Warden – Live Application](https://securitywarden.vercel.app/)

**Deployment Note:** The current Vercel configuration uses temporary storage for SQLite and file-related data. For production use, persistent database and object-storage services are required.

## 🔐 Security Considerations

- API keys and secrets must remain in environment variables.
- Uploaded files should not be executed during analysis.
- Authentication and role permissions should be enforced by the backend.
- Quarantined files should remain protected from public access.
- Use harmless test files during development and evaluation.

## 🔮 Future Enhancements

- Advanced AI-based threat intelligence.
- Improved anomaly detection and classification.
- Real-time security notifications.
- Enhanced security analytics dashboard.
- Persistent cloud database integration.
- Detailed security reports and audit visualization.

## 👥 Contributors

**Security Warden Project Team**

Add the project contributors and their GitHub profiles here.

## 📄 License

Add an appropriate LICENSE file before publishing the project for reuse.

---

<div align="center">

### 🛡️ SECURITY WARDEN

**Intelligent Monitoring. AI-Powered Detection. Human-Guided Security.**

</div>