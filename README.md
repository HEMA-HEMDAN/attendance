# Bio Attendance — Server

Django backend for the Bio Attendance system.

## Quick Start

The easiest way to set up a local development environment is the setup script (requires Python 3.10+, PostgreSQL and Redis running locally):

```bash
bash scripts/setup_local.sh
```

It creates a virtualenv, installs the dev requirements, prepares your `.env`, runs the migrations and offers to create a superuser.

To skip the admin account, pass `--skip-superuser`. It runs every other step and leaves the superuser for later:

```bash
bash scripts/setup_local.sh --skip-superuser
```

Create the admin account whenever you need it with `python manage.py createsuperuser`.

Or run the same steps manually:

```bash
cd attendance
python3 -m venv venv
source venv/bin/activate
pip install -r requirements/dev.txt
cp .env.example .env
# Edit .env with your database credentials
python manage.py makemigrations
python manage.py migrate
python manage.py createsuperuser

python manage.py runserver 0.0.0.0:8000
```

## Environment Variables

See `.env.example` for all required variables.

## Running Tests

```bash
pytest
```

## Local Docker Testing

To test the application locally using Docker (with Nginx), make sure you copy `.env.prod.example` to `.env.prod` and configure it to point to your local database, then run:

```bash
# Disable BuildKit if you encounter random crashes during build
export DOCKER_BUILDKIT=0
docker compose up --build -d
```

Visit `http://localhost` to view the application running through Nginx.

## Managing the Docker Container

Once your Docker containers are running (either locally or on your VPS), you may need to run Django commands like `migrate` or `createsuperuser`.

**1. Open a Bash shell inside the container:**

```bash
docker exec -it attendance_web bash
```

**2. Run your Django commands:**
_(You will now be inside the `/app` directory within the container)_

```bash
python manage.py migrate
python manage.py createsuperuser
```

**3. Exit the container:**

```bash
exit
```

Alternatively, you can run a single command without entering the shell:

```bash
docker exec -it attendance_web python manage.py createsuperuser
```

## TODO

- Set up a backup strategy for the database (important).
