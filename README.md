# DJANGO - Multi-App Database Project

###  Concept
Instead of using two independent projects, the best approach is to create one single Django project with two separate apps: one dedicated to database models (app_modelos) and another to processing data (app_processamento). This structure allows you to centralize your SQL configuration while keeping your code organized.

---
### How can I initialized a project
Bash
### 1. Create and activate a virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

### 2. Install Django and database adapter
pip install django psycopg2-binary

### 3. Initialize the main project container
django-admin startproject meu_projeto_django .

### 4. Create the two separate apps
python manage.py startapp app_modelos
python manage.py startapp app_processamento

---
