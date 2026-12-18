# Hi, my name is Gabriel Vieira. Welcome to my profile! 👋

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/gabriel-vieira-de-sousa-330b55249/)
[![Gmail](https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:contato.gabrielvieira21@gmail.com)
[![TryHackMe](https://img.shields.io/badge/TryHackMe-990000?style=for-the-badge&logo=tryhackme&logoColor=white)](https://tryhackme.com/p/legacy.sousa)

* 🎓 Computer Science student at **Universidade Presbiteriana Mackenzie**.
* 🤖 **AI Engineer in progress**: I build products that put LLMs and machine learning to work — from data pipelines and models to the backend, tests and app that ship them.
* 🧪 Currently working in **software quality and test automation** (Playwright + TypeScript), moving into development — so I treat evaluation, testing and reliability as part of every AI feature, not an afterthought.
* 🛡️ My edge: a background in **security and data** (log analysis, anomaly detection, access control) that I bring to AI systems: safe handling of user data, cost and rate limits, and keys that never leave the server.

## 🛠️ Skills & Tools:

![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![TypeScript](https://img.shields.io/badge/typescript-%23007ACC.svg?style=for-the-badge&logo=typescript&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-%23F7931E.svg?style=for-the-badge&logo=scikit-learn&logoColor=white)
![Pandas](https://img.shields.io/badge/pandas-%23150458.svg?style=for-the-badge&logo=pandas&logoColor=white)
![Google Gemini](https://img.shields.io/badge/Google%20Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white)
![React Native](https://img.shields.io/badge/react_native-%2320232a.svg?style=for-the-badge&logo=react&logoColor=%2361DAFB)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=sqlite&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=for-the-badge&logo=playwright&logoColor=white)

* 🤖 **AI & LLM apps (core focus):** LLM integration behind a swappable provider interface, prompt design with context and output limits, local retrieval (BM25/keyword top-k) for grounded answers, per-user quotas, consent and minimal data sent to the model, fake providers for deterministic tests.
* 📊 **Machine Learning & Data:** Python (pandas, NumPy, scikit-learn), anomaly detection (Isolation Forest, robust z-score), feature engineering, ETL, SQL (joins, CTEs, subqueries), dashboards with Streamlit and Plotly.
* ⚙️ **Engineering & Delivery:** TypeScript, React Native (Expo), Postgres/Supabase (RLS, Edge Functions), Docker, Git/GitHub, test automation (Jest, Playwright, Maestro), CI checks before every PR.
* 🛡️ **Security background:** log analysis, intrusion detection, access control, TCP/IP networking, Linux hardening.

## 💼 Featured Projects:

### 🦊 Velito — study planner with an AI assistant (in development, private repo)

Mobile app (Android first) for university students who work during the day and study at night: weekly schedule, exams with countdown and reminders, attendance and grade tracking.

* **Fox, the AI assistant:** explains study notes, generates flashcards and quizzes, and builds a revision plan from the student's free hours and exam date.
* **How it's built:** the model key never ships in the app — a server-side function checks the user's session, applies a monthly request quota and token limits, and calls the LLM through a provider interface that can be swapped (Gemini today, fake provider in tests). Retrieval runs locally on the device to send only the relevant context.
* **Quality:** strict TypeScript, 1,000+ automated tests (Jest + React Native Testing Library), E2E flows with Maestro.

*Stack: TypeScript · React Native (Expo) · Supabase (Postgres, RLS, Edge Functions) · Google Gemini API · Jest*

### 🛡️ [Security Analytics as a Data Product — Anomaly Detection in Access Logs](https://github.com/vieira-security/security-analytics)

End-to-end ML pipeline that turns **raw web access logs into a prioritized queue of suspicious IPs**.

* **Pipeline:** raw Nginx logs (~9k lines) → regex-based ETL → SQLite (fact + dimension modeling) → analytical SQL → feature matrix per IP.
* **Model:** robust z-score (median/MAD) + Isolation Forest, combined into an explainable 0–100 risk score.
* **Results against planted ground truth:** 100% recall, 91.7% precision. Key insight: 93% of failed logins occurred outside business hours.
* **Delivery:** interactive Streamlit dashboard with per-IP drill-down + static reports.

*Stack: Python · pandas · scikit-learn · SQL · Streamlit · Plotly*

### 🌱 Edge AI for Plant Disease Detection (undergraduate thesis)

Research on running plant disease detection models on edge devices, close to where the images are captured.

## 📁 Other Projects and Experience:

* 🧪 **Test Automation Portfolio:** [UI automation with the Page Object Model](https://github.com/vieira-security/automation-exercise-pom) and [API tests with RestAssured, JUnit 5 and Postman](https://github.com/vieira-security/serverest-api-tests).
* 🔍 **Log Analyzer (Python):** analyzes access logs on Linux servers, detecting suspicious patterns and intrusion attempts, with automated reporting.
* 🌐 **Network Port Scanner (Python & Scapy):** SYN scan and banner grabbing for service fingerprinting.
* 🏛️ **IT Infrastructure & Security Intern (CEAGESP):** technical support for 500+ users, troubleshooting, deployments and security policy enforcement.

## 📚 Currently Learning:

* 🤖 **AI Engineering:** LLM application patterns (RAG, tool use, agents), evaluation of LLM outputs, cost and latency trade-offs.
* 📈 **ML fundamentals and MLOps:** model training and validation, serving models behind APIs, monitoring in production.
* 🛡️ **Also completed/ongoing:** Google Cybersecurity Professional Certificate (Coursera), Cisco NetAcad (Networking and Cybersecurity), TryHackMe (Pre-Security completed; SOC Level 1 and Offensive Security tracks).
