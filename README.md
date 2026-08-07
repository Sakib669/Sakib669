```markdown
# Hi, I'm Shafiqul Islam Sakib 👋

### AI Full-Stack Developer | RAG & LLM Integration Specialist

I architect and deploy production-ready AI-powered SaaS applications. My core focus is bridging the gap between modern web technologies (Next.js, Node.js, TypeScript) and advanced AI capabilities—specifically building complex RAG (Retrieval-Augmented Generation) pipelines, asynchronous worker systems, and real-time AI streaming interfaces.

🇧🇩 Based in Dhaka, Bangladesh | Open to Remote Opportunities

---

### 🛠️ Core Tech Stack

- **Languages:** TypeScript, JavaScript, SQL
- **Frontend:** React, Next.js 15 (App Router), Tailwind CSS, shadcn/ui
- **Backend & APIs:** Node.js, Express.js, REST APIs, Zod Validation
- **AI / LLM Stack:** LangChain.js, LangGraph, Google Gemini, Groq (LLaMA 3.3), Vapi AI, Prompt Engineering, Embeddings
- **Databases & Vector Search:** PostgreSQL (Prisma), Supabase, Redis, Qdrant (Vector DB)
- **Async & Infrastructure:** BullMQ, Docker, Docker Compose
- **Integrations:** Clerk, NextAuth, Stripe (Webhooks & Subscriptions), RBAC
- **Cloud & Deployment:** Vercel, Render, Upstash, Qdrant Cloud

---

### 🚀 Featured Projects

#### 🧠 [PDF RAG System — AI Document Search & Q&A](#) | [[Live](https://pdf-rag-sable.vercel.app/](#) | [[GitHub](https://github.com/Sakib669/pdf-rag)](#)
*A full-stack RAG application allowing users to upload PDFs and query document content through semantic search and generative AI.*

- **Architecture:** Designed a scalable ingestion pipeline where a Node.js backend queues PDF parsing jobs to **BullMQ/Redis** workers. Workers chunk text, generate **Gemini embeddings**, and store them in **Qdrant Cloud** (Vector DB).
- **AI Integration:** Utilized **LangChain.js** to perform similarity searches in Qdrant and pass contextual chunks to Gemini for hallucination-free, grounded answers.
- **Infrastructure:** Fully containerized with **Docker Compose** (separating web app, API, and worker services) for reliable horizontal scaling on Render.
- *(👉 Check out the [System Architecture Diagram](#) in the repo)*

#### 💼 [TaskFlow — AI-Powered SaaS Task Manager](#) | [[Live](https://task-tracker-zndi.onrender.com/](#) | [[GitHub](https://github.com/Sakib669/task-tracker)](#)
*A production SaaS platform featuring AI task generation, Kanban boards, and automated subscription billing.*

- **AI Background Processing:** Built an AI task generator using **Groq/LLaMA 3.3**. Natural language goals are sent to **BullMQ** workers to generate structured tasks without blocking the main thread.
- **Billing & Access:** Implemented **Stripe** recurring billing with webhook handling to automatically upgrade/downgrade user plans and toggle Role-Based Access Control (RBAC).
- **Performance:** Implemented Redis caching and Zod schema validation to ensure high reliability and fast API responses on Render.

#### 🎙️ [AI Companion — Real-Time Voice Tutor](#) | [[Live](https://saas-app-zkz4.onrender.com/)](#) | [[GitHub](https://github.com/Sakib669/saas-app)](#)
*A low-latency, voice-based conversational tutoring platform.*

- **Real-Time Streaming:** Integrated **Vapi AI** and **OpenAI** for bi-directional, low-latency audio streaming, creating a natural conversational learning experience.
- **Monetization & Limits:** Engineered a Freemium model using **Clerk** for auth and **Redis-based rate limiting** to manage companion creation limits for free vs. pro tiers.
- **Analytics:** Orchestrated background workers via BullMQ to handle asynchronous session analytics and email triggers post-conversation.

---

### 📈 What I'm Focused On Now
- Deepening my expertise in **Agentic Workflows** (LangGraph) and advanced **Vector Database** optimizations.
- Building highly scalable, event-driven microservice architectures.
- Exploring edge computing for faster LLM inference delivery.

---

### 📫 Let's Connect

- **Email:** shafiqul.dev@gmail.com
- **LinkedIn:** [linkedin.com/in/sakib669](#)
- **Portfolio:** [[Insert Portfolio Link](https://portfolio-sakib-gamma.vercel.app/](#)

*"Shipping code is easy; shipping reliable, AI-augmented systems is an engineering discipline."*
```
