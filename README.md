# Django Todo App

A simple TODO application built with Django.

## Features
- Create, Read, Update, and Delete (CRUD) TODO items.
- Mark TODOs as resolved.
- Set due dates.
- Responsive UI using Bootstrap.

## Prerequisites
- Python 3.x
- [uv](https://github.com/astral-sh/uv) (recommended for dependency management)

## Installation

1. Navigate to the project directory:
   ```bash
   cd 01-todo
   ```

2. Install dependencies:
   ```bash
   uv sync
   ```
   Or if you are not using uv:
   ```bash
   pip install django
   ```

3. Apply database migrations:
   ```bash
   uv run python manage.py migrate
   ```

## Usage

1. Start the development server:
   ```bash
   uv run python manage.py runserver
   ```

2. Open your browser and visit [http://127.0.0.1:8000](http://127.0.0.1:8000).

## Running Tests

To run the automated tests:
```bash
uv run python manage.py test
```
