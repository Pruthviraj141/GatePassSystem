# Campus Gate Pass System

A web application that digitizes campus gate pass requests. Students request permission to leave campus, administrators review requests, and approved passes can be verified using a QR code.

## Features

- Student and admin accounts with separate workflows.
- Gate pass request, approval, rejection and expiry.
- QR-based verification and PDF pass generation.
- WebSocket updates for the application interfaces.

## Run locally

```bash
python -m venv .venv
# Activate your virtual environment
pip install -r requirements.txt
uvicorn app.main:app --reload
```

Open `http://127.0.0.1:8000`. Configure `ADMIN_EMAIL`, `ADMIN_PASSWORD` and `SECRET_KEY` before starting the application. SQLite is the default database; `DATABASE_URL` can be set for another SQLAlchemy-supported database. Use unique credentials and keep secrets out of source control.

Built with FastAPI, SQLAlchemy, Jinja2 and WebSockets. The repository includes a Render deployment configuration.
