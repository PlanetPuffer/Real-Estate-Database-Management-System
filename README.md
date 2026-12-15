# Real Estate Database Management System

A Django REST API for managing real estate records, with a React frontend scaffold, built for a database course (CPSC 471).

## What it does

The Django backend models a real estate database and exposes each table as a CRUD endpoint through Django REST Framework:

- Locations: cities, neighbourhoods and land parcels (address, postal code, acreage).
- Ownership: owners, split into person, company and bank owners, and a relation linking owners to land.
- Buildings: buildings on a parcel with a developer, floor area and storeys, specialised into commercial (industry, desks) and residential (bedrooms, bathrooms).
- Renters: tenants of a building, with monthly cost and lease duration.

Endpoints are registered under `/` (`city`, `neighborhood`, `land`, `developer`, `owner`, `personOwner`, `companyOwner`, `bankOwner`, `ownsRelation`, `building`, `commercialBuilding`, `residentialBuilding`, `renter`) and the Django admin is at `/admin/`. Data is stored in a local SQLite database created by `migrate` (not committed).

The React app in `src/frontend` is an early scaffold: it renders a placeholder page and does not call the API yet.

## Tech stack

- Python and Django 3.1
- Django REST Framework and django-cors-headers
- SQLite
- React 17 with Bootstrap and reactstrap (Create React App)

## Running it

Django 3.1.7 supports Python 3.6–3.9 (3.9 recommended).

Backend:

```
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
cd src/WebApp
export DJANGO_SECRET_KEY=your-django-secret-key    # see env.export.example
python manage.py migrate               # creates the SQLite database
python manage.py createsuperuser       # optional, for the /admin/ site
python manage.py runserver
```

The API is served at http://localhost:8000. Generate a secret key with:

```
python -c "from django.core.management.utils import get_random_secret_key as k; print(k())"
```

Frontend (needs Node.js):

```
cd src/frontend
npm install
npm start
```

The dev server runs at http://localhost:3000, which is the origin the backend allows through CORS.

### Configuration

| Variable | Purpose |
|---|---|
| `DJANGO_SECRET_KEY` | Django secret key, required; Django does not read `.env` files, so `export` it in your shell (or `source` the example file); see `src/WebApp/env.export.example` |

## Project structure

```
requirements.txt        Python dependencies
src/WebApp/             Django project
  WebApp/               settings and URL routing
  api/                  models, serializers, viewsets, migrations
  pages/                placeholder app
src/frontend/           React scaffold
```
