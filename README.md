# Simple Shipment Tracker (Flask)

A minimal bilingual (Arabic/English) shipment tracking website built with Flask and SQLite.

## Features
- Search by tracking number
- Shipment detail page with status timeline
- Lightweight admin panel to create/update shipments and events
- Bilingual UI (AR/EN) with RTL support
- SQLite database (file `data.sqlite` is auto-created)

## Quick start

1) Create and activate a virtual environment, then install:
```bash
python3 -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```
2) Configure admin password:
```bash
cp .env.example .env
# then edit .env and set ADMIN_PASSWORD, SECRET_KEY
```

3) Run:
```bash
python app.py
```
Open http://127.0.0.1:5000

4) Admin:
- Go to `/admin`, enter the password from `.env`.
- Create a shipment, then add timeline events.

## Demo tracking numbers
- TRK123456789
- CN2025-0001

## Deploying
- Use gunicorn / waitress behind Nginx.
- Set FLASK_ENV=production and strong SECRET_KEY.
- Use HTTPS if exposing publicly.
