<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=200&section=header&text=Modular%20Skills%20Assessment&fontSize=65&fontAlignY=35&desc=AI-Powered%20Scenario%20Evaluation%20Platform&descAlignY=55&descAlign=50" />
</div>

<p align="center">
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React" />
  <img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white" alt="Express" />
  <img src="https://img.shields.io/badge/MongoDB-4EA94B?style=for-the-badge&logo=mongodb&logoColor=white" alt="MongoDB" />
  <img src="https://img.shields.io/badge/Anthropic-000000?style=for-the-badge&logo=anthropic&logoColor=white" alt="Claude API" />
</p>

> A full-stack MERN platform designed to assist students with scenario-based assessments. The system leverages **Anthropic's Claude AI** to intelligently analyze student responses and provide accurate feedback on whether their answers match complex real-world scenarios.

---

## ✨ Core Features

- 🎓 **Student & Teacher Portals:** Comprehensive user management supporting distinct roles, classes, notifications, and progress tracking.
- 🧠 **AI Scenario Evaluation:** Integrates directly with Anthropic's Claude API to parse, analyze, and evaluate free-text student answers against scenario rubrics.
- ⚛️ **Modern Frontend:** Built with React and Vite for a lightning-fast, highly responsive user interface.
- 🔒 **Local & Cloud Ready:** Designed so core functionality (management, classes, tracking) runs completely locally, with external AI API routes completely decoupled.

---

## 🏗️ System Architecture

```mermaid
graph LR
    User([Student / Teacher]) --> |Submit Answer| UI(React/Vite Frontend)
    
    subgraph "Backend Services"
        UI <==> |REST API| Node(Express API)
        Node <==> |Read/Write| DB[(MongoDB)]
        Node -.-> |`/api/claude`| Claude[Anthropic Claude AI]
    end
```

---

## 🚀 Quick Start

The project is designed to run entirely locally using VS Code. 

### 📋 Prerequisites
- **Node.js** v18+ ([Download](https://nodejs.org/en/))
- **MongoDB Community Server** + **MongoDB Compass**
- *(Optional)* **Anthropic API key** for AI routes

### 1️⃣ Backend Setup
1. Extract the ZIP and open the project folder in **VS Code**.
2. Open the `backend` folder.
3. Ensure your `.env` file is present with at least:
```env
MONGO_URI=mongodb://127.0.0.1:27017/modular_skills
ANTHROPIC_API_KEY=your-key-here   # Optional, but required for AI features
NODE_ENV=development
```
4. Open the terminal and run:
```bash
npm install
node app.js
```
*The backend server will start at `http://localhost:5000`.*

### 2️⃣ Frontend Setup
1. Open a new terminal and navigate to the `frontend` folder.
2. Install and run:
```bash
npm install
npm run dev
```
*The browser will open at `http://localhost:5173/`. All frontend API calls connect to the backend automatically.*

---

## ⚠️ Important Notes

> [!WARNING]
> **AI Functionality:** The AI features are **not functional by default** because connecting to Anthropic Claude requires an active subscription key. 
> 
> However, **all other parts of the app** (students, teachers, notifications, classes) will function fully locally without an API key! Make sure your local MongoDB instance is running before launching the backend.

---

## 🎓 About

Developed by **Mohamad Atamleh** <br/>
[GitHub](https://github.com/MohamadAtamneh404) | [LinkedIn](https://linkedin.com/in/mohamad-atamleh-a43185381)
