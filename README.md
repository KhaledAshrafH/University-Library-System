<div align="center">

<img src="assets/Books-Store-cover-rounded.png" alt="University Library System cover" width="100%" />

# University Library System

**“Books Store”, a Django web app for a university library: students sign up, search the catalogue and borrow and return books, while admins add and edit books with cover images.**

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white" alt="Django" />
  <img src="https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white" alt="SQLite" />
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5" />
  <img src="https://img.shields.io/badge/CSS3-663399?style=for-the-badge&logo=css&logoColor=white" alt="CSS3" />
  <img src="https://img.shields.io/badge/Font_Awesome-538DD7?style=for-the-badge&logo=fontawesome&logoColor=white" alt="Font Awesome" />
</p>

<a href="https://khaledashraf.vercel.app/en/projects/books-store"><b>Portfolio</b></a> &nbsp;•&nbsp; <a href="https://github.com/KhaledAshrafH/University-Library-System/issues"><b>Report an Issue</b></a>

</div>

---

## 📖 About

**University Library System** is a multi-page **Django** web app, branded **“BOOKS Store”** in its UI. Students create an account, browse and search the catalogue, and **borrow** and **return** books. Admins (Django superusers) get extra controls to **add** and **edit** books, including the cover image. Users, books and contact messages are stored in SQLite through the Django ORM.

<p align="center">
  <img src="assets/home-modified.png" alt="Home page with the welcome banner and the latest books, seen by an admin" width="100%" />
</p>

<sub>Screenshots from a local run with a fresh database. The books, covers and accounts are sample data created for this README.</sub>

## ✨ Features

### 👩‍🎓 Students

| Feature | Where | How it works |
|---|---|---|
| **Sign up** | `/Register/` | Creates a Django `User` plus a `Profile` (gender, phone, city) |
| **Log in / out** | `/Login/`, `/Profile/Logout/` | Django's `authenticate` / `login` / `logout` |
| **Latest books** | `/` | The 8 most recent books (sorted by their `time` field), marked *Buy Now* or *Borrowed* |
| **Catalogue and search** | `/Books/` | All books, filtered by **ISBN**, **Author** or **Book name** (case-insensitive, partial match) |
| **Book page** | `/Books/<id>/` | Cover, name, author, pages, description and price, with a **Borrow** button when the book is available |
| **Borrow / Return** | `/Books/<id>/Borrow/`, `/Return/` | Borrowing marks the book unavailable and links it to the student; only the borrower sees **Return Book** |
| **Profile** | `/Register/profile/` | Edit first and last name, phone, city and password |
| **Contact form** | `/Contact/` | Saves the name, e-mail, subject and message to the database |

### 🛠️ Admins

| Feature | Where | How it works |
|---|---|---|
| **Add a book** | `/admin_Controller` (⭐ in the navbar) | A `ModelForm` for name, author, description, ISBN, price, pages, time, cover image and availability |
| **Edit a book** | `/admin_Controller/<id>/` (✏️ on each book) | The same form, filled in |
| **Django admin** | `/admin/` | `Book`, `Profile` and `Contact_Form` are registered |

<table>
  <tr>
    <td width="50%"><img src="assets/shop-modified.png" alt="Shop page with the search filter and book cards" /></td>
    <td width="50%"><img src="assets/book-modified.png" alt="Book page seen by a student, with the Borrow button" /></td>
  </tr>
  <tr>
    <td align="center"><sub>Catalogue with the ISBN / Author / Book name filter</sub></td>
    <td align="center"><sub>Book page: a student can borrow an available book</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="assets/add-book-modified.png" alt="Admin form to add a book" /></td>
    <td width="50%"></td>
  </tr>
  <tr>
    <td align="center"><sub>Admin: add a book with its cover</sub></td>
    <td></td>
  </tr>
</table>

## 🗄️ Data Model

```mermaid
erDiagram
    USER ||--|| PROFILE : "has"
    PROFILE |o--o{ BOOK : "borrows"
    USER {
        string username
        string first_name
        string last_name
        string email
        bool is_superuser
    }
    PROFILE {
        string gender
        string phone
        string city
        image userprofile
    }
    BOOK {
        string name_Book
        string author
        string ISBN
        int price
        int pages
        text description
        time time
        image Image
        bool active
    }
    CONTACT_FORM {
        string name
        string email
        string subject
        text message
    }
```

`USER` is Django's built-in `auth.User`. A book with `active = False` is borrowed, and its `user` field points to the borrower's profile.

## 🛠️ Tech Stack

| Area | Technologies |
|---|---|
| **Back end** | Python, Django 3.2 (function views, ModelForm, built-in auth and admin) |
| **Database** | SQLite (Django ORM) |
| **Front end** | Django templates, HTML5, CSS3, Font Awesome icons, Bootstrap 3 (shop page, from a CDN) |
| **Media** | Pillow (`ImageField` book covers) |

## 📁 Project Structure

```text
University-Library-System
├── Full Project (Frontend & Backend)/
│   ├── src/
│   │   ├── manage.py
│   │   ├── project/          # settings.py, urls.py, static/ (CSS, images, fonts)
│   │   ├── Home/             # home page, add and edit book views (forms.py: the Book ModelForm)
│   │   ├── Book/             # Book model; catalogue, search, book page, borrow and return
│   │   ├── Register/         # Profile model; sign-up and profile pages
│   │   ├── Login/, Logout/   # authentication views
│   │   ├── Contact/          # Contact_Form model and view
│   │   ├── About/, Profile/  # placeholder apps
│   │   ├── templates/        # home, shop, bookUser, book, editBook, Register, login, profile, contact
│   │   ├── media/, photoes/  # uploaded covers (committed)
│   │   └── db.sqlite3        # committed database
│   └── Scripts/, pyvenv.cfg  # Windows virtual environment (committed)
└── FrontEnd Only/            # static HTML/CSS mock-ups of the same pages
```

## 🚀 Getting Started

**Prerequisites:** Python 3.8–3.11 (tested with 3.11; Django 3.2 does not run on Python 3.13). There is no `requirements.txt`; the app needs Django 3.2 and Pillow.

```bash
git clone https://github.com/KhaledAshrafH/University-Library-System.git
cd "University-Library-System/Full Project (Frontend & Backend)/src"
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install "Django>=3.2,<3.3" Pillow
```

Start from an empty database and recreate the migrations (the committed ones conflict):

```bash
rm db.sqlite3
rm Book/migrations/0*.py Register/migrations/0*.py Contact/migrations/0*.py
python manage.py makemigrations Book Register Contact
python manage.py migrate
python manage.py createsuperuser   # your admin account
python manage.py runserver         # http://127.0.0.1:8000/
```

On Linux, first run `ln -s templates Templates` (or change `'Templates'` to `'templates'` in `project/settings.py`).

Sign up on `/Register/` to get a student account. The superuser from `createsuperuser` sees the ⭐ *add book* link and the ✏️ *edit* icons.

## 👥 Team

| Name | GitHub |
|---|---|
| Khaled Ashraf Hanafy | [@KhaledAshrafH](https://github.com/KhaledAshrafH) |
| Ahmed Sayed | [@AhmedSayed117](https://github.com/AhmedSayed117) |
| Shimaa Reda | [@Shimaa-reda](https://github.com/Shimaa-reda) |
| Asmaa Ahmed | |
| Tony Issaq | |
| Mahmoud Farid | |

## 📄 License

Distributed under the **MIT License**. See [`LICENSE.md`](LICENSE.md) for details.

---

<div align="center">
  <sub>Built by <a href="https://github.com/KhaledAshrafH">Khaled Ashraf</a> &nbsp;·&nbsp; <a href="https://khaledashraf.vercel.app/en">Portfolio</a> &nbsp;·&nbsp; <a href="https://linkedin.com/in/5aleda4rf">LinkedIn</a></sub>
  <br />
  <sub>If you find this project useful, consider giving it a ⭐</sub>
</div>
