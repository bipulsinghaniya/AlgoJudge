<div align="center">

# ⚡ AlgoJudge

### Full-Stack Online Coding & Evaluation Platform

**Practice. Code. Execute. Submit. Improve.**

A LeetCode-inspired coding platform for practicing Data Structures
and Algorithms, executing code, and evaluating programming solutions.

[![Live Demo](https://img.shields.io/badge/Live_Demo-Explore_AlgoJudge-6366F1?style=for-the-badge&logo=render&logoColor=white)](https://algojudge-frontend.onrender.com/signup)
[![GitHub](https://img.shields.io/badge/GitHub-Source_Code-181717?style=for-the-badge&logo=github)](https://github.com/bipulsinghaniya/algojudge)

<br>

<img src="https://skillicons.dev/icons?i=react,redux,nodejs,express,mongodb,redis,tailwind,js" />

<br><br>

<a href="https://algojudge-frontend.onrender.com/">
  <img src="screenshots/dashboard.png" alt="AlgoJudge Dashboard" width="100%" />
</a>

</div>

---

## 📖 Overview

**AlgoJudge** is a full-stack online coding platform designed to
provide developers with an interactive environment for practicing
programming, Data Structures, and Algorithms.

Inspired by LeetCode, the platform combines multi-language code
execution, automated test case evaluation, problem management,
user authentication, and submission tracking within a modern
dark-themed interface.

The project demonstrates practical implementation of full-stack
development, RESTful APIs, authentication, database management,
and automated code evaluation.

## ✨ Key Features

| Feature | Description |
| :--- | :--- |
| 🔐 Authentication | JWT-based user registration and login |
| 🌐 Google Sign-In | Convenient Google account authentication |
| 📧 Email Verification | OTP verification using Redis and Nodemailer |
| 🧩 Problem Library | Practice Data Structures and Algorithms |
| 🔍 Advanced Filters | Filter problems by difficulty, topic, and status |
| 💻 Code Editor | Write solutions in multiple programming languages |
| ⚡ Code Execution | Execute code and view output for custom inputs |
| 🧪 Automated Evaluation | Evaluate solutions against predefined test cases |
| 📊 Submission Tracking | Track solution results and solved problems |
| 🛡️ Admin Dashboard | Create, manage, and delete coding problems |
| 🎨 Modern Interface | Dark-themed UI with gradient accents |

## 📸 Application Preview

<table>
  <tr>
    <td align="center" width="50%">
      <b>User Authentication</b>
      <br><br>
      <img src="screenshots/signup.png"
           alt="AlgoJudge Signup"
           width="100%" />
    </td>
    <td align="center" width="50%">
      <b>Problem Dashboard</b>
      <br><br>
      <img src="screenshots/dashboard.png"
           alt="AlgoJudge Problem Dashboard"
           width="100%" />
    </td>
  </tr>
</table>

<div align="center">

[**Explore the Live Application →**](https://algojudge-frontend.onrender.com/signup)

</div>

## 🛠️ Technology Stack

### Frontend

<img src="https://skillicons.dev/icons?i=react,redux,js,html,css,tailwind" />

| Technology | Purpose |
| :--- | :--- |
| React.js | Component-based user interface |
| Redux Toolkit | Centralized state management |
| JavaScript | Application logic |
| Tailwind CSS | Utility-first styling |
| DaisyUI | UI component library |
| Axios | API communication |

### Backend

<img src="https://skillicons.dev/icons?i=nodejs,express,mongodb,redis" />

| Technology | Purpose |
| :--- | :--- |
| Node.js | Server-side JavaScript runtime |
| Express.js | RESTful API development |
| MongoDB | Persistent application data |
| Redis | Temporary OTP storage |
| JWT | Token-based authentication |
| Nodemailer | Email and OTP delivery |
| Google Sign-In | Google account authentication |

### Development & Deployment

<img src="https://skillicons.dev/icons?i=git,github,vscode" />

- **Git & GitHub** — Version control
- **Render** — Application hosting
- **REST APIs** — Client-server communication

## 🏗️ System Architecture

```mermaid
flowchart TD

    U[User / Admin] --> F[React Frontend]

    F --> R[Redux Toolkit]
    F -->|REST API| B[Express.js Backend]

    B --> A[Authentication]
    B --> P[Problem Management]
    B --> E[Code Execution]
    B --> S[Submission Management]

    A --> J[JWT]
    A --> G[Google Sign-In]
    A --> RD[(Redis)]
    A --> N[Nodemailer]

    P --> DB[(MongoDB)]
    S --> DB

    E --> T[Test Case Evaluation]
    T --> S

    E -->|Execution Result| B
    B -->|API Response| F

    style F fill:#4338ca,color:#fff
    style B fill:#047857,color:#fff
    style DB fill:#15803d,color:#fff
    style RD fill:#b91c1c,color:#fff
    style E fill:#1d4ed8,color:#fff
```

## 🔄 Application Workflow

### 01 — User Authentication

- User registers using email and password.
- An OTP is generated and delivered through email.
- Redis temporarily stores the verification OTP.
- User completes email verification.
- JWT-based authentication enables access to protected features.
- Users can also authenticate using Google Sign-In.

### 02 — Problem Discovery

- Browse available coding problems.
- Filter problems by difficulty level.
- Explore problems based on topic tags.
- Track solved and unsolved problems.
- Select a problem to begin coding.

### 03 — Code Execution & Evaluation

```mermaid
flowchart LR

    A[Select Problem] --> B[Write Code]
    B --> C[Run / Submit]
    C --> D[Code Execution]
    D --> E[Test Case Evaluation]
    E --> F{Result}
    F -->|Passed| G[Accepted]
    F -->|Failed| H[Feedback]
    H --> B

    style G fill:#15803d,color:#fff
    style H fill:#b91c1c,color:#fff
```

- Write solutions using a supported programming language.
- Execute code against custom inputs.
- Submit solutions for automated evaluation.
- Receive execution results and feedback.
- Track problem-solving progress.

### 04 — Admin Management

- Create new coding problems.
- Configure problem statements.
- Add difficulty levels and topic tags.
- Configure test cases.
- Delete existing problems.

## 📂 Project Structure

```text
AlgoJudge/
│
├── backend/
│   ├── src/
│   │   ├── controllers/
│   │   ├── routes/
│   │   ├── models/
│   │   ├── middleware/
│   │   └── utils/
│   ├── package.json
│   └── .env
│
├── frontend/
│   ├── src/
│   │   ├── pages/
│   │   ├── components/
│   │   ├── store/
│   │   └── utils/
│   └── package.json
│
├── screenshots/
│   ├── signup.png
│   └── dashboard.png
│
└── README.md
```

## ⚙️ Getting Started

### Prerequisites

Before running the application locally, ensure you have:

- Node.js and npm
- MongoDB instance
- Redis instance
- Email service credentials
- Google authentication credentials, if enabled

### 1. Clone the Repository

```bash
git clone https://github.com/bipulsinghaniya/algojudge.git
cd algojudge
```

### 2. Backend Setup

```bash
cd backend
npm install
```

Create a `.env` file inside the backend directory.

```env
PORT=3000

MONGO_URI=your_mongodb_connection_string

JWT_SECRET=your_jwt_secret

REDIS_URL=your_redis_connection_string

EMAIL_USER=your_email_address
EMAIL_PASS=your_email_password
```

Start the backend development server.

```bash
npm run dev
```

### 3. Frontend Setup

Open a new terminal from the project root.

```bash
cd frontend
npm install
npm run dev
```

Open the local URL displayed in your terminal.

> Environment variable names and additional service credentials
> must match the actual project configuration.
> Never commit sensitive credentials or `.env` files to GitHub.

## 💡 Engineering Highlights

- **Modular Architecture** — Separation of frontend and backend responsibilities.

- **RESTful APIs** — Structured communication between client and server.

- **Authentication** — JWT-based authentication and Google Sign-In.

- **Redis Integration** — Temporary OTP storage and verification.

- **Database Management** — MongoDB-based persistent data storage.

- **State Management** — Centralized frontend state using Redux Toolkit.

- **Automated Evaluation** — Test case-based solution validation.

- **Problem Management** — Administrative tools for managing coding problems.

- **Modern UI** — Dark-themed interface designed for coding practice.

## 🚀 Deployment

AlgoJudge is deployed on Render and can be accessed online.

<div align="center">

[![Visit AlgoJudge](https://img.shields.io/badge/Visit_AlgoJudge-Live_Application-6366F1?style=for-the-badge&logo=render&logoColor=white)](https://algojudge-frontend.onrender.com/signup)

</div>

> The initial request may take some time if the hosting service
> is inactive.

## 🗺️ Future Roadmap

- [ ] AI-powered coding assistance
- [ ] AI-based code review and suggestions
- [ ] Coding contests
- [ ] Global leaderboard
- [ ] Advanced submission analytics
- [ ] Premium problems with Razorpay integration
- [ ] Improved mobile responsiveness
- [ ] Docker-based deployment

## 🤝 Contributing

Contributions, suggestions, and improvements are welcome.

1. Fork the repository.
2. Create a feature branch.
3. Commit your changes.
4. Push the branch.
5. Open a pull request.

## 👨‍💻 Developer

<div align="center">

### Bipul Singhaniya

**Full Stack Developer | AI/ML Enthusiast**

Building scalable applications and exploring intelligent systems.

[![Portfolio](https://img.shields.io/badge/Portfolio-6366F1?style=for-the-badge&logo=googlechrome&logoColor=white)](https://bipulsinghaniya.in)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/bipul-singhaniya/)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/bipulsinghaniya)
[![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:singhaniyabipul9@gmail.com)

</div>

---

<div align="center">

### ⭐ Support the Project

If you find AlgoJudge useful, consider giving the repository a star.

**Designed for Developers. Built for Problem Solvers.**

</div>
