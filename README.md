# Task Manager with Reminders

A Django REST API for tasks that schedules repeating reminders in the background.

## Features
- Sign up and log in with JWT
- Create and filter your tasks
- Set a reminder time, interval and number of repeats
- View the results of a task's reminder runs

Reminders are currently printed to the worker's console; no email or push notification is sent.

## Technologies Used
Python 3.13, Django, Django REST Framework, Django Q2, Simple JWT, SQLite

## Architecture
```mermaid
flowchart LR
  Client --> API[REST API]
  API --> DB[(SQLite: tasks and schedules)]
  W[qcluster worker] --> DB
```

## Endpoints
| Path | Purpose |
|---|---|
| `/account/Signup/`, `/account/Login/` | Accounts |
| `/tasks/` | Tasks |
| `/tasks/<id>/results/` | Reminder history |

## Concepts Practised
- **Background scheduling:** creating a task adds a schedule that a separate worker runs, so requests do not wait.
- **Custom user model and manager**

## Setup
```bash
pipenv install
pipenv run python manage.py migrate
pipenv run python manage.py runserver
pipenv run python manage.py qcluster   # in a second terminal
```

## Things I Would Do Differently
- Send real notifications
- Update or cancel the schedule when a task changes or is deleted
- Load secrets from the environment, stop committing log files and write tests
