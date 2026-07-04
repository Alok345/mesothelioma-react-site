# ⚖️ Mesothelioma Legal Claims Platform

A high-performance, responsive full-stack platform engineered to facilitate, validate, and manage legal claim registrations for mesothelioma cases. This project features a robust **React.js** single-page application on the frontend coupled with a secure **Node.js/Express** and **MySQL** backend.

---

### 🌟 Project Badges

[![React Version](https://img.shields.io/badge/React-18.x-61DAFB?style=flat-square&logo=react&logoColor=61DAFB)](#)
[![Node Version](https://img.shields.io/badge/Node.js-16+-339933?style=flat-square&logo=nodedotjs&logoColor=white)](#)
[![Database](https://img.shields.io/badge/MySQL-Compatible-00758F?style=flat-square&logo=mysql&logoColor=white)](#)
[![License](https://img.shields.io/badge/License-MIT-green.svg?style=flat-square)](#)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-blue.svg?style=flat-square)](#)

---

## 📖 Table of Contents

- [✨ Core Features](#-core-features)
- [🛠️ Technology Stack](#️-technology-stack)
- [📂 Project Directory Tree](#-project-directory-tree)
- [⚙️ Environment Requirements](#️-environment-requirements)
- [🚀 Local Development Setup](#-local-development-setup)
  - [1. Repository Initialization](#1-repository-initialization)
  - [2. Database Configuration](#2-database-configuration)
  - [3. Backend Setup](#3-backend-setup)
  - [4. Frontend Setup](#4-frontend-setup)
- [🌐 Backend API Specification](#-backend-api-specification)
- [📦 Deployment Blueprints](#-deployment-blueprints)
- [🔒 Security & Responsive Standards](#-security--responsive-standards)
- [🔧 Troubleshooting & Diagnostics](#-troubleshooting--diagnostics)
- [🧪 Testing & Verification Protocols](#-testing--verification-protocols)
- [🤝 Contributing Guidelines](#-contributing-guidelines)
- [📄 Licensing](#-licensing)
- [📋 Quick-Start Checklists](#-quick-start-checklists)

---

## ✨ Core Features

### Frontend Architecture
- 📱 **Adaptive UI Layouts**: Developed with a premium mobile-first philosophy, utilizing responsive CSS3 breakpoints at `768px` and `1024px`.
- ⏱️ **Real-Time Client Updates**: Embedded dynamic clock features and reactive application states.
- ⚡ **Optimized Asynchronous Flow**: Handles complex states elegantly with progressive loader transitions, disabled submission triggers, and contextual success/error alerts.
- 🧪 **Dynamic Form Validation**: Robust client-side form assertions prevent incomplete queries before dispatching.

### Backend Capabilities
- 🔌 **RESTful Microservices**: Light, modular endpoints engineered with Express routing.
- 🗄️ **Relational Persistence**: Engineered schema integration with the `mysql2` client using SQL injections barriers via structured query parameters.
- 🧪 **System Monitoring**: Includes an automated API health check heartbeat endpoint.
- 🌐 **CORS Protocols Enabled**: Pre-configured cross-origin sharing access controls for flexible local and production mapping.

---

## 🛠️ Technology Stack

### Frontend & Clients
🛡️ ![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
⚡ ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
🎨 ![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
📄 ![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)

### Backend Engine & Services
🟢 ![NodeJS](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
🌐 ![Express.js](https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express&logoColor=white)
💾 ![MySQL](https://img.shields.io/badge/MySQL-00758F?style=for-the-badge&logo=mysql&logoColor=white)

---

## 📂 Project Directory Tree

```yaml
mesothelioma-react-site/
├── frontend/                 # React.js application build directory
│   ├── src/
│   │   ├── components/       # Reusable components
│   │   ├── App.js            # Base application hub
│   │   ├── App.css           # Primary application stylesheets
│   │   └── index.js          # Main React runtime target
│   ├── public/               # Public entry assets
│   └── package.json          # Node dependency configurations
├── backend/                  # Node.js API server directory
│   ├── server.js             # API entry-point
│   ├── database/
│   │   └── init.sql          # Primary DDL Database Schemas
│   ├── package.json          # Server dependencies
│   └── .env.example          # Environment variables blueprint
├── package-lock.json         # Lockfile
└── README.md                 # Project handbook
```

---

## ⚙️ Environment Requirements

Ensure the host environment is running the specified dependencies below:
- **Node.js**: version `16.0.0` or higher
- **MySQL**: Relational Engine `8.0+` or equivalent containerized setup
- **Git**: Global version control client

---

## 🚀 Local Development Setup

Follow these linear steps to deploy the application stack onto your local workstation.

### 1. Repository Initialization
Download and clone the base directory to your environment:
```bash
git clone <your-repo-url>
cd mesothelioma-react-site
```

### 2. Database Configuration
Run your SQL database server instance and set up the schemas:

```bash
# Connect to your target database instance
mysql -u root -p

# Within your MySQL CLI run:
CREATE DATABASE mesothelioma_claims;
EXIT;

# Populate database structural schema using the init file
mysql -u root -p mesothelioma_claims < backend/database/init.sql
```

### 3. Backend Setup
Configure your environment secrets and start the microservice:

```bash
cd backend
npm install

# Build environment configuration file from template
cp .env.example .env
```

Open `.env` in your preferred editor and append your database system credentials:
```env
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_password
DB_NAME=mesothelioma_claims
DB_PORT=3306
PORT=5000
```

Start the node development service engine:
```bash
# Serves application via Nodemon/node on http://localhost:5000
npm run dev
```

### 4. Frontend Setup
Initialize local system assets and run the React renderer:

```bash
# Open a new terminal branch or window
cd ../frontend
npm install

# Start React client server
npm start
```
> 💡 Your browser should launch automatically on **`http://localhost:3000`** mapping direct system requests toward port `5000`.

---

## 🌐 Backend API Specification

All default requests map to the backend service running at `http://localhost:5000`.

| Method | Endpoint | Access Level | Description |
| :--- | :--- | :--- | :--- |
| **GET** | `/api/health` | Public | Heartbeat system evaluation / returns `OK` state. |
| **POST** | `/api/form` | Public | Submits verified legal form inquiries. |
| **GET** | `/api/form` | Private | Retrieves historical inquiries collection. |
| **GET** | `/api/admin/submissions` | Restricted | Administrative access dashboard dataset queries. |

### 🛠️ Example Code Execution

```javascript
// Submit Claim Form Entry
const submitClaimForm = async (formData) => {
  try {
    const response = await fetch('http://localhost:5000/api/form', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
      },
      body: JSON.stringify({
        fullName: formData.fullName,
        email: formData.email,
        message: JSON.stringify(formData)
      })
    });
    
    if (!response.ok) throw new Error('System encountered a network error.');
    const result = await response.json();
    console.log('Submission Registered: ', result);
  } catch (error) {
    console.error('System Submission Failure:', error);
  }
};
```

---

## 📦 Deployment Blueprints

### Frontend Production Build (Netlify Pipeline)

1. **Package your distribution assets:**
   ```bash
   cd frontend
   npm run build
   ```
2. **Deploy Built Output:**
   - Go to your Netlify Dashboard and drag the compiled `./frontend/build` folder directly into the portal.
   - Alternatively, connect your Git repository and set the build directory settings command to `npm run build` and publish directory directory parameters to `frontend/build`.
3. **Bind Production Endpoints:**
   - In your production frontend modules, change the request URLs to target your production backend:
   ```javascript
   const response = await fetch('https://your-backend-url.com/api/form', { ... })
   ```

### Backend Production Build (Railway/Render Protocols)

#### Option A: Railway Setup
1. Authenticate with [railway.app](https://railway.app) and select **New Project**.
2. Mount your target repository directly from GitHub.
3. Provisions a MySQL plugin database engine inside your project interface.
4. Bind production Environment Variables matching your configuration metrics.

#### Option B: Render Setup
1. Authenticate with [render.com](https://render.com) and set up a **Web Service**.
2. Connect your repository and adjust these core deployment directives:
   - **Build Command**: `cd backend && npm install`
   - **Start Command**: `cd backend && npm start`
3. Load the designated production parameters onto your Render Dashboard settings workspace.

---

## 🔒 Security & Responsive Standards

```mermaid
graph TD
    A[Client User Interface] -->|Secure Sanitization| B[Input Sanitized Validate]
    B -->|Cross-Origin Policies Check| C[Express Router Layer]
    C -->|Parameterized Input Queries| D[(MySQL Database Engine)]
```

- **Robust Parameterization**: Query bindings are processed dynamically via analytical database engines, shielding databases against catastrophic SQL Injections (SQLi).
- **Comprehensive Cross-Origin Control (CORS)**: Access-control layers allow requests exclusively from whitelist origins.
- **Client Side Sanitation**: All interactive controls process input assertions matching typical form parameters to block XSS vector transfers.
- **Device Support Dimensions**: Includes standard responsive support for standard platforms:
  - Mobile Interfaces: `width <= 768px`
  - Portrait Viewports (Tablets): `768px < width <= 1024px`
  - Extended Displays (Widescreens): `width > 1024px`

---

## 🔧 Troubleshooting & Diagnostics

<details>
<summary><b>❌ Issue 1: Server Side Cross-Origin Errors (CORS Error)</b></summary>

- **Analysis**: Check that your Node application is actively running and tracking system triggers on port `5000`.
- **Mitigation**: Update CORS configuration arrays to match your port configuration, and verify proxy configurations are declared inside the `frontend/package.json` setup options.
</details>

<details>
<summary><b>❌ Issue 2: MySQL Connection Fault (ECONNREFUSED)</b></summary>

- **Analysis**: The backend is unable to connect to the database instance.
- **Mitigation**: Ensure the MySQL Server daemon process is running on port `3306`. Check `.env` system variables for mismatched host addresses, passwords, or port numbers.
</details>

<details>
<summary><b>❌ Issue 3: Incomplete Forms / Pending Submissions state</b></summary>

- **Analysis**: Submission requests trigger errors or time out.
- **Mitigation**: Open developer tools (`F12` > Network Tab) to verify output response bodies and trace failures through system execution streams on terminal panels.
</details>

### Diagnostic Console Command Guide
```bash
# 1. Verify health status of the running backend server
curl http://localhost:5000/api/health

# 2. Check table health status inside MySQL local client
mysql -u root -p -e "USE mesothelioma_claims; SHOW TABLES;"

# 3. Stream console trace logs direct from backend execution
cd backend && npm run dev

# 4. Perform a test build run locally to check for build errors
cd ../frontend && npm run build
```

---

## 🧪 Testing & Verification Protocols

Verify correct installation and deployment validation using standard tests.

### 1. Database Persistence Execution Run
Complete a frontend form transaction process and evaluate inside SQL Terminal:
```sql
USE mesothelioma_claims;
SELECT * FROM form_submissions ORDER BY created_at DESC LIMIT 5;
```

### 2. Live API Service Tests
Execute the commands below to verify valid response signatures:
```bash
# Expecting "{"status":"OK"}"
curl http://localhost:5000/api/health

# Expecting validation JSON database dataset values array returns
curl http://localhost:5000/api/form
```

---

## 🤝 Contributing Guidelines

Contributions are welcome! Please follow these steps to propose changes:

1. Fork the codebase on your GitHub workspace profile.
2. Initialize an isolated branch for your patch: `git checkout -b feature/amazing-feature`.
3. Save and commit code assertions: `git commit -m 'Add amazing feature'`.
4. Deploy local commits directly to the remote repository: `git push origin feature/amazing-feature`.
5. Open a **Pull Request** matching the development branch.

---

## 📄 Licensing

This project is open-source software licensed under the **[MIT License](LICENSE)**.

---

## 📋 Quick-Start Checklists

- [ ] Node.js development runtime environment is updated to version `>= 16`.
- [ ] Active local MySQL database instance is running.
- [ ] Node dependencies on the `/backend` cluster are installed.
- [ ] Configuration workspace `.env` contains valid credentials.
- [ ] Database variables populated successfully from `init.sql`.
- [ ] Backend is running locally on port `5000`.
- [ ] React UI components dependencies are built and running on port `3000`.
- [ ] Mock user submission tests have been verified in the SQL terminal database records.