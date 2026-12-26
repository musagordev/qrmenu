# QR Menu & Ordering Platform

A full-stack web app that lets restaurants publish a digital menu behind a QR code on each table. Customers scan the code, browse the menu, order and pay online with Stripe; owners manage the menu and follow incoming orders from a dashboard.

## Features

**Restaurant owners**
- Sign up and log in (token authentication with Djoser)
- Create a restaurant and set its number of tables
- Build the menu: categories and items with description, price, photo and availability
- Upload item photos (stored on Cloudinary)
- Customise the menu's font and colour
- Generate and print a QR code for each table
- Follow incoming orders and mark them as completed

**Customers**
- Scan a table's QR code to open that restaurant's menu
- Add items to a cart and pay by card through Stripe

## Tech stack

| Layer | Technologies |
| --- | --- |
| Backend | Python, Django 5, Django REST Framework, Djoser (token auth), Stripe |
| Database | SQLite |
| Frontend | React 18, React Router, React Bootstrap, styled-components, Stripe Elements |
| Media | Cloudinary |

## Project structure

```
backend/    Django REST API; also serves the production React build
frontend/   React app (Create React App)
```

## Getting started

### Backend

```bash
cd backend
python -m venv venv
venv\Scripts\activate          # macOS/Linux: source venv/bin/activate
pip install -r requirements.txt
copy .env.example .env         # macOS/Linux: cp .env.example .env
python manage.py migrate
python manage.py runserver     # http://localhost:8000
```

Fill in `.env`:

| Variable | Purpose |
| --- | --- |
| `DJANGO_SECRET_KEY` | Random string, e.g. `python -c "import secrets; print(secrets.token_urlsafe(50))"` |
| `DJANGO_DEBUG` | `True` for local development |
| `DJANGO_ALLOWED_HOSTS` | Comma-separated hosts, e.g. `localhost,127.0.0.1` |
| `STRIPE_API_SECRET_KEY` | Stripe test secret key |

### Frontend (development)

```bash
cd frontend
npm install
npm start                      # http://localhost:3000, proxies /api to :8000
```

### Production build

The backend serves the built React app. After changing the frontend, rebuild it and copy the output into the backend (PowerShell):

```powershell
cd frontend
npm run build
Copy-Item build\static\* ..\backend\core\static\ -Recurse -Force
Copy-Item build\index.html ..\backend\core\templates\index.html -Force
```
