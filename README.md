````markdown
# Shafiqul Islam Sakib

### AI Full-Stack Developer · TypeScript · Next.js · RAG · LLM Applications

Building production-oriented web applications and AI-powered products with modern TypeScript technologies.

[![Portfolio](https://img.shields.io/badge/Portfolio-Visit-000000?style=flat&logo=vercel&logoColor=white)](https://portfolio-sakib-gamma.vercel.app/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/sakib669/)
[![Email](https://img.shields.io/badge/Email-Contact-EA4335?style=flat&logo=gmail&logoColor=white)](mailto:shafiqul.dev@gmail.com)


---

## 👨‍💻 About Me

```typescript
const sakib = {
  role: "AI Full-Stack Developer",
  location: "Dhaka, Bangladesh 🇧🇩",

  frontend: [
    "Next.js",
    "React",
    "TypeScript",
    "Tailwind CSS"
  ],

  backend: [
    "Node.js",
    "Express",
    "PostgreSQL",
    "Prisma",
    "Redis",
    "BullMQ"
  ],

  ai: [
    "RAG",
    "LangChain.js",
    "LangGraph",
    "Google Gemini",
    "OpenAI",
    "Embeddings",
    "Vector Search"
  ],

  infrastructure: [
    "Docker",
    "Vercel",
    "Render",
    "Upstash",
    "Qdrant"
  ],

  focus: "Building scalable full-stack and AI-powered applications",
  available: true,
};
````

> I build full-stack applications and AI-powered products with **TypeScript, Next.js, Node.js, PostgreSQL, Redis, Docker, and modern LLM tooling**. My current focus is AI application engineering, particularly **RAG systems, embeddings, vector search, LLM integrations, and production-ready SaaS architecture**.

---

## 🛠️ Tech Stack

### Frontend

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat\&logo=typescript\&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat\&logo=javascript\&logoColor=black)
![React](https://img.shields.io/badge/React-61DAFB?style=flat\&logo=react\&logoColor=black)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat\&logo=next.js\&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat\&logo=tailwindcss\&logoColor=white)

### Backend & Database

![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat\&logo=node.js\&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat\&logo=express\&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat\&logo=postgresql\&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=flat\&logo=prisma\&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat\&logo=redis\&logoColor=white)
![BullMQ](https://img.shields.io/badge/BullMQ-E53935?style=flat)

### AI & RAG

![LangChain](https://img.shields.io/badge/LangChain.js-1C3C3C?style=flat\&logo=langchain\&logoColor=white)
![Google Gemini](https://img.shields.io/badge/Google_Gemini-4285F4?style=flat\&logo=google\&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat\&logo=openai\&logoColor=white)
![Qdrant](https://img.shields.io/badge/Qdrant-FF4F64?style=flat)
![RAG](https://img.shields.io/badge/RAG-LLM_Applications-6C5CE7?style=flat)

### DevOps & Tools

![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat\&logo=docker\&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat\&logo=git\&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat\&logo=github\&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat\&logo=vercel\&logoColor=white)
![Render](https://img.shields.io/badge/Render-46E3B7?style=flat\&logo=render\&logoColor=black)

---

# 🚀 Featured Projects

## 📄 PDF RAG System

Full-stack Retrieval-Augmented Generation application that allows users to upload PDF documents and ask questions against their content.

**Stack:**
`Next.js` `TypeScript` `Express` `LangChain.js` `Google Gemini` `Qdrant` `Redis` `BullMQ` `Docker` `Clerk`

### Highlights

* Built an asynchronous PDF ingestion pipeline using **BullMQ + Redis**.
* Extracted and chunked PDF content using **LangChain PDFLoader + RecursiveCharacterTextSplitter**.
* Generated semantic embeddings using **Google Gemini**.
* Stored and retrieved document vectors using **Qdrant Cloud**.
* Implemented retrieval-augmented responses using **Gemini + LangChain.js**.
* Containerized the backend and worker with **Docker**.
* Deployed the frontend on **Vercel** and backend infrastructure on **Render**.

🔗 **[Live Demo](https://pdf-rag-sable.vercel.app/)**
💻 **[Source Code](https://github.com/Sakib669/pdf-rag)**

---

## 📋 TaskFlow — AI SaaS Task Management

Production-oriented SaaS task management platform combining AI task generation, subscription billing, asynchronous processing, and real-time Kanban workflows.

**Stack:**
`Next.js` `TypeScript` `PostgreSQL` `Prisma` `Redis` `BullMQ` `Stripe` `Groq AI` `Docker` `Upstash`

### Highlights

* Built the platform using **Next.js App Router, PostgreSQL, Prisma, and TypeScript**.
* Integrated **Groq AI** to transform natural-language goals into structured tasks.
* Implemented asynchronous AI processing and Stripe webhook handling with **BullMQ + Redis**.
* Built a drag-and-drop Kanban workflow with optimistic UI updates.
* Implemented authentication, RBAC, Zod validation, rate limiting, and structured error handling.
* Integrated **Stripe subscriptions and webhooks** for SaaS billing.
* Containerized and deployed the application using **Docker + Render**.

🔗 **[Live Demo](https://taskflow.onrender.com)**
💻 **[Source Code](https://github.com/Sakib669/task-tracker)**

---

## 🎙️ AI Companion — Real-Time Voice Tutor

Real-time AI voice tutoring platform where users can create personalized AI companions and interact through conversational voice sessions.

**Stack:**
`Next.js` `TypeScript` `Vapi AI` `OpenAI` `Supabase` `Clerk` `Redis` `BullMQ` `Docker`

### Highlights

* Built real-time conversational AI experiences using **Vapi AI + OpenAI**.
* Optimized audio streaming and session handling to reduce response latency.
* Implemented multi-tenant authentication and tier-based access using **Clerk + Supabase**.
* Added distributed Redis rate limiting to protect AI APIs and prevent abuse.
* Implemented asynchronous background processing using **BullMQ workers**.
* Containerized and deployed web and worker services using **Docker + Render**.

🔗 **[Live Demo](#)**
💻 **[Source Code](#)**

---

# 🧠 AI Engineering Focus

Currently focused on building practical AI applications rather than model training.

```text
LLM Applications
       │
       ├── RAG
       │    ├── Document Loading
       │    ├── Chunking
       │    ├── Embeddings
       │    ├── Vector Search
       │    └── Retrieval Pipelines
       │
       ├── LangChain.js
       ├── LangGraph
       ├── Gemini / OpenAI
       ├── AI Agents
       └── AI-powered SaaS
```

My current goal is to combine **strong full-stack engineering with practical AI application development**.

---

# 📊 GitHub Stats

![GitHub Stats](https://github-readme-stats.vercel.app/api?username=Sakib669\&show_icons=true\&hide_border=true\&theme=transparent)

![Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=Sakib669\&layout=compact\&hide_border=true\&theme=transparent)

---

# 🤝 Let's Connect

|   Platform   | Link                                                                          |
| :----------: | :---------------------------------------------------------------------------- |
|  💼 LinkedIn | [linkedin.com/in/sakib669](https://www.linkedin.com/in/sakib669/)             |
| 🌍 Portfolio | [portfolio-sakib-gamma.vercel.app](https://portfolio-sakib-gamma.vercel.app/) |
|   📧 Email   | [shafiqul.dev@gmail.com](mailto:shafiqul.dev@gmail.com)                       |
|   🐙 GitHub  | [github.com/Sakib669](https://github.com/Sakib669)                            |

---

> *"Build things that solve real problems. Then make them production-ready."*

⭐ **If you find my projects useful, consider giving them a star!**

```
```
