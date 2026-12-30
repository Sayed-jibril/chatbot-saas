<div align="center">

# BotSaaS
### Configurable Multi-Tenant AI Chatbot SaaS Platform

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=postgresql&logoColor=white)

</div>

---

### Overview

**BotSaaS** structures conversational AI as a reusable, multi-tenant SaaS platform rather than a single-purpose script, uniting user management, assistant configuration, API routing, and relational SQL persistence.

---

### Architecture

<div align="center">
  <img src="./assets/architecture.svg?v=2" alt="BotSaaS Architecture" width="100%" />
</div>

---

### Repository Structure

```text
chatbot-saas/
├── run.py                # Main application server entrypoint
├── app/                  # Core web application, routes & chatbot modules
├── manage_users.py       # User administration & account management CLI
├── database_schema.sql   # Relational database schema
├── requirements.txt      # Python dependencies
└── fix_install.ps1       # Environment setup helper scripts
```

---

### Quick Start

```bash
git clone https://github.com/Sayed-jibril/chatbot-saas.git
cd chatbot-saas
pip install -r requirements.txt
python run.py
```
