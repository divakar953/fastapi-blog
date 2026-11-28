# FastAPI Blog

A full-stack asynchronous blogging platform built with **FastAPI**, **SQLAlchemy (Async)**, **Alembic**, **Jinja2**, and **AWS S3 / S3-compatible object storage**. It serves both a server-rendered web interface and a RESTful JSON API with JWT authentication, email password recovery, and cloud-backed profile image uploads.

---

## Features

- **Hybrid Web UI & REST API**: Server-rendered HTML pages powered by Jinja2 templates alongside structured JSON endpoints under `/api`.
- **Authentication & Security**:
  - User registration and OAuth2 password-flow login returning JWT Bearer tokens (`HS256`).
  - Email-based forgot-password and token-hashed password reset workflow via background SMTP tasks.
- **Blog Posts**: Full CRUD support (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`) with pagination (`skip`, `limit`, `has_more`) and author ownership checks.
- **User Profiles & S3 Image Processing**:
  - Profile updates, password changes, and account deletion (with automatic cleanup of stored profile images).
  - Profile picture upload (`JPEG`, `PNG`, `GIF`, `WebP`) processed with Pillow in a threadpool and stored in S3 (or S3-compatible storage such as MinIO/Cloudflare R2).
- **Database Migrations & Health Checks**: Async SQLAlchemy engine managed with Alembic migrations and a `/health` database connectivity endpoint.

---

## Tech Stack

- **Backend**: Python, FastAPI, Uvicorn, Pydantic v2, `pydantic-settings`
- **Database & ORM**: Async SQLAlchemy 2.0, Alembic
- **Frontend**: Jinja2 Templates, Vanilla JavaScript, CSS.
- **Storage & Media**: Boto3 / Botocore (S3), Pillow (image processing)
- **Testing**: Pytest, HTTPX

---

## Project Structure

```text
fastapi-blog/
├── alembic/                 # Database migration scripts & environment
│   └── versions/
├── media/                   # Local media assets
├── routers/                 # API route handlers
│   ├── posts.py             # Blog post CRUD & pagination endpoints
│   └── users.py             # Auth, profile, password reset & S3 picture endpoints
├── static/                  # Static CSS, JS, icons, and default avatar
│   ├── css/
│   ├── icons/
│   ├── js/
│   └── profile_pics/
├── templates/               # Jinja2 HTML views & email templates
│   └── email/
├── tests/                   # Pytest test suite
├── alembic.ini              # Alembic configuration
├── auth.py                  # Password hashing, JWT & reset token helpers
├── check_s3.py              # S3 connectivity verification utility
├── config.py                # Pydantic environment settings
├── database.py              # Async SQLAlchemy engine & session setup
├── email_utils.py           # SMTP email sender for password resets
├── image_utils.py           # Pillow image resizing & S3 upload/delete helpers
├── main.py                  # FastAPI application entry point & HTML routes
├── models.py                # SQLAlchemy ORM models
├── requirements.txt         # Python dependencies
└── schemas.py               # Pydantic request/response schemas
