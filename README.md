# D-Learning

A Django-based user and content-sharing application. Users can create accounts, manage profiles, and publish or edit blog posts containing text and images.

## Features

- **User accounts:** Sign-up, login, and logout functionality.
- **Profile management:** Authenticated users can create and update their profiles.
- **Blog posts:** Users can create and edit posts.
- **Author-linked content:** Each post is associated with the user who created it.
- **User content views:** Authenticated users can browse posts and view profile-related content.

## Technology

- Python
- Django

## Getting Started

The following is a standard local setup for a Django project. Check the repository's dependency files and settings for any additional requirements.

### 1. Clone the repository

```bash
git clone https://github.com/evana27perveen/d-learning.git
cd d-learning
```

### 2. Create and activate a virtual environment

```bash
python -m venv .venv
```

macOS / Linux:

```bash
source .venv/bin/activate
```

Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

### 3. Install dependencies

If the repository contains `requirements.txt`:

```bash
pip install -r requirements.txt
```

### 4. Apply database migrations

```bash
python manage.py migrate
```

### 5. Start the development server

```bash
python manage.py runserver
```

Open `http://127.0.0.1:8000/` in your browser.

## How It Works

The project uses Django authentication and profile-related functionality alongside a blog app. Posts store content and author information, while authenticated users can create and update their own content.

## Notes

- This README describes the functionality visible in the repository's Django code.
- Configure secrets and environment-specific settings locally. Do not commit passwords, secret keys, or other credentials.

## Author

**Evana Perveen**

- GitHub: [@evana27perveen](https://github.com/evana27perveen)
