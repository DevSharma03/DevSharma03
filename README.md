<div align="center">

# Devashish Sharma

### AI + Security Engineer · I build ML systems that detect attacks and platforms that automate security work

<a href="https://www.linkedin.com/in/devsharma09/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/></a>
<a href="mailto:work.devashishsharma09@gmail.com"><img src="https://img.shields.io/badge/Email-Contact-EA4335?style=for-the-badge&logo=gmail&logoColor=white"/></a>
<img src="https://img.shields.io/badge/Based_in-India-1f6feb?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Open_to-AI%2FML_%26_Security_Engineering_roles-2ea44f?style=for-the-badge"/>

</div>

---

## ⚡ At a glance

| | |
|---|---|
| **Now** | Forward Deployed Engineer, leading architecture and core development of an in-house security testing platform that replaces commercial VAPT, network and infrastructure assessment tools |
| **Before** | Data Science Intern at Quick Heal (cybersecurity ML on terabyte-scale telemetry), AI Intern, Full-Stack Developer Intern |
| **Focus** | Agentic LLM systems · ML for threat detection · Security automation · Production backends |
| **Recognition** | 📄 Published research (ICSICE 2026) · 🏆 Best Final Year Project Award · 🥇 1st Rank, inter-university hackathon |
| **Certified** | IBM Generative AI Professional · OpenEDG Python Professional |

---

## 🛡️ What I do

**Security platform engineering**
- Architect a modular security-testing platform: an adapter interface and orchestrator (workflow registry, scheduler, workers, retries) so new modules plug in without core changes
- Every request passes a FastAPI gateway with JWT, RBAC and audit logging
- Rebuilt a web-app VAPT automation module (OWASP testing, Burp Suite, Playwright) from a monolith into a client-server architecture
- Built a firewall configuration audit engine for Palo Alto, FortiGate and SonicWall: pulls policy over REST, checks it against CIS or client baselines, and stores every PASS/FAIL/REVIEW verdict with raw config evidence
- Building a vulnerability management module that deduplicates Tenable, Qualys and Nipper findings, maps assets to CMDB owners, ranks fixes by business risk, and automates SLAs and Jira tickets

**Machine learning for security** (Quick Heal)
- Hybrid **GNN autoencoder + BiLSTM** on 14-day event windows to detect lateral movement: **40% fewer false positives**
- Re-architected a multi-agent LLM Security Intelligence Assistant around shared-memory orchestration (Claude Haiku on AWS Bedrock, Lambda modules): **25% lower latency**
- Delivered **4 production detection systems** with end-to-end ML pipelines, CI/CD and AWS deployment on terabyte-scale telemetry

**Applied AI**
- XGBoost risk classifier with **93% recall** on the at-risk class, served through FastAPI
- RAG assistant over business Excel data (structured retrieval, Groq-hosted LLMs), containerized with Docker and run locally to cut hosting cost

---

## 🧰 Stack

<p>
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/>
<img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white"/>
<img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB"/>
<img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white"/>
<img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white"/>
<img src="https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white"/>
<img src="https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square"/>
<img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square"/>
<img src="https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonaws&logoColor=white"/>
<img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white"/>
<img src="https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white"/>
<img src="https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white"/>
<img src="https://img.shields.io/badge/Burp_Suite-FF6633?style=flat-square"/>
</p>

| Area | Tools |
|---|---|
| **GenAI & Agents** | LLMs, RAG, multi-agent orchestration, tool calling, MCP, LangChain, LangGraph, LoRA/QLoRA fine-tuning, LLM evaluation, Pinecone, ChromaDB |
| **ML / DL** | scikit-learn, XGBoost, LightGBM, PyTorch, TensorFlow, GNNs, BiLSTM, feature engineering |
| **Backend & Frontend** | FastAPI, Express.js, REST, JWT/RBAC, React |
| **Cloud & DevOps** | AWS (Lambda, Bedrock, SageMaker), Docker, GitHub Actions, CI/CD |
| **Security** | OWASP Top 10, VAPT, Burp Suite, vulnerability management, CIS benchmarking |

---

## 🚀 Featured projects

### 🧭 [LifeSync](https://github.com/DevSharma03/LifeSync) · AI life-balance platform · *published research*
5-layer microservice platform (React → Express/JWT API → FastAPI ML service → FastAPI LLM agent service → MongoDB) that merges health, finance, productivity and wellness into one Life Score.
- Cold-start pipeline: 15 onboarding inputs → 41 behavioral features (PCA + Gaussian Mixture clustering)
- Cascade of 5 LightGBM regressors, **R² 0.98** on a held-out test set
- Multi-agent counselor (LangChain, Llama 3.3 70B on Groq) with a worker-orchestrator design, shared memory and live profile injection
- 📄 Presented at **ICSICE 2026** · 🏆 **Best Final Year Project Award**

### 🕸️ [Stealth Lateral Movement Detection](https://github.com/DevSharma03/Stealth_Lateral_Movement_Detection) · GNN research
Graph-based modeling of enterprise networks to catch stealthy lateral movement, with a FastAPI + Docker inference service.

### 🌐 [Network Traffic Detection](https://github.com/DevSharma03/Network-Traffic-Detection-Model) · Anomaly detection
Isolation Forest detector with a FastAPI inference service and a real-time Leaflet threat-map dashboard.

### 📝 [ApplyXpert](https://github.com/DevSharma03/ApplyXpert) · NLP resume analyzer
TF-IDF and semantic matching between resumes and job descriptions, with real-time feedback in a React UI.

### 💳 [Credit Score Prediction](https://github.com/DevSharma03/Credit_Score_Prediction_Model) · ML microservice
LightGBM credit-risk classifier served through a Dockerized FastAPI service with a React dashboard.

---

## 📊 GitHub stats

<p align="center">
<img height="160" src="https://github-readme-stats.vercel.app/api?username=DevSharma03&show_icons=true&theme=tokyonight&hide_border=true&count_private=true"/>
<img height="160" src="https://github-readme-stats.vercel.app/api/top-langs/?username=DevSharma03&layout=compact&theme=tokyonight&hide_border=true"/>
</p>

<p align="center">
<img src="https://streak-stats.demolab.com?user=DevSharma03&theme=tokyonight&hide_border=true"/>
</p>

---

## 🎯 Currently exploring
Agentic security automation · LLM tool-calling over security data · MCP servers for security tooling · Scalable model serving

<div align="center">

**Open to AI/ML and security engineering roles. Email me or message me on LinkedIn.**

</div>
