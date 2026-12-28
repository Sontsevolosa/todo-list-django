# Todo List

A Django web application for managing daily tasks and tags. You can create, update, and delete tasks, assign multiple tags, set optional deadlines, and toggle each task between **Not done** and **Done**.

## Features

- **Task management (CRUD):** Create, view, update, and delete tasks.
- **Task status toggle:** Mark tasks as **Complete** or **Undo** directly from the home page.
- **Smart ordering:** Tasks are sorted from **not done to done**, and within each group from **newest to oldest**.
- **Optional deadlines:** Add a due date and time to tasks using a `datetime-local` picker.
- **Tag management (CRUD):** Create, update, and delete tags on a dedicated `/tags/` page and attach multiple tags to any task.
- **Shared navigation:** Persistent sidebar with links to **Home** and **Tags** on every page.

## Tech Stack

- Python 3
- Django
- SQLite (default local database)
- Bootstrap 4

## Local Setup

1. **Clone the repository and enter the project directory**
   ```bash
   git clone git@github.com:Sontsevolosa/todo-list-django.git
   cd todo-list-django
2. **Create and activate a virtual environment**
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
4. **Create your .env file from .env.sample**
   ```bash
   cp .env.sample .env
5. **Apply database migrations**
   ```bash
   python manage.py migrate
6. **Run the development server**
   ```bash
   python manage.py runserver

Open http://127.0.0.1:8000/ in your browser.
