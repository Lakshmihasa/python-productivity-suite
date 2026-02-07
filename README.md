# Django Social Media Platform

## 📌 Project Overview
This project is a **Django-based Social Media Platform** developed as part of an internship to understand full-stack web development using Django.  
It includes user authentication, post creation with images, likes, comments, and an admin-managed backend.

The project demonstrates Django’s **MTV architecture**, ORM, admin customization, media handling, and template rendering.

---

## 🎯 Objectives
- Learn Django project and app structure
- Implement user authentication and authorization
- Build a social feed with posts, likes, and comments
- Handle media uploads (images)
- Use Django Admin for backend management
- Maintain clean, modular, and scalable code

---

## 🛠️ Technologies Used
- **Python 3**
- **Django 6.0.1**
- **SQLite3**
- **HTML / CSS**
- **Bootstrap (basic styling)**
- **Git & GitHub**

---

## 📂 Project Structure
social_platform/
│
├── users/ # User profiles and extensions
├── posts/ # Posts, comments, likes
├── friends/ # Friend system (basic)
├── notifications/ # Notifications module
├── templates/ # HTML templates
│ └── feed.html
├── media/ # Uploaded images
├── social_platform/ # Project settings
│ ├── settings.py
│ ├── urls.py
│ ├── wsgi.py
│ └── asgi.py
├── manage.py
├── requirements.txt
└── README.md


---

## ⚙️ Features Implemented
- User authentication (login & admin access)
- User profile model
- Create posts with text and images
- Like system
- Comment system
- Admin dashboard for managing users and posts
- Media upload handling
- Feed page displaying posts

---

## 🧠 How Technical Requirements Were Met
- **Modular Architecture**: Separate Django apps for users, posts, friends, and notifications  
- **Database Operations**: Django ORM with SQLite database  
- **Media Handling**: Image uploads using `ImageField` and Pillow  
- **Admin Interface**: Models registered and managed via Django Admin  
- **Error Handling**: Django form validation and ORM safeguards  
- **Data Persistence**: All data stored persistently in SQLite  

---

## 🚀 Setup Instructions

### 1️⃣ Clone the Repository
```bash
git clone https://github.com/Lakshmihasa/python-productivity-suite.git
cd social_platform

2️⃣ Create & Activate Virtual Environment
python -m venv venv
venv\Scripts\activate

3️⃣ Install Dependencies
pip install -r requirements.txt

4️⃣ Run Migrations
python manage.py makemigrations
python manage.py migrate

5️⃣ Create Superuser
python manage.py createsuperuser

6️⃣ Run Server
python manage.py runserver


Open:

Admin panel → http://127.0.0.1:8000/admin/

Feed page → http://127.0.0.1:8000/

This project is for educational and internship purposes only.

