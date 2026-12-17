# 🧑‍💼 HR Background Check System

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?style=for-the-badge)
![Jinja2](https://img.shields.io/badge/Jinja2-B41717?style=for-the-badge&logo=jinja&logoColor=white)

## Overview

A FastAPI web application for managing HR background checks at **Regent College London**. HR staff can register and log in, add candidates, track each candidate's background-check documents (for example DBS, right-to-work and references), and view dashboard, reporting and analytics pages.

## Features

- 🔐 User registration, login and logout with session cookies and bcrypt password hashing
- 🧑‍🎓 Candidate records: create, list, view and update candidates
- 📄 Background-check documents per candidate, with status, expiry date, file path and notes
- 📊 Dashboard, reports and analytics pages (server-rendered Jinja2 templates)
- ⚙️ Settings page and a health-check endpoint (`/health`)
- 🗄️ SQLAlchemy models for users, candidates and background-check documents

## Tech Stack

| Layer | Technology |
|---|---|
| Back end | Python, FastAPI, Uvicorn |
| Templates | Jinja2 |
| Database | SQLAlchemy (SQLite by default; see `app/database.py`) |
| Auth | bcrypt password hashing, session cookies |
| Deployment | Run locally with Uvicorn (no Dockerfile/Render/Procfile in this repo yet) |

## Getting Started

### Prerequisites

- Python 3.10+

### Setup

```bash
git clone https://github.com/Dinesh99-ozn/hr-api-project.git
cd hr-api-project
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

### Run

```bash
uvicorn app.main:app --reload
```

Then open http://127.0.0.1:8000 and register the first user account.

## Project Structure

```text
app/
  main.py        FastAPI app and routes
  models.py      User, Candidate and BackgroundCheckDocument models
  database.py    Database engine/session setup
  templates/     Jinja2 HTML templates
requirements.txt Python dependencies
Dockerfile       Container build
render.yaml      Render deployment config
```

## Screenshots

> 📸 Screenshots coming soon.

<!-- Add screenshots here, for example: ![Dashboard](docs/screenshots/dashboard.png) -->

## Security Notes

- Never commit real candidate data, secrets or private keys to this repository.
- Use environment variables for secrets in any deployment, and rotate any credential that has ever been committed.

## Author

Dinesh Prasad Bhattarai — https://github.com/Dinesh99-ozn
