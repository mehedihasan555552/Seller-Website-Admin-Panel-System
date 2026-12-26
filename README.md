<p align="center">
  <img src="docs/images/banner.png" width="100%" alt="Seller Website Admin Panel System: the admin dashboard next to the login screen on a phone">
</p>

# Seller Website Admin Panel System

A Django web app for running a small shop's orders. Admins track orders, customers and products in one place. Customers get their own login, where they can follow their orders and keep their profile up to date.

![Python 3.8](https://img.shields.io/badge/Python-3.8-4cb4c7?style=flat-square&labelColor=10302f&logo=python&logoColor=white)
![Django 3.0](https://img.shields.io/badge/Django-3.0-4cb4c7?style=flat-square&labelColor=10302f&logo=django&logoColor=white)
![Bootstrap 4.3](https://img.shields.io/badge/Bootstrap-4.3-4cb4c7?style=flat-square&labelColor=10302f&logo=bootstrap&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-database-4cb4c7?style=flat-square&labelColor=10302f&logo=sqlite&logoColor=white)

[Demo](#demo) · [Features](#features) · [Screenshots](#screenshots) · [How it works](#how-it-works) · [Tech stack](#tech-stack) · [Getting started](#getting-started)

## Demo

An admin signs in, filters a customer's orders and marks one as delivered, and the dashboard totals update. The customer then signs in and sees only their own orders.

<p align="center">
  <img src="docs/images/demo.gif" width="100%" alt="Seven-step walkthrough: admin sign-in, dashboard, customer page, filtered orders, order update, updated totals, and the customer's own order page">
</p>

## Features

**Admins can**

- See total, delivered and pending orders on the dashboard, alongside the customer and order lists
- Place, update and delete orders
- Open any customer to see their contact details and order history, and filter it by product or status
- Browse the product list with categories and prices
- Add, edit and delete products, tags and users in Django's admin site

**Customers can**

- Create an account and sign in
- Follow their own orders and see how many are pending or delivered
- Update their name, phone number, email and profile picture
- Reset a forgotten password by email

**Technical highlights**

- **Role-based access control:** custom view decorators check whether the signed-in user is an admin or a customer, so customers cannot open admin pages or see each other's orders.
- **Relational data model:** users, customers, orders, products and tags are linked by one-to-one, many-to-one and many-to-many relationships.
- **Automatic account setup:** signing up creates the user, adds them to the customer group and creates their customer profile.
- **Order filtering:** the filter form is generated from the order model with `django-filter`.
- **Password recovery:** reset links are signed, sent by email and stop working once used.

## Screenshots

All names, emails and orders shown are made-up sample data. Select an image to see it full size.

### Admin

<table>
  <tr>
    <td width="50%" valign="top"><img src="docs/images/admin-dashboard.png" alt="Admin dashboard with three order totals above the customer and order tables"><br><b>Dashboard:</b> order totals, customers and orders</td>
    <td width="50%" valign="top"><img src="docs/images/customer-detail.png" alt="Customer page with contact details, an order filter and an order table"><br><b>Customer page:</b> details, orders and filters</td>
  </tr>
  <tr>
    <td width="50%" valign="top"><img src="docs/images/products.png" alt="Product list with category and price columns"><br><b>Products:</b> the catalogue with categories and prices</td>
    <td width="50%" valign="top"><img src="docs/images/product-editor.png" alt="Django admin form for editing a product's name, price, category, description and tags"><br><b>Product editor:</b> part of the Django admin site</td>
  </tr>
</table>

### Customer

<table>
  <tr>
    <td width="50%" valign="top"><img src="docs/images/login.png" alt="Login page with an illustration beside the username and password form"><br><b>Login:</b> one sign-in page for admins and customers</td>
    <td width="50%" valign="top"><img src="docs/images/signup.png" alt="Signup page asking for username, name, email and password"><br><b>Signup:</b> new accounts become customers</td>
  </tr>
  <tr>
    <td width="50%" valign="top"><img src="docs/images/my-orders.png" alt="Customer's order page with their own totals and order list"><br><b>My orders:</b> only the signed-in customer's orders</td>
    <td width="50%" valign="top"><img src="docs/images/profile.png" alt="Account settings page with contact fields and a profile picture"><br><b>Profile:</b> contact details and picture upload</td>
  </tr>
</table>

## How it works

### Who sees what

Everyone uses the same sign-in page. The app then checks the user's group and sends them to the right place.

```mermaid
flowchart LR
    visitor([Visitor]) --> signup[Sign up]
    visitor --> login[Sign in]
    signup -->|joins the customer group| login
    login --> role{Which group?}

    role -->|admin| dashboard[Dashboard]
    dashboard --> orders[Place, update and delete orders]
    dashboard --> customers[Customer pages and order filters]
    dashboard --> products[Product list]

    role -->|customer| mine[My orders]
    mine --> profile[Profile and picture]

    classDef admin fill:#4cb4c7,stroke:#2b7f8e,color:#0b2426
    classDef customer fill:#7cd1c0,stroke:#3f9484,color:#0b2426
    class dashboard,orders,customers,products admin
    class mine,profile customer
```

### Data model

```mermaid
erDiagram
    USER |o--o| CUSTOMER : "signs in as"
    CUSTOMER |o--o{ ORDER : "places"
    PRODUCT |o--o{ ORDER : "is ordered in"
    PRODUCT }o--o{ TAG : "is labelled with"

    USER {
        string username
        string email
        string password "hashed"
    }
    CUSTOMER {
        string name
        string phone
        string email
        image profile_pic
        datetime date_created
    }
    ORDER {
        string status "Pending, Out of stock or Delivered"
        datetime date_created
    }
    PRODUCT {
        string name
        float price
        string category "Indoor or Out door"
        string description
        datetime date_created
    }
    TAG {
        string name
    }
```

## Tech stack

| Layer | Tools |
| --- | --- |
| Backend | Python 3.8, Django 3.0, django-filter |
| Frontend | Django templates, Bootstrap 4.3, CSS, JavaScript |
| Database | SQLite |
| Images and static files | Pillow, WhiteNoise |
| Deployment | Gunicorn, with a `Procfile` for Heroku |

## Getting started

You need **Python 3.8 or 3.9**. Django 3.0 does not run on Python 3.12 or newer.

**1. Get the code and install the packages**

```bash
git clone https://github.com/mehedihasan555552/Seller-Website-Admin-Panel-System.git
cd Seller-Website-Admin-Panel-System
python3 -m venv venv
source venv/bin/activate
pip install "Django==3.0.4" "django-filter==2.2.0" "whitenoise==5.0.1" Pillow
```

On Windows, activate the environment with `venv\Scripts\activate` instead.

These four packages are all you need to run the app locally. `requirements.txt` lists the full set for Heroku, and some of those need extra system libraries to install.

**2. Add local settings**

The main settings are for the Heroku deployment and refuse requests from your own computer. To run the app locally, create `mega/local_settings.py`:

```python
import os

from .settings import *

DEBUG = True
ALLOWED_HOSTS = ["127.0.0.1", "localhost"]
DATABASES["default"]["NAME"] = os.path.join(BASE_DIR, "local.sqlite3")
EMAIL_BACKEND = "django.core.mail.backends.console.EmailBackend"
```

This also gives you a fresh database and prints password reset emails in the terminal instead of sending them.

**3. Create the database and your admin account**

```bash
export DJANGO_SETTINGS_MODULE=mega.local_settings
python manage.py migrate
python manage.py createsuperuser
```

In Windows PowerShell, replace the first line with `$env:DJANGO_SETTINGS_MODULE = "mega.local_settings"`.

**4. Create the two roles**

The app decides what each person sees from the `admin` and `customer` groups. This creates both and makes your account an admin:

```bash
python manage.py shell -c "from django.contrib.auth.models import Group, User; admin, _ = Group.objects.get_or_create(name='admin'); Group.objects.get_or_create(name='customer'); User.objects.get(is_superuser=True).groups.add(admin)"
```

**5. Start the app**

```bash
python manage.py runserver
```

Open <http://localhost:8000> and sign in. Add your first products at <http://localhost:8000/admin/>, and create a customer account at <http://localhost:8000/signup/>.

## Project structure

```text
├── base/                 Main app
│   ├── models.py         Customer, Product, Order and Tag
│   ├── views.py          Dashboard, orders, customers, profile and sign-in
│   ├── decorators.py     Role checks
│   ├── filters.py        Order filter
│   ├── forms.py          Order, profile and signup forms
│   └── templates/        Pages
├── mega/                 Project settings and URLs
├── static/               CSS, JavaScript and images
├── docs/images/          Images used in this README
├── Procfile              Start command for Heroku
└── manage.py
```

## Author

Built by [Mehedi Hasan](https://github.com/mehedihasan555552).
