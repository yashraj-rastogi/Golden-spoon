# Django setup

Run these commands from the folder containing manage.py after installing the project dependencies. Use a separate signing key for each environment.

Generate a key locally with `python -c "import secrets; print(secrets.token_urlsafe(64))"`. Store the result privately as SECRET_KEY in your environment. Keep the same key across restarts. Set DEBUG=True only for local development.

For a fresh local database run:

```sh
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

For an existing deployment, back up the database and configure persistent storage before deploying. Replace any previously published signing key, clear existing sessions and reset affected account passwords. Keep secrets and SQLite files out of Git.
