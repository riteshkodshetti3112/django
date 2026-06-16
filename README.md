# Company Employee Portal

A Django-based employee management portal built as part of Module 1-8 training.

## Setup Instructions

### 1. Create Virtual Environment
```bash
python -m venv venv
```

### 2. Activate Virtual Environment
**Windows:**
```bash
venv\Scripts\activate
```
**Linux/Mac:**
```bash
source venv/bin/activate
```

### 3. Install Dependencies
```bash
pip install -r requirements.txt
```

### 4. Run Migrations
```bash
python manage.py migrate
```

### 5. Run Development Server
```bash
python manage.py runserver
```

Visit: http://127.0.0.1:8000/

## Pages
- `/` → Home Page
- `/about/` → About Page
- `/contact/` → Contact Page
- `/admin/` → Django Admin Panel

## Project Structure
```
company_portal/
├── manage.py
├── requirements.txt
├── README.md
├── .gitignore
├── company_portal/
│   ├── settings.py
│   ├── urls.py
│   ├── wsgi.py
│   └── asgi.py
└── employees/
    ├── models.py
    ├── views.py
    ├── urls.py
    ├── admin.py
    ├── apps.py
    ├── templates/
    │   └── employees/
    │       ├── base.html
    │       ├── home.html
    │       ├── about.html
    │       └── contact.html
    └── static/
        └── employees/
            └── css/
                └── style.css
```
