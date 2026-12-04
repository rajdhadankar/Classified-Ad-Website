<div align="center">
  <img src="home/static/favicon.png" alt="The Book-Shelf Logo" width="72" height="72" />
  <h1>The Book-Shelf</h1>
  <p><strong>A Full-Stack Python Django Classified Ads Website for Books</strong></p>

  <p>
    <a href="https://rajdhadankar.pythonanywhere.com" target="_blank">
      <img src="https://img.shields.io/badge/Live%20Demo-Online-10B981?style=for-the-badge&logo=pythonanywhere&logoColor=white" alt="Live Demo" />
    </a>
    <img src="https://img.shields.io/badge/Python-3.8+-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
    <img src="https://img.shields.io/badge/Django-Web%20Framework-092E20?style=for-the-badge&logo=django&logoColor=white" alt="Django" />
    <img src="https://img.shields.io/badge/Auth-Local%20%2B%20GitHub%20OAuth-0F172A?style=for-the-badge&logo=github&logoColor=white" alt="GitHub OAuth" />
  </p>

  <p>
    <a href="https://rajdhadankar.pythonanywhere.com" target="_blank"><strong>Explore Live Site »</strong></a>
    &nbsp;&middot;&nbsp;
    <a href="#-quick-demo-access">Demo Credentials</a>
    &nbsp;&middot;&nbsp;
    <a href="#-screenshots">Screenshots</a>
    &nbsp;&middot;&nbsp;
    <a href="#-local-setup">Local Setup</a>
  </p>
</div>

---

## Overview

**The Book-Shelf** is a production-deployed classified ads web application built with **Python and Django**, designed for discovering, listing, and discussing books. It combines a clean, responsive card-based marketplace UI with secure owner-based CRUD operations, real-time AJAX favorites, multi-field case-insensitive search, and dual authentication (standard Django login + GitHub OAuth).

---

## Quick Demo Access

Try the live application immediately without creating an account:

* **Live URL:** [https://rajdhadankar.pythonanywhere.com](https://rajdhadankar.pythonanywhere.com)
* **One-Click Login:** Use the **Auto-fill** button inside the *Recruiter / Demo Account* box on the login page, or sign in with **Continue with GitHub**.

| Role | Username | Password | Permissions |
| :--- | :--- | :--- | :--- |
| **Demo User** | `demo_user` | `BookShelf@123` | Create/edit/delete own book listings, post & delete own comments, toggle favorites |

> **Security Note:** `demo_user` is a standard non-staff account. Owner-based access control ensures demo visitors can freely test creating, editing, and deleting their own listings without modifying other users' books.

---

## Screenshots

### Book Marketplace & Search Grid
![The Book-Shelf Homepage](screenshots/homepage.png)

### Book Details, Tags & Discussion Thread
![Book Detail Page](screenshots/detail.png)

### Authentication & One-Click Recruiter Demo Login
![Login Page](screenshots/login.png)

### Posting a new book with Title, Description, Price, Image and Tags
![Create_Ad Page](screenshots/create_ad.png)

---

## Key Features

* **Full CRUD Book Listings:** Authenticated users can create, update, and delete book ads with cover image uploads, pricing, descriptions, and comma-separated tags.
* **Multi-Field Case-Insensitive Search:** Search seamlessly across book **titles**, **descriptions**, and **tags** using Django `Q` objects (`icontains`) with distinct, chronologically ordered results.
* **AJAX Favorites (Star Toggle):** Logged-in users can bookmark or unbookmark books asynchronously without full page reloads.
* **Interactive Commenting System:** Users can post comments on any listing and delete their own comments with confirmation prompts.
* **Dual Authentication:** Supports both Django's built-in session authentication and **GitHub OAuth** (`social-auth-app-django`).
* **Owner-Based Access Control:** Custom `OwnerUpdateView` and `OwnerDeleteView` mixins enforce strict backend authorization so users can only modify or delete their own listings and comments.
* **Responsive Modern UI:** Clean slate-navy design system with balanced grid cards, custom form styling via `django-crispy-forms`, and a custom transparent favicon optimized for both light and dark browser themes.

---

## Engineering Highlights

* **ORM Query Optimization:** Eliminated redundant database queries in `AdListView` and applied `.select_related("owner")` and `.prefetch_related("tags")` to prevent N+1 query overhead when rendering listings and tag pills.
* **Clean Search Filtering:** Combined `Q(title__icontains=...) | Q(text__icontains=...) | Q(tags__name__icontains=...)` with `.distinct()` to prevent duplicate rows on multi-tag matches.
* **Secure Image Handling:** Book cover images are stored and served cleanly via Django's `BinaryField` / dedicated `ad_picture/<int:pk>` view endpoint with MIME-type headers and file-size validation on the form.
* **Production Hygiene:** Added `.gitignore` for Python bytecode and environment artifacts, stripped debug output from views, and configured static asset serving on PythonAnywhere.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Backend** | Python 3, Django, Django ORM |
| **Authentication** | Django Auth, GitHub OAuth (`social-auth-app-django`) |
| **Forms & Tagging** | `django-crispy-forms`, `django-taggit` |
| **Frontend** | HTML5, Custom CSS, Bootstrap, JavaScript (AJAX), Font Awesome |
| **Database** | MySQL (Production) / SQLite (Local Development) |
| **Deployment** | PythonAnywhere, Git & GitHub |

---

## Project Structure

```text
Classified-Ad-Website/
├── ads/                         # Core classified ads application
│   ├── models.py                # Ad, Comment, and Fav (Many-to-Many) models
│   ├── views.py                 # Search, CRUD, AJAX favorites, image streaming
│   ├── forms.py                 # Listing creation & comment forms with validation
│   ├── owner.py                 # Owner-scoped access control mixins
│   ├── urls.py                  # App-level URL routing
│   └── templates/ads/           # List, detail, form, and delete confirmation views
├── home/                        # Shared base layouts, navbar, auth templates & static assets
│   ├── static/                  # Custom optimized favicon (PNG & ICO)
│   └── templates/               # base_bootstrap.html, base_menu.html, login_social.html
├── mysite/                      # Project settings, root URLs, and WSGI config
├── screenshots/                 # Application preview images
└── manage.py
```

---

## Local Setup

Follow these steps to run the project locally:

```bash
# 1. Clone the repository
git clone [https://github.com/rajdhadankar/Classified-Ad-Website.git](https://github.com/rajdhadankar/Classified-Ad-Website.git)
cd Classified-Ad-Website

# 2. Create and activate a virtual environment
python -m venv venv
# On Windows:
venv\Scripts\activate
# On macOS/Linux:
source venv/bin/activate

# 3. Install dependencies
pip install django django-crispy-forms django-taggit social-auth-app-django

# 4. Run database migrations
python manage.py migrate

# 5. Create an admin account (optional)
python manage.py createsuperuser

# 6. Start the development server
python manage.py runserver
```

Open **`http://127.0.0.1:8000/`** in your browser to explore the application locally.

---

## Author

**Raj Dhadankar** — Python & Django Developer

* **GitHub:** [@rajdhadankar](https://github.com/rajdhadankar)
* **LinkedIn:** [linkedin.com/in/rajdhadankar](https://linkedin.com/in/rajdhadankar)
* **Live Project:** [rajdhadankar.pythonanywhere.com](https://rajdhadankar.pythonanywhere.com)
