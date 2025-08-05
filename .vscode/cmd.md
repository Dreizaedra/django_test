### Python environment

```bash
touch db.sqlite3
python3 -m venv .venv
source .venv/bin/activate.fish
pip install -r requirements.dev.txt
```

### Git hooks

```bash
pre-commit install
pre-commit install --hook-type commit-msg
pre-commit install --hook-type pre-push
```

### Django apps

```bash
django-admin startproject <name> <folder>
django-admin startapp <name>
```

### Django DB migrations

```bash
python3 manage.py makemigrations <folder>
python3 manage.py migrate
```

### Django misc

```bash
python3 manage.py runserver
python3 manage.py shell
```
