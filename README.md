# DjangoBlog

A blog built with Django and PostgreSQL as a learning project.

## Features

- Post list with pagination and category filtering
- Post detail pages with cover images
- Create, edit and delete posts (owners only)
- Registration, login, logout and password reset
- My Posts dashboard
- Admin interface

## Setup

1. Create and activate a virtual environment:

        python -m venv venv
        venv\Scripts\activate

2. Install the packages:

        pip install -r requirements.txt

3. Create a `.env` file with SECRET_KEY, DEBUG, ALLOWED_HOSTS and the DB_* settings.

4. Create the PostgreSQL database, then run:

        python manage.py migrate
        python manage.py createsuperuser
        python manage.py runserver

## Screenshots

(Add 2-3 screenshots here.)
