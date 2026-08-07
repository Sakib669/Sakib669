# Hi, I'm Shafiqul Islam Sakib 👋

### 🚀 AI Full-Stack Developer | RAG & LLM Integration Specialist

<div align="center">
  
[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&pause=1000&color=6C63FF&center=true&vCenter=true&width=435&lines=AI+Full-Stack+Developer;RAG+%26+LLM+Integration+Specialist;Building+Production-Ready+AI+Apps;TypeScript+%7C+Next.js+%7C+LangChain)](https://git.io/typing-svg)

</div>

I architect and deploy **production-ready AI-powered SaaS applications**. My core focus is bridging the gap between modern web technologies (Next.js, Node.js, TypeScript) and advanced AI capabilities—specifically building complex **RAG (Retrieval-Augmented Generation)** pipelines, asynchronous worker systems, and real-time AI streaming interfaces.

🇧🇩 Based in Dhaka, Bangladesh | 🌍 Open to Remote Opportunities

---

## 📊 GitHub Stats

<div align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=Sakib669&show_icons=true&theme=tokyonight&hide_border=true" height="170" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Sakib669&layout=compact&theme=tokyonight&hide_border=true" height="170" />
</div>

---

## 🛠️ Core Tech Stack

### 💻 Languages & Frameworks
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express.js](https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express&logoColor=white)

### 🤖 AI / LLM Stack
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![Google Gemini](https://img.shields.io/badge/Gemini-4285F4?style=for-the-badge&logo=google&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=for-the-badge&logo=openai&logoColor=white)
![Groq](https://img.shields.io/badge/Groq-FF6B00?style=for-the-badge&logo=groq&logoColor=white)

### 📦 Databases & Vector Search
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=for-the-badge&logo=prisma&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![Qdrant](https://img.shields.io/badge/Qdrant-4B4B4B?style=for-the-badge&logo=qdrant&logoColor=white)

### ⚡ Async & Infrastructure
![BullMQ](https://img.shields.io/badge/BullMQ-FF6B00?style=for-the-badge&logo=bullmq&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Docker Compose](https://img.shields.io/badge/Docker_Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white)

### 🔐 Auth & Payments
![Clerk](https://img.shields.io/badge/Clerk-6C47FF?style=for-the-badge&logo=clerk&logoColor=white)
![Stripe](https://img.shields.io/badge/Stripe-008CDD?style=for-the-badge&logo=stripe&logoColor=white)

### 🚀 Cloud & Deployment
![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)
![Render](https://img.shields.io/badge/Render-46E3B7?style=for-the-badge&logo=render&logoColor=white)
![Upstash](https://img.shields.io/badge/Upstash-00E8A3?style=for-the-badge&logo=upstash&logoColor=white)

---

## 🚀 Featured Projects

### 🧠 [PDF RAG System — AI Document Search & Q&A](https://pdf-rag-sable.vercel.app/)
[![Live Demo](https://img.shields.io/badge/Live_Demo-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://pdf-rag-sable.vercel.app/)
[![GitHub Repo](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Sakib669/pdf-rag)

*A full‑stack RAG application allowing users to upload PDFs and query document content through semantic search and generative AI.*

- **Architecture:** Designed a scalable ingestion pipeline where a Node.js backend queues PDF parsing jobs to **BullMQ/Redis** workers. Workers chunk text, generate **Gemini embeddings**, and store them in **Qdrant Cloud** (Vector DB).
- **AI Integration:** Utilized **LangChain.js** to perform similarity searches in Qdrant and pass contextual chunks to Gemini for hallucination‑free, grounded answers.
- **Infrastructure:** Fully containerized with **Docker Compose** (separating web app, API, and worker services) for reliable horizontal scaling on Render.
- *(👉 Check out the [System Architecture Diagram](https://github.com/Sakib669/pdf-rag) in the repo)*

---

### 💼 [TaskFlow — AI‑Powered SaaS Task Manager](https://task-tracker-zndi.onrender.com/)
[![Live Demo](https://img.shields.io/badge/Live_Demo-000000?style=for-the-badge&logo=render&logoColor=white)](https://task-tracker-zndi.onrender.com/)
[![GitHub Repo](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Sakib669/task-tracker)

*A production SaaS platform featuring AI task generation, Kanban boards, and automated subscription billing.*

- **AI Background Processing:** Built an AI task generator using **Groq/LLaMA 3.3**. Natural language goals are sent to **BullMQ** workers to generate structured tasks without blocking the main thread.
- **Billing & Access:** Implemented **Stripe** recurring billing with webhook handling to automatically upgrade/downgrade user plans and toggle Role‑Based Access Control (RBAC).
- **Performance:** Implemented Redis caching and Zod schema validation to ensure high reliability and fast API responses on Render.

---

### 🎙️ [AI Companion — Real‑Time Voice Tutor](https://saas-app-zkz4.onrender.com/)
[![Live Demo](https://img.shields.io/badge/Live_Demo-000000?style=for-the-badge&logo=render&logoColor=white)](https://saas-app-zkz4.onrender.com/)
[![GitHub Repo](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Sakib669/saas-app)

*A low‑latency, voice‑based conversational tutoring platform.*

- **Real‑Time Streaming:** Integrated **Vapi AI** and **OpenAI** for bi‑directional, low‑latency audio streaming, creating a natural conversational learning experience.
- **Monetization & Limits:** Engineered a Freemium model using **Clerk** for auth and **Redis‑based rate limiting** to manage companion creation limits for free vs. pro tiers.
- **Analytics:** Orchestrated background workers via BullMQ to handle asynchronous session analytics and email triggers post‑conversation.

---

## 📈 What I'm Focused On Now

- 🔬 Deepening my expertise in **Agentic Workflows** (LangGraph) and advanced **Vector Database** optimizations.
- 🏗️ Building highly scalable, event‑driven microservice architectures.
- ⚡ Exploring edge computing for faster LLM inference delivery.

---

## 📫 Let's Connect

[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:shafiqul.dev@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/sakib669)
[![Portfolio](https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://portfolio-sakib-gamma.vercel.app/)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Sakib669)

---

<div align="center">
  
***"Shipping code is easy; shipping reliable, AI‑augmented systems is an engineering discipline."***

</div>

---

## 📝 License

MIT © [Shafiqul Islam Sakib](https://github.com/Sakib669)
