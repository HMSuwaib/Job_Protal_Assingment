# Job Portal (Django)

This is a simple Job Portal application built with Django. It supports two user roles: Employer and Applicant. Employers can post jobs and view applicants; Applicants can search and apply to jobs with a resume and cover letter.

Features:
- User signup/login with role selection (Employer or Applicant)
- Employers: post jobs, view jobs they posted, view applicants
- Applicants: browse and search jobs by title/company/location, apply with resume and cover letter, view submitted applications
- Admin registrations for Job, Application, and Profile

Quick start (Windows PowerShell):

1. Create and activate a virtual environment

```powershell
python -m venv .venv; .\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

2. Run migrations and start the dev server

```powershell
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

3. Visit http://127.0.0.1:8000/ to use the app.

Notes:
- Uploaded resumes are stored in the `media/resumes/` directory (configured in settings).
- For production, change DEBUG, SECRET_KEY, configure allowed hosts and a real database.
