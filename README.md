# aplTrk - Apply Tracker

A self-hosted admissions application tracker built with Django. Keep universities,
courses, professors, applications, reusable documents, tasks, deadlines, and uploaded
files organized in one private workspace.

This repository contains both a general GitHub README (`README.github.md`) and the
CS50W capstone submission README (`README.md`). If you want this version to be the
default project page on GitHub, rename or copy it to `README.md` after submission.

## Why aplTrk

Applying to university means juggling many moving parts: the same transcript and CV are
requested by multiple programs, each course has its own fee and required documents,
professors need to be contacted, and deadlines arrive from several directions. aplTrk
brings those pieces together:

- A shared catalog of universities, courses, and professors maintained by admins.
- A private application workspace for each user.
- Reusable documents that can be attached to any number of applications.
- Tasks that can belong to an application or a document, with optional deadlines.
- A calendar that highlights deadline dates and lists the selected day's work.
- Secure, per-user file uploads with inline image and PDF previews.

## Features

- Registration, login, logout, and superuser-only catalog editing.
- Applications with ten statuses, attached documents, and notes.
- Documents with descriptions, uploads, and previews; new accounts are seeded with ten
  common admissions documents automatically.
- Tasks with completion toggles, descriptions, due dates, uploads, and optional links
  to an application or document.
- Deadline calendar with overdue and upcoming indicators in the sidebar.
- Instant client-side search on every list, with the query reflected in the URL.
- Responsive Tailwind CSS v4 + DaisyUI layout with a collapsible mobile drawer.

## Tech Stack

| Layer | Technology |
| --- | --- |
| Backend | Python 3, Django 5.2 |
| Database | SQLite |
| Templates | Django template language |
| Styling | Tailwind CSS v4 + DaisyUI (precompiled) |
| Frontend scripts | Vanilla JavaScript, Cally web component |

## Getting Started

Requirements: Python 3.10+ and Git.

```bash
git clone https://github.com/TheCosmomancer/aplTrk.git
cd aplTrk
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

Open `http://127.0.0.1:8000/`.

Use the superuser account to
add universities, courses, and professors through `/admin/` or through the Universities
page after signing in.

### Optional: rebuild styles

The compiled stylesheet is committed. To
change styles, edit `main/static/input.css` and rebuild:

```bash
tailwindcss -i main/static/input.css -o main/static/style.css
```

The calendar loads Cally from unpkg, so that page needs an internet connection.

## Usage

1. Register an account. Ten common document records are created for you.
2. Upload files and add descriptions for the documents you will reuse.
3. Browse Universities and Courses to find a program, then create an application.
4. Select the documents that application needs, set a status, and add notes.
5. Add tasks to applications or documents, give them deadlines, and mark them complete
   as you go.
6. Check the Calendar page for upcoming dates and use the sidebar badge to spot overdue
   or nearly due work.

Only superusers can add, edit, or delete catalog entries. Regular users can read the
catalog and manage their own applications, documents, tasks, and files.

## Project Structure

```text
aplTrk/
├── aplTrk/              # Django project settings and root URLs
├── main/
│   ├── migrations/      # Database schema history
│   ├── static/          # Compiled CSS, search script, logo, font, DaisyUI sources
│   ├── templates/       # Layouts, pages, and create/edit forms
│   ├── templatetags/    # File-type template filter
│   ├── admin.py
│   ├── decorators.py    # Login and superuser access decorators
│   ├── models.py        # University, Course, Professor, User, Document, Application, Task
│   ├── urls.py
│   └── views.py
├── media/               # Uploaded files, stored per user ID
├── db.sqlite3           # Development database
├── manage.py
├── requirements.txt
├── README.md            # CS50W capstone submission writeup
└── README.github.md     # This file
```

## Security and Configuration Notes

- Uploaded files are served through a Django view that verifies ownership and blocks
  path traversal; the media directory is never exposed directly.
- Uploads are restricted to PDF, JPEG, PNG, and WebP files, with a 10 MB limit.
- All state-changing forms use CSRF protection, and access checks happen on the server.
- The committed settings are development defaults. Before deploying, set a new
  `SECRET_KEY`, disable `DEBUG`, configure `ALLOWED_HOSTS`, and use a production
  database and web server.

## License

MIT. See [LICENSE](LICENSE).

---
README written using AI.