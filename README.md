# Wellbeing Django Backend

A Django REST API for the Wellbeing application. It provides user accounts, wellbeing assessments, support groups, real-time char messaging.



## Features

- JWT authentication with Django REST Framework Simple JWT
- Custom `Users`, `Coach`, and `User` models
- Libraries and assessments with configurable questions and scores
- User and coach profiles
- Diamonds, promotion requests, and Stripe checkout integration
- Support groups with roles, permissions, join requests, and moderation
- WebSocket-based group messages and reactions
- SQLite database for local development
- Media uploads for profile pictures and promotion documents
- Static file support using WhiteNoise
- CORS support for frontend applications

## Requirements

- Python 3.12
- `pip`
- A virtual environment

## Installation

Clone the project and move into its directory:

```bash
cd ~/Projects/Wellbeing/django
```

Create and activate a virtual environment:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Upgrade `pip` and install dependencies:

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m pip install whitenoise
```

## Environment Variables

Create a `.env` file in the project root:

```env
Django_Secret_Key=replace-with-a-long-random-secret-key
BACKED_URL=127.0.0.1
```

Use different values for development and production. Never commit `.env` or real Stripe credentials to source control.

If other credentials are added to the project, document them here too.

## Database Setup

Apply migrations:

```bash
python manage.py migrate
```

Create an administrator account:

```bash
python manage.py createsuperuser
```

## Run the Development Server

Run the Django development server over HTTP:

```bash
python manage.py runserver 0.0.0.0:8000
```

Local HTTP addresses:

- Backend: `http://127.0.0.1:8000/`
- Admin: `http://127.0.0.1:8000/admin/`
- Assessment routes: `http://127.0.0.1:8000/assessment/`
- User routes: `http://127.0.0.1:8000/users/`
- Support group routes: `http://127.0.0.1:8000/supportgroups/`

## Testing

Run the Django test suite:

```bash
python manage.py test
```


## Static and Media Files

Collect static files:

```bash
python manage.py collectstatic --no-input
```


