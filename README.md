# UNIGRAPH — Academic Knowledge Graph Chatbot

<div align="center">

[![Live Demo](https://img.shields.io/badge/Live_Demo-Render-46E3B7?style=for-the-badge&logo=render&logoColor=white)](https://unigraph-cloud.onrender.com)
[![Knowledge Graph](https://img.shields.io/badge/Database-Neo4j_AuraDB-008CC1?style=for-the-badge&logo=neo4j&logoColor=white)](https://neo4j.com/cloud/platform/aura-graph-database/)
[![LLM](https://img.shields.io/badge/LLM-Groq_Llama_3-F55036?style=for-the-badge&logo=groq&logoColor=white)](https://groq.com)
[![Backend](https://img.shields.io/badge/Backend-Flask_Python-000000?style=for-the-badge&logo=flask&logoColor=white)](https://flask.palletsprojects.com)
[![Docker](https://img.shields.io/badge/Cluster-Docker_Neo4j-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com)
[![License](https://img.shields.io/badge/License-Educational-blue.svg?style=for-the-badge)](LICENSE)

> **UNIGRAPH** (*University Knowledge Graph*) is a production-ready, AI-powered academic assistant that combines a **Neo4j Knowledge Graph** with a **Large Language Model (Groq / Llama 3)** to deliver precise, hallucination-free answers to students of the Faculty of Science at the University of Yaoundé I. Built on the **GraphRAG** paradigm, it replaces probabilistic LLM guessing with deterministic, graph-traversal-based fact retrieval.

[Live Demo](https://unigraph-cloud.onrender.com) · [Report (PDF)](./docs/RAPPORT.pdf) · [Presentation (PDF)](./docs/PRESENTATION.pdf) · [Architecture](#architecture)

</div>

---

## Executive Summary

Traditional LLM-based chatbots suffer from three critical limitations in institutional contexts: **hallucinations** (fabricated facts), **absent domain context** (GPT-4 has no knowledge of your internal data), and **knowledge staleness** (frozen training data). UNIGRAPH resolves all three by coupling a structured academic **Knowledge Graph** with an LLM that only serves as a language engine, never as a source of truth.

### Key Highlights
- **GraphRAG Pipeline:** 5-stage deterministic pipeline — intent detection → entity extraction → Cypher query generation → Neo4j retrieval → natural language formulation.
- **Distributed Architecture:** Local 3-node Neo4j cluster (Docker) demonstrating high availability via the **Raft consensus protocol**.
- **Production Deployment:** Online instance backed by **Neo4j AuraDB** (cloud) and hosted on **Render** (API) + **Vercel** (frontend).
- **Real Institutional Data:** 28 real professors, 100 Master 1 students, 4 specializations, full course catalog of the Department of Computer Science, University of Yaoundé I.
- **Secure Admin Panel:** JWT-authenticated administration interface for full CRUD operations on the knowledge graph, accessible from any browser.

---

## Architecture

### System Overview

UNIGRAPH is organized into **four decoupled layers**, ensuring modularity, independent scalability, and clear separation of concerns.

```
┌─────────────────────────────────────────────────────────────┐
│                    PRESENTATION LAYER                        │
│         HTML5 / CSS3 / JavaScript + Bootstrap               │
│    Chat Interface  ·  Admin Dashboard  ·  Graph Viewer      │
└──────────────────────────┬──────────────────────────────────┘
                           │ HTTPS / REST API
┌──────────────────────────▼──────────────────────────────────┐
│                  APPLICATION LAYER (Backend)                 │
│              Flask (Python) — hosted on Render               │
│  ┌─────────────┐  ┌──────────────┐  ┌────────────────────┐  │
│  │  Auth JWT   │  │  REST CRUD   │  │   Rate Limiting    │  │
│  │  + OAuth2   │  │   Routes     │  │   & Monitoring     │  │
│  └─────────────┘  └──────────────┘  └────────────────────┘  │
│  ┌─────────────────────────────────────────────────────────┐ │
│  │            GraphRAG Engine (Core)                       │ │
│  │  1.Intent → 2.Entities → 3.Cypher → 4.Neo4j → 5.LLM   │ │
│  └─────────────────────────────────────────────────────────┘ │
└──────────┬───────────────────────────────────┬───────────────┘
           │ Cypher                             │ Groq API
┌──────────▼────────────┐          ┌───────────▼───────────────┐
│   KNOWLEDGE LAYER     │          │      AI / LLM SERVICE      │
│  Neo4j AuraDB (prod)  │          │   Groq Cloud — Llama 3     │
│  Neo4j Cluster        │          │  · Entity extraction       │
│  (Docker, local demo) │          │  · Response formulation    │
└───────────────────────┘          └───────────────────────────┘
```
### System Architecture Diagram

![UNIGRAPH System Architecture](docs/architecture_systeme.png)

*Full system architecture: Presentation Layer → Application Layer (Flask + GraphRAG Engine) → Knowledge Layer (Neo4j) + AI Service (Groq / Llama 3)*
### Knowledge Graph Schema

The Neo4j graph models the complete academic ecosystem of the Department of Computer Science:

```
(Enseignant)-[:DIRIGE]→(Departement)-[:CONTIENT]→(Filiere)
(Filiere)-[:A_NIVEAU]→(Niveau)-[:INCLUT_TYPE]→(TypeCours)
(TypeCours)-[:CONTIENT_UE]→(UE)←[:ENSEIGNE]-(Enseignant)
(TypeCours)-[:REGROUPE]→(Specialite)-[:CONTIENT_UE]→(UE)
(Etudiant)-[:INSCRIT_DANS]→(Filiere)
(Etudiant)-[:EST_EN]→(Niveau)
(Etudiant)-[:EST_DELEGUE {groupe}]→(Niveau|Specialite)
(Secretaire)-[:RATTACHEE_A]→(Departement)
```

| Node Label    | Key Properties                                        | Description                              |
| :------------ | :---------------------------------------------------- | :--------------------------------------- |
| `Departement` | `nom`, `code`, `description`                          | Academic department (e.g., Informatique) |
| `Filiere`     | `nom`, `code`                                         | Study program (e.g., ICT4D)              |
| `Niveau`      | `rang` (1–5), `label` (L1–M2), `filiere`              | Year of study, auto-created per program  |
| `TypeCours`   | `type` (fondamental\|optionnel\|specialite)           | Course category per level                |
| `Specialite`  | `code`, `nom`                                         | Specialization track (SD, GL, SR, SE)    |
| `UE`          | `code`, `intitule`, `credits`, `semestre`, `type`     | Teaching unit (course)                   |
| `Enseignant`  | `nom`, `prenom`, `titre`, `grade`, `email`, `photo_url` | Professor (28 real entries)            |
| `Etudiant`    | `matricule`, `nom`, `prenom`, `sexe`, `date_naissance` | Student (100 real M1 entries)           |
| `Secretaire`  | `nom`, `prenom`, `email`                              | Department secretary                     |


### Knowledge Graph Schema Diagram

![UNIGRAPH Knowledge Graph Schema](docs/architecture_bd.png)

*Complete Neo4j graph schema: 9 node types and all typed relationships modeling the academic ecosystem of the Department of Computer Science, University of Yaoundé I.*
### GraphRAG Pipeline

Every student query flows through a deterministic 5-stage pipeline:

```
Student Question (natural language)
         │
         ▼  Stage 1 — Intent Detection
    Semantic analysis of the question intent
         │
         ▼  Stage 2 — Entity Extraction  [Groq / Llama 3]
    Extracts named entities → { dept, cours, enseignant, ... }
         │
         ▼  Stage 3 — Cypher Generation  [Groq / Llama 3]
    Translates intent + entities into a Cypher query
         │
         ▼  Stage 4 — Graph Retrieval    [Neo4j]
    Executes the Cypher query → returns structured facts
         │
         ▼  Stage 5 — Response Formulation  [Groq / Llama 3]
    Turns raw facts into a natural, fluent French answer
         │
         ▼
   Certified Answer (hallucination-free, source-traceable)
```

**Example interaction:**

> **User:** "Qui enseigne le cours INF4038 ?"
>
> **Cypher generated:**
> ```cypher
> MATCH (e:Enseignant)-[:ENSEIGNE]->(u:UE)
> WHERE u.code = 'INF4038'
> RETURN e.titre, e.nom, e.prenom, e.grade
> ```
>
> **Answer:** *"Le cours INF4038 est enseigné par le Dr. Hyppolite TAPAMO, Chargé de Cours."*

### Distributed Architecture (Local Demo)

To demonstrate distributed database principles, a local **3-node Neo4j cluster** is deployed via Docker Compose, implementing the **Raft consensus protocol**:

| Node     | Role              | Port | Responsibilities            |
| :------- | :---------------- | :--- | :-------------------------- |
| `node-1` | **Leader**        | 7687 | Read + Write operations      |
| `node-2` | **Replica**       | 7688 | Read-only, failover candidate |
| `node-3` | **Replica**       | 7689 | Read-only, failover candidate |

**High Availability scenario:** If `node-1` (Leader) crashes, the Raft protocol triggers an automatic election (~10 seconds). `node-2` or `node-3` becomes the new Leader, and the chatbot service resumes with no data loss — the full Knowledge Graph is replicated across all three nodes.

> **Note on production vs. demo:** The live deployment at [unigraph-cloud.onrender.com](https://unigraph-cloud.onrender.com) uses **Neo4j AuraDB Free** (single cloud instance) due to the cost of enterprise clustering. The 3-node Docker cluster is used locally to demonstrate distributed systems concepts (CAP theorem, Raft replication, high availability) as part of the INF4038 coursework.

---

## Tech Stack

| Layer         | Technology                          | Purpose                                  |
| :------------ | :---------------------------------- | :--------------------------------------- |
| Frontend      | HTML5, CSS3, JavaScript, Bootstrap  | Chat UI, admin dashboard, graph viewer   |
| Backend       | Flask (Python 3.10+)                | REST API, GraphRAG orchestration, auth   |
| LLM           | Groq API — Llama 3.3 70B Versatile  | Entity extraction, response formulation  |
| Database      | Neo4j AuraDB (prod) / Docker (demo) | Knowledge graph storage and queries      |
| Auth          | JWT (JSON Web Tokens) + OAuth2      | Secure admin access, Google login        |
| Deployment    | Render (API), Vercel (optional FE)  | Cloud hosting, CI/CD via GitHub          |
| DevOps        | Docker, Docker Compose, GitHub      | Cluster management, versioning           |

---

## Features

### For Students (Public)
- 💬 **AI Chatbot** — Ask any question about courses, professors, departments, or study programs in natural French.
- 🔗 **Graph Visualization** — Interactive view of the entire knowledge graph; click any node to explore its direct neighbors.
- 📊 **System Statistics** — Real-time node and relationship counts across all graph entities.

### For Administrators (Protected)
- 🔐 **Secure Login** — JWT-authenticated access via email/password or Google OAuth2.
- ✏️ **Full CRUD** — Add, edit, or remove professors, courses (UE), students, departments, specializations, and secretaries directly from the browser.
- 📈 **Admin Dashboard** — Query logs, system health, Neo4j cluster status.
- 🧹 **Data Management** — One-click database reset or seed with demonstration data.

---

## Comparative Analysis

| Criterion            | Classic LLM Chatbot               | UNIGRAPH (GraphRAG)                  |
| :------------------- | :-------------------------------- | :----------------------------------- |
| **Data Source**      | Frozen training weights (static)  | Live Knowledge Graph (dynamic)       |
| **Hallucination**    | High risk — facts invented        | Near-zero — grounded in graph facts  |
| **Explainability**   | Black box                         | Full — every answer traces a Cypher path |
| **Reliability**      | Probabilistic                     | Deterministic                        |
| **Knowledge Update** | Requires expensive retraining     | Instant — edit the graph via admin   |
| **Domain Fit**       | Generic                           | Purpose-built for UY1 academic data  |

---

## Local Setup

### Prerequisites

- Python 3.10+
- Docker & Docker Compose (for distributed cluster demo)
- A free [Groq API key](https://console.groq.com)
- A free [Neo4j AuraDB](https://neo4j.com/cloud/platform/aura-graph-database/) instance (for production mode) **or** Docker (for local cluster mode)

### Installation

**1. Clone the repository**
```bash
git clone https://github.com/sylvanodjatche/GraphRAG.git
cd GraphRAG
```

**2. Create and activate a virtual environment**
```bash
python3 -m venv venv
source venv/bin/activate        # Linux / macOS
# venv\Scripts\activate         # Windows
```

**3. Install Python dependencies**
```bash
pip install --upgrade pip
pip install -r requirements.txt
```

**4. Configure environment variables**

Create a `.env` file at the project root. Use the template below and replace placeholders with your actual credentials:

```env
# ── Groq API (free at https://console.groq.com) ──────────────
GROQ_API_KEY=your_groq_api_key_here

# ── Neo4j Connection ──────────────────────────────────────────
# For local Docker cluster:
NEO4J_URI=bolt://localhost:7687
# For Neo4j AuraDB (production):
# NEO4J_URI=neo4j+s://xxxxxxxx.databases.neo4j.io
NEO4J_USERNAME=neo4j
NEO4J_PASSWORD=password123

# ── Admin Credentials ─────────────────────────────────────────
ADMIN_EMAIL=your@email.com
ADMIN_PASSWORD=your_secure_password

# ── Additional Admins (comma-separated) ───────────────────────
ADMIN_EMAILS=colleague1@example.com,colleague2@example.com
ADMIN_COMMON_PASSWORD=shared_password

# ── Google OAuth2 (optional) ──────────────────────────────────
GOOGLE_CLIENT_ID=your_google_client_id
GOOGLE_CLIENT_SECRET=your_google_client_secret
GOOGLE_REDIRECT_URI=http://127.0.0.1:5000/auth/google/callback

# ── Flask Security ────────────────────────────────────────────
FLASK_SECRET_KEY=a_long_random_secret_key
JWT_SECRET_KEY=another_long_random_key
FLASK_ENV=development
```

> **Google OAuth2 setup:** Create a project in the [Google Cloud Console](https://console.cloud.google.com), enable the OAuth 2.0 API, and add `http://127.0.0.1:5000/auth/google/callback` as an authorized redirect URI.

**5. Start Neo4j**

*Option A — Local Docker cluster (distributed demo):*
```bash
docker-compose up -d
# Launches 3 Neo4j nodes: Leader (7687), Replica (7688), Replica (7689)
```

*Option B — Single Docker instance (quick start):*
```bash
docker run --name neo4j \
  -p 7687:7687 -p 7474:7474 \
  -e NEO4J_AUTH=neo4j/password123 \
  -d neo4j:latest
```

**6. Initialize the database**
```bash
python ingest_data.py            # Creates departments, programs, courses, professors
python add_m1_students.py        # Adds 100 real M1 students
python add_specialite_relation.py # Links each student to their specialization
```

**7. Run the application**
```bash
python app.py
```

Open your browser at **http://127.0.0.1:5000**

---

## Deployment

The application is deployed using a **serverless / free-tier cloud stack** with zero infrastructure cost:

| Component       | Service           | URL / Notes                                      |
| :-------------- | :---------------- | :----------------------------------------------- |
| Backend API     | Render (free)     | `https://unigraph-cloud.onrender.com`            |
| Knowledge Graph | Neo4j AuraDB Free | Single cloud instance (300K nodes / 400K rels)   |
| LLM             | Groq API (free)   | 14,400 requests/day on free tier                 |
| CI/CD           | GitHub → Render   | Auto-deploy on every push to `main`              |

---

## Troubleshooting

| Issue | Solution |
| :---- | :------- |
| `ModuleNotFoundError` | Activate the virtual environment: `source venv/bin/activate` |
| Cannot connect to Neo4j | Verify Neo4j is running (`docker ps`). Check credentials in `.env`. |
| `RateLimitError` from Groq | Free tier quota reached (100K tokens/day). Wait for reset or use a different API key. |
| Chat does not respond | Open browser DevTools (F12) and check the Console tab for errors. |
| Professor photos not showing | Run `MATCH (e:Enseignant) RETURN e.nom, e.photo_url` in Neo4j Browser to verify URLs. |
| Admin panel not accessible | Ensure you are logged in. Check that `ADMIN_EMAIL` matches exactly (case-insensitive). |

---

## Academic Context

This project was developed as the **Practical Work (TP)** component for the course **INF4038 — Distributed Database Systems**, part of the **Master 1 in Data Science & Artificial Intelligence** program at the University of Yaoundé I, Department of Computer Science (Academic Year 2025–2026).

It received the **highest group score** in the cohort, recognized for being the only group to deploy a fully functional, live application accessible via a public URL during the defense.

**Authors (Group 13):**

| Name | Matricule | Contribution |
| :--- | :-------- | :----------- |
| Sylvano DJATCHE NKAMGANG | 22W2163 | Lead Engineer — Backend, GraphRAG Engine, Database Design, Deployment |
| Léa Justine DASSI MANDJO | 22W2164 | Frontend, Report Writing |
| Anita Belviane DONGMO TCHOUMENE | 22W2184 | Data Collection, Report Writing |
| Steve Anderson KEMAJOU KOUAGO | 21T2640 | Testing, Presentation |
| Aurélie Graciane MAHACHU FONGANG | 22T2924 | Data Ingestion, Documentation |

**Supervisor:** Dr. TAPAMO Hyppolite, Department of Computer Science, University of Yaoundé I.

---

## Related Projects

> Looking for more of my work? Check out my other academic project:

[![GENEo](https://img.shields.io/badge/GENEo-Protein_Function_Prediction_(ESM--2_+_GCN)-009688?style=for-the-badge&logo=pytorch&logoColor=white)](https://github.com/sylvanodjatche/geneo-front)

**GENEo** — End-to-end deep learning platform for automated protein function prediction (CAFA 6 challenge). Built with ESM-2 Transformers + Graph Convolutional Networks. Achieves F_max = 0.4146, +38% over MLP baseline.

---

## License

This project is distributed for **educational purposes only**. All institutional data (Dr Tapamo Hypolite, student information) has been used with the authorization of the Department of Computer Science of the University of Yaoundé I.

---

<div align="center">

**UNIGRAPH** — *Where Knowledge Graphs meet Conversational AI*

Made with ❤️ at the University of Yaoundé I · Faculty of Science · Department of Computer Science

</div>
