<div align="center">
<h1>Hi, I'm Shafiqul Islam Sakib 👋</h1>
<h3>Full-Stack Developer &nbsp;•&nbsp; Backend, SaaS &amp; Applied AI</h3>

<p>
  <a href="https://www.linkedin.com/in/sakib669/"><img src="https://img.shields.io/badge/Status-Open%20to%20Opportunities-2EA44F?style=for-the-badge" alt="Open to Opportunities" /></a>
  <a href="https://portfolio-sakib-gamma.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-Visit%20Site-0F172A?style=for-the-badge" alt="Portfolio" /></a>
  <a href="https://drive.google.com/file/d/1VHvcwblJAOubs0D6-eizrS63IMY73gXe/view?usp=sharing"><img src="https://img.shields.io/badge/Resume-View%20PDF-1D4ED8?style=for-the-badge&logo=googledrive&logoColor=white" alt="Resume PDF" /></a>
  <a href="https://www.linkedin.com/in/sakib669/"><img src="https://img.shields.io/badge/LinkedIn-Sakib669-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:shafiqul.dev@gmail.com"><img src="https://img.shields.io/badge/Email-shafiqul.dev%40gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

<p>
  <strong>📍 Dhaka, Bangladesh (UTC+6)</strong> &nbsp;•&nbsp;
  <strong>🎓 B.Sc. in EEE, Faridpur Engineering College (DU Tech.)</strong> &nbsp;•&nbsp;
  <strong>🌍 Open to Remote &amp; Onsite Roles</strong>
</p>

</div>

---

## 👨‍💻 About Me

Full-stack developer with internship experience building **multi-tenant SaaS backends**, **cross-border e-commerce checkout systems**, **Retrieval-Augmented Generation (RAG) apps**, and **FastAPI machine learning services**. I focus on transactional data integrity, clean REST API design, background job processing, and automated testing.

| Focus Area | What I Build | Core Stack |
| :--- | :--- | :--- |
| **Multi-Tenant SaaS & ERP** | Request-scoped tenant isolation (`AsyncLocalStorage`), Redis context switching, RBAC, idempotent webhooks | `NestJS` • `Sequelize` • `PostgreSQL` • `Redis` |
| **Concurrency & Checkout** | Multi-supplier cart splitting, MOQ enforcement, `SELECT FOR UPDATE` row locks, advisory locks, idempotency keys | `Next.js` • `TypeScript` • `Prisma` • `BullMQ` |
| **RAG & Vector Search** | Non-blocking PDF ingestion queues, 512-char overlapping chunks, 768-dim cosine vectors, page-level citations | `LangChain.js` • `Qdrant` • `pgvector` • `Docker` |
| **Applied ML & FastAPI Apps** | Hybrid recommenders, tabular churn and valuation pipelines, TF-IDF NLP classifiers, CNN image models | `Python` • `FastAPI` • `Scikit-learn` • `TensorFlow` |

---

## 💼 Experience

### Software Development Intern — **Neurosoftic Software Solution**
*Aug 2026 – Nov 2026 · Dhaka, Bangladesh*

- Contributed NestJS/Sequelize REST APIs and Next.js dashboard features across **5 core modules** of [**RealBiz Pro**](https://pro.realbizerp.online/) (*Super Admin SaaS, Credit Realization, Inventory, LAMS, and CRM*) used by client-facing teams.
- Implemented PostgreSQL schema updates, role and permission workflows, and fixes for client-reported production issues alongside senior engineers.
- Documented backend APIs in **Swagger (OpenAPI)** and wrote or expanded **35+ unit and end-to-end tests** across core ERP workflows.

---

## 🚀 Featured Projects

### 🛒 1. Canton Xpress — Cross-Border Dropshipping & Fulfillment Platform

> Multi-supplier cross-border e-commerce architecture with dynamic CNY-to-BDT pricing and concurrency-safe payments

<p>
  <a href="https://www.cantonxpress.com/"><img src="https://img.shields.io/badge/Live%20App-cantonxpress.com-1D4ED8?style=for-the-badge" alt="Canton Xpress Live" /></a>
</p>

- **Multi-Supplier Checkout & Settlement:** Splits carts by seller, enforces minimum order quantities (MOQs), and reconciles CNY-to-BDT totals across 2-stage advance, warehouse weighing, and cash-on-delivery (COD) payments.
- **Concurrency & Financial Safety:** Mitigated duplicate-payment and oversell risks under parallel checkouts and webhook retries with PostgreSQL `SELECT FOR UPDATE` row locks, advisory locks, and idempotency keys.
- **Workers, Search & Security:** Automated supplier sync and title translation with **BullMQ** workers; added `pgvector` semantic search, **AES-256-GCM** PII encryption, Admin **TOTP 2FA**, Vitest/Playwright suites, and GitHub Actions security audit workflows.

**Stack:** `Next.js` · `TypeScript` · `Node.js` · `PostgreSQL` · `Prisma` · `Redis` · `BullMQ` · `pgvector` · `Vitest` · `Playwright`

---

### 🏢 2. RealBiz Pro — Multi-Tenant Real Estate & Construction ERP

> Multi-tenant ERP platform supporting SaaS billing, credit realization, multi-warehouse inventory, LAMS, and CRM

<p>
  <a href="https://pro.realbizerp.online/"><img src="https://img.shields.io/badge/Live%20App-pro.realbizerp.online-1D4ED8?style=for-the-badge" alt="RealBiz Pro Live" /></a>
</p>

- **Shared-Hosting Multi-Tenancy:** Implemented request-scoped tenant isolation via `AsyncLocalStorage`, Redis company context switching, JWT revocation, and idempotent **SSLCommerz** billing webhooks.
- **Financial & Stock Automation:** Automated Credit Realization installment schedules, late-penalty waivers, and recovery logs while updating multi-warehouse stock balances inside row-locked transactions.
- **LAMS & CRM Workflows:** Built audited Land Acquisition due-diligence and settlement stages alongside CRM call-center KPI tracking to replace manual spreadsheets.

**Stack:** `Next.js` · `NestJS` · `TypeScript` · `PostgreSQL` · `Sequelize` · `Redis` · `Swagger` · `SSLCommerz` · `Jest`

---

### 📄 3. DocQuery — PDF RAG Document Search & Q&A App

> Asynchronous Retrieval-Augmented Generation pipeline for multi-page PDF indexing and grounded source-cited Q&A

<p>
  <a href="https://pdf-rag-sable.vercel.app/"><img src="https://img.shields.io/badge/Live%20App-Open%20DocQuery-1D4ED8?style=for-the-badge" alt="DocQuery Live" /></a>
  <a href="https://github.com/Sakib669/pdf-rag"><img src="https://img.shields.io/badge/GitHub-Source%20Code-181717?style=for-the-badge&logo=github&logoColor=white" alt="DocQuery GitHub" /></a>
</p>

- **Non-Blocking Ingestion:** Moved PDF parsing and vector indexing into **BullMQ** background workers over **TLS Redis** to prevent HTTP upload timeouts on multi-page documents.
- **Semantic Chunking & Retrieval:** Chunked PDFs into 512-character overlapping segments (`PDFLoader` with graceful `ENOENT` recovery) and indexed **768-dimensional** cosine embeddings in **Qdrant Cloud**.
- **Cited Q&A & Containers:** Added **Clerk**-authenticated RAG chat returning page-level source citations via **LangChain.js**, containerized with **Docker Compose**.

**Stack:** `Next.js` · `TypeScript` · `Express.js` · `LangChain.js` · `Qdrant` · `BullMQ` · `Redis` · `Clerk` · `Docker`

---

### 🤖 4. Applied ML & FastAPI Projects

> Standalone Python and FastAPI machine learning applications paired with Next.js frontends, Docker, and automated tests

| Project | Engineering Highlights | Stack & Repositories |
| :--- | :--- | :--- |
| **Hybrid Movie Recommendation Engine** | Genome-tag `cosine_similarity` + sparse matrix `NearestNeighbors` collaborative filtering (`joblib`), FastAPI `POST /recommend` with Next.js/shadcn UI & Pytest/Vitest tests | `Python` · `FastAPI` · `Scikit-learn` · `Next.js` <br/> [API Repo](https://github.com/Sakib669/movie-recommender-api) · [Client Repo](https://github.com/Sakib669/movie-recommender-client) |
| **Telecom Customer Churn Predictor** | `8,080` customer records, Scikit-learn `ColumnTransformer` + `RandomForestClassifier`, containerized FastAPI (`POST /predict`, `/health`, Swagger) with Docker & Pytest | `Python` · `FastAPI` · `Pandas` · `Docker` <br/> [GitHub Repo](https://github.com/Sakib669/customer-churn-predict) |
| **Real-Time SMS Spam NLP Classifier** | `5,574` labeled SMS messages, TF-IDF vectorization + Logistic Regression returning label & confidence scores via FastAPI (`POST /predict`, `/health`) + Next.js client | `Python` · `FastAPI` · `Scikit-learn` · `Next.js` <br/> [API Repo](https://github.com/Sakib669/spam-detection-predict) · [Client Repo](https://github.com/Sakib669/spam-detection-predict--client) |
| **House Price Valuation & Image CNN** | Random Forest regressor (`5,000` rows, `13` structural features) with Next.js UI + TensorFlow/Keras `Sequential` CNN (`Conv2D 32/64/128`, `BatchNormalization`, `Dropout`) on `256x256` RGB images | `Python` · `TensorFlow` · `Keras` · `FastAPI` <br/> [API Repo](https://github.com/Sakib669/house-price-predict-ml) · [Client Repo](https://github.com/Sakib669/house-price-predict-ml-client) |

---

## 🛠️ Tech Stack

#### Full-Stack & Backend
<p align="left">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" alt="Next.js" />
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React" />
  <img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/NestJS-E0234E?style=for-the-badge&logo=nestjs&logoColor=white" alt="NestJS" />
  <img src="https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express&logoColor=white" alt="Express.js" />
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/Pydantic-E92063?style=for-the-badge&logo=pydantic&logoColor=white" alt="Pydantic" />
</p>

#### Databases, Queues & UI
<p align="left">
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/Prisma-2D3748?style=for-the-badge&logo=prisma&logoColor=white" alt="Prisma" />
  <img src="https://img.shields.io/badge/Sequelize-52B0E7?style=for-the-badge&logo=sequelize&logoColor=white" alt="Sequelize" />
  <img src="https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white" alt="Redis" />
  <img src="https://img.shields.io/badge/BullMQ-FF6B00?style=for-the-badge" alt="BullMQ" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/TanStack_Query-FF4154?style=for-the-badge&logo=reactquery&logoColor=white" alt="TanStack Query" />
  <img src="https://img.shields.io/badge/shadcn%2Fui-000000?style=for-the-badge" alt="shadcn/ui" />
  <img src="https://img.shields.io/badge/Swagger-85EA2D?style=for-the-badge&logo=swagger&logoColor=black" alt="Swagger" />
</p>

#### Applied AI, RAG & ML
<p align="left">
  <img src="https://img.shields.io/badge/LangChain.js-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white" alt="LangChain.js" />
  <img src="https://img.shields.io/badge/Qdrant-DC2626?style=for-the-badge" alt="Qdrant" />
  <img src="https://img.shields.io/badge/pgvector-336791?style=for-the-badge&logo=postgresql&logoColor=white" alt="pgvector" />
  <img src="https://img.shields.io/badge/Scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white" alt="Scikit-learn" />
  <img src="https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white" alt="TensorFlow" />
  <img src="https://img.shields.io/badge/Keras-D00000?style=for-the-badge&logo=keras&logoColor=white" alt="Keras" />
  <img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" alt="Pandas" />
  <img src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white" alt="NumPy" />
</p>

#### Testing, Auth & Infrastructure
<p align="left">
  <img src="https://img.shields.io/badge/Jest-C21325?style=for-the-badge&logo=jest&logoColor=white" alt="Jest" />
  <img src="https://img.shields.io/badge/Vitest-6E9F18?style=for-the-badge&logo=vitest&logoColor=white" alt="Vitest" />
  <img src="https://img.shields.io/badge/Playwright-2EAD33?style=for-the-badge" alt="Playwright" />
  <img src="https://img.shields.io/badge/Pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white" alt="Pytest" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker" />
  <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" alt="GitHub Actions" />
  <img src="https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white" alt="Nginx" />
  <img src="https://img.shields.io/badge/PM2-2B037A?style=for-the-badge&logo=pm2&logoColor=white" alt="PM2" />
  <img src="https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white" alt="JWT" />
  <img src="https://img.shields.io/badge/Clerk-6C47FF?style=for-the-badge&logo=clerk&logoColor=white" alt="Clerk" />
</p>

---

## 📫 Let's Connect

<div align="center">

<p>
  <a href="mailto:shafiqul.dev@gmail.com"><img src="https://img.shields.io/badge/Email-shafiqul.dev%40gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
  <a href="https://www.linkedin.com/in/sakib669/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://portfolio-sakib-gamma.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-Visit-0F172A?style=for-the-badge" alt="Portfolio" /></a>
  <a href="https://drive.google.com/file/d/1VHvcwblJAOubs0D6-eizrS63IMY73gXe/view?usp=sharing"><img src="https://img.shields.io/badge/Resume-PDF-1D4ED8?style=for-the-badge&logo=googledrive&logoColor=white" alt="Resume" /></a>
  <a href="https://wa.me/8801941623138"><img src="https://img.shields.io/badge/WhatsApp-%2B880_194_162_3138-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp" /></a>
</p>

<p><sub>© 2026 Shafiqul Islam Sakib · Dhaka, Bangladesh</sub></p>

</div>
