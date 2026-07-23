<p align="center">
  <img src="assets/banner.png" alt="CareerCopilot AI Banner" width="100%">
</p>

<div align="center">



<div align="center">

# 🚀 CareerCopilot AI

### An AI-Powered Career Guidance Platform using Multi-Agent AI, LangGraph & Retrieval-Augmented Generation (RAG)

<p align="center">

![Python](https://img.shields.io/badge/Python-3.11-blue?logo=python)
![FastAPI](https://img.shields.io/badge/FastAPI-0.115+-009688?logo=fastapi)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react)
![TypeScript](https://img.shields.io/badge/TypeScript-5-blue?logo=typescript)
![LangGraph](https://img.shields.io/badge/LangGraph-Multi--Agent-success)
![Groq](https://img.shields.io/badge/Groq-LLM-black)
![ChromaDB](https://img.shields.io/badge/VectorDB-ChromaDB-orange)
![Redis](https://img.shields.io/badge/Redis-Cache-red?logo=redis)
![MySQL](https://img.shields.io/badge/MySQL-Database-blue?logo=mysql)
![Docker](https://img.shields.io/badge/Docker-Container-blue?logo=docker)

</p>

---

### 🎯 Empowering Students & Professionals with AI-Driven Career Intelligence

CareerCopilot AI is a full-stack intelligent career guidance platform that leverages **Multi-Agent AI**, **LangGraph**, **FastAPI**, **React**, and **Retrieval-Augmented Generation (RAG)** to help students and job seekers build stronger careers.

The platform analyzes resumes, evaluates ATS compatibility, identifies skill gaps, recommends career paths, conducts AI-powered mock interviews, and answers career-related questions through an intelligent knowledge assistant.

</div>

---

# 🌟 Key Highlights

- 🤖 Multi-Agent AI Architecture
- 🧠 LangGraph-based Agent Orchestration
- 📄 Resume Analysis & ATS Evaluation
- 📈 Skill Gap Detection
- 🎯 Personalized Career Recommendations
- 💬 AI Mock Interview Assistant
- 📚 Knowledge Assistant using RAG + ChromaDB
- ⚡ Real-Time Streaming AI Responses
- 🔐 JWT Authentication
- 🗂️ Chat History Management
- 📊 Modular & Scalable Backend
- 🐳 Dockerized Deployment
- ☁️ Production-Ready Architecture

---

# 📌 Problem Statement

Students and job seekers often struggle with:

- Creating ATS-friendly resumes
- Understanding missing technical skills
- Choosing suitable career paths
- Preparing for interviews
- Finding reliable learning resources
- Receiving personalized career guidance

CareerCopilot AI addresses these challenges by combining modern Large Language Models with Retrieval-Augmented Generation and specialized AI agents.

---

# 🚀 Features

| Feature | Description |
|----------|-------------|
| 📄 Resume Upload | Upload resumes securely for AI analysis |
| 📊 ATS Score | Evaluate resume compatibility with ATS systems |
| 🧠 Resume Analysis | Extract skills, strengths, and improvement suggestions |
| 🎯 Skill Gap Analysis | Identify missing skills for target roles |
| 💼 Career Recommendation | Personalized career path suggestions |
| 🤖 Mock Interview | AI-generated interview questions and feedback |
| 📚 Knowledge Assistant | RAG-powered assistant with contextual responses |
| 💬 Streaming Chat | Token-by-token AI responses |
| 🗂️ Chat History | Save and revisit previous conversations |
| 🔒 Authentication | Secure JWT-based login system |
| 🐳 Docker Support | Containerized deployment |

---

# 🏗️ System Architecture

```mermaid
flowchart LR

User --> React

React --> FastAPI

FastAPI --> LangGraph

LangGraph --> ResumeAgent
LangGraph --> SkillGapAgent
LangGraph --> CareerAgent
LangGraph --> InterviewAgent
LangGraph --> KnowledgeAgent

KnowledgeAgent --> ChromaDB
KnowledgeAgent --> Groq

FastAPI --> MySQL
FastAPI --> Redis
```

---

# 🤖 AI Architecture

CareerCopilot AI follows a **Supervisor-Based Multi-Agent Architecture**.

Instead of using a single AI model for every task, the platform intelligently routes each request to a specialized AI agent capable of solving that specific problem.

## AI Agents

| Agent | Responsibility |
|--------|----------------|
| Resume Agent | Resume parsing, analysis, ATS evaluation |
| Skill Gap Agent | Skill extraction and missing skill detection |
| Career Agent | Career guidance and recommendations |
| Interview Agent | Mock interview generation and evaluation |
| Knowledge Agent | RAG-powered knowledge retrieval |
| LangGraph Supervisor | Routes user requests to the appropriate AI agent |

---

# 🧠 LangGraph Workflow

```mermaid
flowchart TD

UserQuery

UserQuery --> Supervisor

Supervisor --> ResumeAgent
Supervisor --> SkillGapAgent
Supervisor --> CareerAgent
Supervisor --> InterviewAgent
Supervisor --> KnowledgeAgent

KnowledgeAgent --> ChromaDB
KnowledgeAgent --> Groq

ResumeAgent --> Response
SkillGapAgent --> Response
CareerAgent --> Response
InterviewAgent --> Response
KnowledgeAgent --> Response

Response --> User
```

---

# 🛠️ Technology Stack

## Frontend

- React
- TypeScript
- Vite
- Tailwind CSS
- React Router

## Backend

- FastAPI
- Python
- SQLAlchemy
- Alembic
- Pydantic

## AI Stack

- LangGraph
- Groq LLM
- ChromaDB
- Sentence Transformers
- Retrieval-Augmented Generation (RAG)

## Database

- MySQL

## Caching

- Redis

## Deployment

- Docker
- Docker Compose

---

# 📂 Project Structure

```text
CareerCopilot-AI
│
├── backend/
│   └── careercopilot-backend/
│       ├── app/
│       ├── alembic/
│       ├── tests/
│       ├── uploads/
│       ├── chroma_db/
│       ├── Dockerfile
│       ├── pyproject.toml
│       └── docker-compose.yml
│
├── frontend/
│   └── careercopilot-frontend/
│       ├── src/
│       ├── public/
│       ├── package.json
│       └── Dockerfile
│
├── README.md
└── .gitignore
```

# ⚙️ Installation Guide

## Prerequisites

Before running the project, ensure the following software is installed:

| Software | Version |
|----------|---------|
| Python | 3.11+ |
| Node.js | 20+ |
| npm | Latest |
| MySQL | 8.0+ |
| Redis | Latest |
| Docker | Latest |
| Docker Compose | Latest |
| Git | Latest |

---

# 📥 Clone the Repository

```bash
git clone https://github.com/<YOUR_USERNAME>/CareerCopilot-AI.git

cd CareerCopilot-AI
```

---

# 🖥️ Backend Setup

Navigate to the backend directory:

```bash
cd backend/careercopilot-backend
```

Install dependencies using Poetry:

```bash
poetry install
```

Create the database tables:

```bash
poetry run python create_tables.py
```

Start the FastAPI server:

```bash
poetry run uvicorn app.main:app --reload
```

Backend will run at:

```
http://localhost:8000
```

---

# 💻 Frontend Setup

Navigate to the frontend:

```bash
cd frontend/careercopilot-frontend
```

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

Frontend will run at:

```
http://localhost:5173
```

---

# 🔑 Environment Variables

Create a `.env` file in the backend root.

Example:

```env
MYSQL_HOST=localhost
MYSQL_PORT=3306
MYSQL_USER=root
MYSQL_PASSWORD=your_password
MYSQL_DATABASE=careercopilot

SECRET_KEY=your_secret_key

GROQ_API_KEY=your_groq_api_key

REDIS_HOST=localhost
REDIS_PORT=6379

CHROMA_DB_PATH=./chroma_db
```

> ⚠️ Never commit your `.env` file. Only commit `.env.example`.

---

# 🐳 Docker Deployment

Build and start all services:

```bash
docker-compose up --build
```

Run in detached mode:

```bash
docker-compose up -d
```

Stop all services:

```bash
docker-compose down
```

---

# 🗄️ Database

The application uses **MySQL** for persistent storage.

Main entities include:

- Users
- Resumes
- Chat Sessions
- Interview Sessions
- Notifications
- Authentication Data

Database migrations are handled using **Alembic**.

---

# ⚡ Redis

Redis is used for:

- Session management
- Chat history indexing
- Response caching
- Streaming support

---

# 📚 ChromaDB

The Knowledge Assistant uses **ChromaDB** as its vector database.

Workflow:

1. Documents are embedded.
2. Stored as vectors.
3. Similarity search retrieves relevant context.
4. Groq LLM generates the final response.

---

# 🔀 API Overview

| Method | Endpoint | Purpose |
|---------|----------|---------|
| POST | `/auth/register` | Register a new user |
| POST | `/auth/login` | User login |
| POST | `/resume/upload` | Upload resume |
| POST | `/resume/analyze` | Analyze resume |
| POST | `/ats/score` | ATS compatibility score |
| POST | `/skill-gap/analyze` | Skill gap analysis |
| POST | `/career/recommend` | Career recommendations |
| POST | `/interview/start` | Start mock interview |
| POST | `/agent/chat` | AI chat |
| GET | `/agent/sessions` | Retrieve chat history |

> *Endpoints may vary slightly depending on your implementation.*

---

# 🔄 Request Flow

```mermaid
sequenceDiagram

participant User
participant Frontend
participant Backend
participant Supervisor
participant AIAgent
participant Groq

User->>Frontend: Submit Request

Frontend->>Backend: API Request

Backend->>Supervisor: Route Query

Supervisor->>AIAgent: Select Appropriate Agent

AIAgent->>Groq: Generate Response

Groq-->>AIAgent: AI Output

AIAgent-->>Backend: Structured Response

Backend-->>Frontend: JSON Response

Frontend-->>User: Display Result
```

---

# 🔐 Security

CareerCopilot AI follows several security best practices:

- JWT Authentication
- Password Hashing
- Environment Variable Isolation
- Protected API Routes
- Ownership Validation
- SQLAlchemy ORM Protection
- Docker Environment Isolation

---

# 📈 Performance Optimizations

Implemented optimizations include:

- LangGraph intelligent routing
- Redis caching
- ChromaDB vector search
- Streaming AI responses
- Optimized SQL queries
- Modular architecture
- Dockerized deployment

---

# 🧪 Testing

Testing includes:

- Routing validation
- AI workflow verification
- Backend functionality testing
- Authentication testing
- Resume workflow testing
- Chat session validation

---

# 📌 Known Limitations

Current known limitations:

- Notification module is under refinement.
- Internet connection is required for AI responses.
- Large document uploads may take additional processing time.

These do not affect the core functionality of the platform.

---

# 🚀 Deployment

CareerCopilot AI is designed to support both local development and production deployment.

### Deployment Architecture

```mermaid
flowchart LR

User --> Frontend

Frontend --> Backend

Backend --> LangGraph

Backend --> MySQL

Backend --> Redis

Backend --> ChromaDB

LangGraph --> Groq
```

---

## Deployment Checklist

Before deploying, ensure that:

- [ ] Environment variables are configured
- [ ] MySQL is running
- [ ] Redis is available
- [ ] ChromaDB has been initialized
- [ ] Docker is installed (recommended)
- [ ] Required ports are open
- [ ] HTTPS is configured for production

---

# 📈 Roadmap

### ✅ Completed

- Multi-Agent AI Architecture
- Resume Analysis
- ATS Score Analysis
- Skill Gap Detection
- Career Recommendation
- AI Mock Interview
- Knowledge Assistant (RAG)
- JWT Authentication
- Chat History
- Streaming AI Responses
- Docker Support
- LangGraph Supervisor Routing

---

### 🔜 Future Enhancements

- 📱 Mobile Application
- 🌐 Multi-language Support
- 📊 Resume Analytics Dashboard
- 🎙️ Voice-based Mock Interviews
- 📄 AI Resume Generator
- 🧑‍💼 Company-specific Interview Preparation
- 📚 Personalized Learning Roadmaps
- ☁️ Cloud Deployment
- 📈 User Progress Tracking
- 🔔 Enhanced Notification System

---

# 🏆 Project Highlights

✔ Modular Multi-Agent AI Architecture

✔ Retrieval-Augmented Generation (RAG)

✔ LangGraph-based Intelligent Routing

✔ Dockerized Full Stack Application

✔ JWT Authentication

✔ Scalable Backend Design

✔ Modern React Frontend

✔ Vector Search using ChromaDB

✔ Redis-powered Performance Optimization

✔ Production-Oriented Project Structure

---

# 🤝 Contributing

Contributions are welcome!

If you would like to improve CareerCopilot AI:

1. Fork the repository
2. Create a feature branch

```bash
git checkout -b feature/new-feature
```

3. Commit your changes

```bash
git commit -m "Add new feature"
```

4. Push the branch

```bash
git push origin feature/new-feature
```

5. Open a Pull Request

Please ensure that your changes are properly tested before submitting.

---

# 📜 License

This project is licensed under the **MIT License**.

See the `LICENSE` file for more information.

---

# 👨‍💻 Author

## Koundinya N

Computer Science & Engineering (AI & ML)

Vidya Jyothi Institute of Technology

Hyderabad, India

### Connect with me

- GitHub: https://github.com/<your-username>
- LinkedIn: https://linkedin.com/in/<your-profile>

---

# 🙏 Acknowledgements

This project was built using several outstanding open-source technologies.

Special thanks to the communities behind:

- FastAPI
- React
- LangGraph
- Groq
- ChromaDB
- Redis
- MySQL
- Docker
- Tailwind CSS

Their contributions made this project possible.

---

# ⭐ Support

If you found this project helpful:

⭐ Star this repository

🍴 Fork it

📢 Share it with others

Contributions, suggestions, and feedback are always appreciated.

---

# 📬 Contact

For questions, collaboration, or project discussions:

📧 Email: <your-email>

💼 LinkedIn: https://linkedin.com/in/<your-profile>

🐙 GitHub: https://github.com/<your-username>

---

<div align="center">

## 🌟 Thank You for Visiting CareerCopilot AI!

If this project helped or inspired you, consider giving it a ⭐ on GitHub.

Built with ❤️ using FastAPI, React, LangGraph, Groq, ChromaDB, Redis, and Docker.

</div>
