<div align="center">

# AlgoJudge

### A Full-Stack Online Coding & Evaluation Platform

Practice. Code. Execute. Submit. Improve.

A LeetCode-inspired coding platform designed to help developers
practice programming, execute code, and evaluate solutions
against test cases.

[![Live Demo](https://img.shields.io/badge/Live_Demo-Visit_Platform-10B981?style=for-the-badge&logo=vercel&logoColor=white)](https://algojudge-frontend.onrender.com/signup)
[![GitHub](https://img.shields.io/badge/GitHub-Source_Code-181717?style=for-the-badge&logo=github)](https://github.com/bipulsinghaniya/AlgoJudge)

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![Express](https://img.shields.io/badge/Express.js-000000?style=flat-square&logo=express)
![Redux](https://img.shields.io/badge/Redux-764ABC?style=flat-square&logo=redux&logoColor=white)

</div>

---

## Overview

**AlgoJudge** is a full-stack online coding platform that provides
an interactive environment for practicing data structures,
algorithms, and competitive programming.

Inspired by platforms like LeetCode, AlgoJudge brings together
problem management, multi-language code execution, automated
solution evaluation, user authentication, and submission tracking
within a single application.

The project demonstrates practical implementation of full-stack
development, REST APIs, authentication, database management,
state management, and online code evaluation.

## Live Application

**Try AlgoJudge:**  
https://algojudge-frontend.onrender.com/signup

> The application is hosted on Render. The initial request may
> take some time if the service is inactive.

## Core Features

| Feature | Description |
| :--- | :--- |
| User Authentication | JWT-based signup and login |
| Email Verification | OTP verification using Redis and Nodemailer |
| Problem Library | Browse coding problems across difficulty levels |
| Code Editor | Write and test solutions in multiple languages |
| Code Execution | Execute code with custom inputs |
| Automated Evaluation | Validate submitted solutions against test cases |
| Submission Tracking | View submission results and feedback |
| Admin Dashboard | Create, manage, and delete coding problems |
| State Management | Centralized application state using Redux Toolkit |

## Technology Stack

### Frontend

<img src="https://skillicons.dev/icons?i=react,vite,redux,tailwind,js,html,css" />

| Technology | Purpose |
| :--- | :--- |
| React.js | Component-based user interface |
| Vite | Frontend development and build tooling |
| Redux Toolkit | Global state management |
| Tailwind CSS | Utility-first styling |
| DaisyUI | Reusable UI components |
| Axios | HTTP requests and API communication |

### Backend

<img src="https://skillicons.dev/icons?i=nodejs,express,mongodb,redis" />

| Technology | Purpose |
| :--- | :--- |
| Node.js | Server-side JavaScript runtime |
| Express.js | REST API development |
| MongoDB | Persistent application data |
| Redis | Temporary OTP storage and verification |
| JWT | Token-based authentication |
| Nodemailer | Email communication and OTP delivery |

### Development & Deployment

<img src="https://skillicons.dev/icons?i=git,github,postman,vscode" />

- Git & GitHub — Version control
- Render — Application deployment

## System Architecture

```mermaid
flowchart TD
    U[User / Admin] --> F[React Frontend]
    F --> R[Redux Toolkit]
    F -->|REST API| B[Express.js Backend]

    B --> A[Authentication Module]
    B --> P[Problem Management]
    B --> E[Code Execution and Evaluation]
    B --> S[Submission Management]

    A --> J[JWT Authentication]
    A --> RD[(Redis)]
    A --> N[Nodemailer]

    P --> DB[(MongoDB)]
    S --> DB

    E --> T[Test Case Evaluation]
    T --> S
    E -->|Execution Result| B
    B -->|API Response| F
```

## Application Workflow

### Authentication

1. User registers with an email address.
2. A verification OTP is generated and sent through email.
3. Redis temporarily stores the OTP.
4. The user completes email verification.
5. JWT-based authentication enables access to protected features.

### Code Execution & Submission

1. User selects a coding problem.
2. User writes a solution in a supported programming language.
3. Code is sent to the backend for execution.
4. The submitted solution is evaluated against test cases.
5. Execution results and feedback are returned to the user.
6. Submission results are available for tracking.

### Admin Management

Administrators can manage the coding problem library, configure
problem statements and test cases, and remove existing problems.

## Project Structure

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
│   └── package.json
│
├── frontend/
│   ├── src/
│   │   ├── pages/
│   │   ├── components/
│   │   ├── store/
│   │   └── utils/
│   └── package.json
│
└── README.md
```

## Getting Started

### Prerequisites

Ensure the following are available before running the project:

- Node.js and npm
- MongoDB instance
- Redis instance
- Email service credentials

### 1. Clone the Repository

```bash
git clone https://github.com/bipulsinghaniya/AlgoJudge.git
cd AlgoJudge
```

### 2. Configure the Backend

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

Start the backend server:

```bash
npm run dev
```

### 3. Configure the Frontend

Open a new terminal from the project root.

```bash
cd frontend
npm install
npm run dev
```

Open the local URL displayed in the terminal.

> Never commit your `.env` file or sensitive credentials
> to version control.

## Application Preview

Explore the live application to experience:

- User Registration & Login
- Email OTP Verification
- Coding Problem Dashboard
- Interactive Code Editor
- Code Execution & Submission Results
- Admin Problem Management

[Explore AlgoJudge](https://algojudge-frontend.onrender.com/signup)

## Engineering Highlights

- Separation of frontend and backend responsibilities.
- REST API-based client-server communication.
- JWT-based authentication and protected application features.
- Redis-based temporary OTP management.
- MongoDB-based persistent data management.
- Centralized frontend state management using Redux Toolkit.
- Test case-based automated code evaluation.
- Administrative problem management functionality.

## Future Roadmap

- [ ] AI-powered coding assistance
- [ ] Contest and leaderboard system
- [ ] Advanced submission analytics
- [ ] Premium problems with Razorpay integration
- [ ] Improved mobile responsiveness
- [ ] Docker-based deployment

## Contributing

Contributions, suggestions, and improvements are welcome.

1. Fork the repository.
2. Create a feature branch.
3. Commit your changes.
4. Push the branch.
5. Open a pull request.

## Developer

**Bipul Singhaniya**

Full Stack Developer | AI/ML Enthusiast

[![Portfolio](https://img.shields.io/badge/Portfolio-Visit_Website-10B981?style=for-the-badge&logo=googlechrome&logoColor=white)](https://bipulsinghaniya.in)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/bipul-singhaniya/)
[![GitHub](https://img.shields.io/badge/GitHub-Follow-181717?style=for-the-badge&logo=github)](https://github.com/bipulsinghaniya)
[![Email](https://img.shields.io/badge/Email-Contact-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:singhaniyabipul9@gmail.com)

---

<div align="center">

If you find this project useful, consider giving it a ⭐

**Built with curiosity, code, and continuous learning.**

</div>
