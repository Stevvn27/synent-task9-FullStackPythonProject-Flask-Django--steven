# synent-task9-FullStackPythonProject-Flask-Django--steven
# Synent Task Manager (Full Stack Django Application)

A full-stack task management web application built with Python and Django for **Task 9** of the **Synent Technologies Python Development Internship**. The application provides complete user authentication, password recovery, and per-user task management backed by SQLite.

## Project Overview
The goal of this task is to demonstrate full-stack web development using Django—covering URL routing, views, forms, authentication workflows, database models/migrations, per-user access control, and HTML/CSS template rendering.

## Features
- **User Authentication:** Register new accounts, log in, log out, and manage authenticated sessions.
- **Password Recovery:** Built-in password reset flow so users can recover account access.
- **Task CRUD Operations:** Create new tasks, view active/existing tasks, update/manage task states, and delete tasks.
- **User Data Isolation:** Each signed-in user only views and manages their own tasks.
- **Database Persistence:** Stores users and tasks in SQLite via Django ORM migrations.
- **Responsive UI:** Styled HTML templates for clean navigation across desktop and mobile viewports.

## Tech Stack
- **Backend:** Python 3.x, Django
- **Database:** SQLite (Django ORM)
- **Frontend:** HTML5, CSS3, Django Templates

## Project Structure
```text
synent-task9-taskmanager-steven/
├── manage.py              # Django management entry point
├── synent_taskmanager/    # Project configuration, settings, and root URLs
├── ...                    # Task manager Django app (models, views, forms, templates)
└── README.md              # Project documentation
