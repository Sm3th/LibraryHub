# LibraryHub

A personal library tracker built with Flask. Keep a catalogue of your books, track reading progress page by page, rate and annotate what you've read, and set a yearly reading goal.

## Features

- **Accounts:** registration and login with hashed passwords (Werkzeug); every user sees only their own library
- **Catalogue:** add, edit and delete books with author, ISBN, category, format and description
- **Reading progress:** Unread / Reading / Read status, current page and a progress percentage
- **Notes and ratings:** personal notes and a 1–5 rating per book
- **Favorites:** mark books and browse them on a separate page
- **Stats:** totals, read vs. reading counts and a yearly reading goal

## Tech stack

Python · Flask 3 · Flask-SQLAlchemy · Flask-Migrate (Alembic) · PostgreSQL (Docker) or SQLite (local) · Jinja2 templates

## Getting started

### With Docker (PostgreSQL)

```bash
git clone https://github.com/Sm3th/LibraryHub.git
cd LibraryHub
docker-compose up --build
```

The app runs at http://localhost:5000. The database credentials in `docker-compose.yml` are local development defaults only.

### Without Docker (SQLite)

```bash
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
cp app/.env.example app/.env    # then set your own SECRET_KEY
flask --app run.py run
```

When `DOCKERIZED` is not set, the app falls back to a local SQLite file.

## Configuration

| Variable | Purpose |
|:--|:--|
| `SECRET_KEY` | Flask session signing key. Use a long random value. |
| `FLASK_ENV` | `development` or `production` |
| `DOCKERIZED` | Set by `docker-compose.yml` to switch to PostgreSQL |

## Author

İsmet Organ · [GitHub](https://github.com/Sm3th) · [LinkedIn](https://linkedin.com/in/ismetorgan)
