<div align="center">

# Hi, I'm Shafiqul Islam Sakib 👋

### Full-Stack Developer • Backend, SaaS & Applied AI

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=21&duration=3200&pause=1000&color=3B82F6&center=true&vCenter=true&width=680&lines=Full-Stack+Developer+%7C+Backend%2C+SaaS+%26+Applied+AI;Multi-Tenant+SaaS+%26+Concurrency-Safe+PostgreSQL;Next.js+%7C+TypeScript+%7C+NestJS+%7C+Python+%7C+FastAPI;RAG+Pipelines+%7C+Qdrant+%7C+BullMQ+%7C+Docker)](https://git.io/typing-svg)

<br/>

[![Open to Work](https://img.shields.io/badge/Status-Open%20to%20Opportunities-2EA44F?style=for-the-badge&logo=statuspage&logoColor=white)](https://www.linkedin.com/in/sakib669/)
[![Portfolio](https://img.shields.io/badge/Portfolio-Visit%20Site-0F172A?style=for-the-badge&logo=googlechrome&logoColor=white)](https://portfolio-sakib-gamma.vercel.app/)
[![Resume](https://img.shields.io/badge/Resume-View%20PDF-1D4ED8?style=for-the-badge&logo=googledrive&logoColor=white)](https://drive.google.com/file/d/1VHvcwblJAOubs0D6-eizrS63IMY73gXe/view?usp=sharing)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Sakib669-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/sakib669/)
[![Email](https://img.shields.io/badge/Email-shafiqul.dev@gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:shafiqul.dev@gmail.com)

<br/>

```text
📍 Dhaka, Bangladesh (UTC+6)  •  🎓 B.Sc. in EEE, Faridpur Engineering College (DU Tech.)  •  🌍 Open to Remote & Onsite Roles
```

</div>

---

## 👨‍💻 About Me

Full-stack developer with internship experience building **multi-tenant SaaS backends**, **cross-border e-commerce checkout systems**, **Retrieval-Augmented Generation (RAG) apps**, and **FastAPI machine learning services**. I focus on reliable data integrity, clean API boundaries, background worker architecture, and automated testing.

| Focus Area | What I Build | Core Stack |
| :--- | :--- | :--- |
| **Multi-Tenant SaaS & ERP** | Request-scoped tenant isolation (`AsyncLocalStorage`), Redis context switching, RBAC, idempotent payment webhooks | `NestJS` • `Sequelize` • `PostgreSQL` • `Redis` |
| **Concurrency & Checkout** | Multi-supplier cart splitting, MOQ enforcement, `SELECT FOR UPDATE` row locks, advisory locks, idempotency keys | `Next.js` • `TypeScript` • `Prisma` • `BullMQ` |
| **RAG & Vector Search** | Non-blocking PDF ingestion queues, 512-char overlapping chunking, 768-dim cosine vector search, page-level citations | `LangChain.js` • `Qdrant` • `pgvector` • `Docker` |
| **Applied ML Microservices** | Hybrid recommenders, tabular churn/pricing pipelines, TF-IDF NLP classifiers, CNN models served via validated REST APIs | `Python` • `FastAPI` • `Scikit-learn` • `TensorFlow` |

---

## 💼 Experience

### Software Development Intern — **Neurosoftic Software Solution**
`Aug 2026 – Nov 2026` · `Dhaka, Bangladesh`

- Contributed NestJS/Sequelize REST APIs and Next.js dashboard features across **5 core modules** of [**RealBiz Pro**](https://pro.realbizerp.online/) (*Super Admin SaaS, Credit Realization, Inventory Management, Land Acquisition (LAMS), and CRM*) used by client-facing teams.
- Implemented PostgreSQL schema updates, role and permission workflows, and fixes for client-reported production issues alongside senior engineers.
- Documented backend APIs in **Swagger (OpenAPI)** and wrote or expanded **35+ unit and end-to-end tests** across core ERP workflows.

---

## 🚀 Featured Projects

### 🛒 1. Canton Xpress — Cross-Border Dropshipping & Fulfillment Platform
[![Live Demo](https://img.shields.io/badge/Live_App-cantonxpress.com-1D4ED8?style=for-the-badge&logo=googlechrome&logoColor=white)](https://www.cantonxpress.com/)
![Stack](https://img.shields.io/badge/Next.js_%7C_TypeScript_%7C_PostgreSQL_%7C_Prisma_%7C_BullMQ-0F172A?style=for-the-badge)

- **Multi-Supplier Checkout & Settlement:** Splits carts by seller, enforces minimum order quantities (MOQs), and reconciles CNY-to-BDT totals across 2-stage advance, warehouse weighing, and cash-on-delivery (COD) payments.
- **Concurrency & Financial Safety:** Mitigated duplicate-payment and oversell risks under parallel checkouts and webhook retries with PostgreSQL `SELECT FOR UPDATE` row locks, advisory locks, and idempotency keys.
- **Workers, Search & Security:** Automated supplier sync and title translation using **BullMQ** workers; added `pgvector` semantic search, **AES-256-GCM** PII encryption, Admin **TOTP 2FA**, Vitest/Playwright suites, and GitHub Actions security audit workflows.

---

### 🏢 2. RealBiz Pro — Multi-Tenant Real Estate & Construction ERP
[![Live Demo](https://img.shields.io/badge/Live_App-pro.realbizerp.online-1D4ED8?style=for-the-badge&logo=googlechrome&logoColor=white)](https://pro.realbizerp.online/)
![Stack](https://img.shields.io/badge/NestJS_%7C_Next.js_%7C_PostgreSQL_%7C_Sequelize_%7C_Redis-0F172A?style=for-the-badge)

- **Shared-Hosting Multi-Tenancy:** Implemented request-scoped tenant isolation via `AsyncLocalStorage`, Redis company context switching, JWT revocation, and idempotent **SSLCommerz** billing webhooks.
- **Financial & Stock Automation:** Automated Credit Realization installment schedules, late-penalty waivers, and recovery logs while updating multi-warehouse stock balances inside row-locked transactions.
- **LAMS & CRM Workflows:** Built audited Land Acquisition due-diligence/settlement stages and CRM call-center KPI dashboards replacing manual spreadsheets.

---

### 📄 3. DocQuery — PDF RAG Document Search & Q&A App
[![Live Demo](https://img.shields.io/badge/Live_App-Open%20DocQuery-1D4ED8?style=for-the-badge&logo=googlechrome&logoColor=white)](https://pdf-rag-sable.vercel.app/)
[![Source Code](https://img.shields.io/badge/GitHub-Source%20Code-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Sakib669/pdf-rag)
![Stack](https://img.shields.io/badge/Next.js_%7C_Express.js_%7C_LangChain.js_%7C_Qdrant_%7C_BullMQ-0F172A?style=for-the-badge)

- **Non-Blocking Ingestion:** Moved PDF parsing and vector indexing into **BullMQ** background workers over **TLS Redis** to prevent HTTP upload timeouts on multi-page documents.
- **Semantic Chunking & Retrieval:** Chunked PDFs into 512-character overlapping segments (`PDFLoader` with graceful `ENOENT` recovery) and indexed **768-dimensional** cosine embeddings in **Qdrant Cloud**.
- **Cited Q&A & Containers:** Added **Clerk**-authenticated RAG chat returning page-level source citations via **LangChain.js**, packaged with **Docker Compose**.

---

### 🤖 4. Applied ML & FastAPI Microservices

| Project | Engineering Highlights | Stack & Repos |
| :--- | :--- | :--- |
| **Hybrid Movie Recommendation Engine** | Content-based genome-tag `cosine_similarity` + sparse matrix `NearestNeighbors` collaborative filtering (`joblib`), FastAPI `POST /recommend` + Next.js/shadcn UI + Pytest/Vitest | `Python` • `FastAPI` • `Scikit-learn` • `Next.js` <br/> [API Repo](https://github.com/Sakib669/movie-recommender-api) · [Client Repo](https://github.com/Sakib669/movie-recommender-client) |
| **Telecom Customer Churn Predictor** | `8,080` records, Scikit-learn `ColumnTransformer` + `RandomForestClassifier`, containerized FastAPI (`POST /predict`, `/health`, Swagger) + Docker + Pytest | `Python` • `FastAPI` • `Pandas` • `Docker` <br/> [GitHub Repo](https://github.com/Sakib669/customer-churn-predict) |
| **Real-Time SMS Spam NLP Classifier** | `5,574` labeled SMS messages, TF-IDF vectorization + Logistic Regression returning predictions & confidence percentages, Pydantic validation + tests | `Python` • `FastAPI` • `Scikit-learn` • `Next.js` <br/> [API Repo](https://github.com/Sakib669/spam-detection-predict) · [Client Repo](https://github.com/Sakib669/spam-detection-predict--client) |
| **House Price Valuation & Image CNN** | Random Forest regressor (`5,000` rows, `13` structural features) with Next.js client + TensorFlow/Keras `Sequential` CNN (`Conv2D 32/64/128`, `BatchNorm`, `Dropout`) on `256x256` RGB images | `Python` • `TensorFlow` • `Keras` • `FastAPI` <br/> [API Repo](https://github.com/Sakib669/house-price-predict-ml) · [Client Repo](https://github.com/Sakib669/house-price-predict-ml-client) |

---

## 🛠️ Tech Stack

<div align="center">

**Full-Stack & Backend**  
![TypeScript](https://
