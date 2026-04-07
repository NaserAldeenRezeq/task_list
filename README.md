# 📝 Task Management Application

A simple Task Management Application built with **Laravel** to practice CRUD operations and basic web development concepts.

---

## 🚀 Features

* Create, Read, Update, Delete (CRUD) tasks
* Mark tasks as complete / incomplete
* Paginated task list
* Form validation
* Clean and simple UI

---

## 🛠️ Tech Stack

* Laravel
* PHP 8.3+
* MySQL
* Tailwind CSS (CDN)
* Alpine.js (CDN)

> 🎨 The frontend uses Tailwind CSS and Alpine.js via CDN, so no Node.js setup is required.

---

## ⚙️ Installation & Setup

### 1. Clone the repository

```bash
git clone https://github.com/NaserAldeenRezeq/task_list.git
cd task_list
```

---

### 2. Install PHP dependencies

```bash
composer install
```

---

### 3. Setup environment file

```bash
cp .env.example .env
```

---

### 4. Configure Database (MySQL)

Create a new database in MySQL:

```sql
CREATE DATABASE task_list;
```

Then update your `.env` file:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=task_list
DB_USERNAME=root
DB_PASSWORD=
```

> ⚠️ Make sure MySQL server is running before proceeding.

---

### 5. Generate application key

```bash
php artisan key:generate
```

---

### 6. Run migrations & seeders

```bash
php artisan migrate --seed
```

This will:

* Create all database tables
* Insert sample data

---

### 7. Run the application

```bash
php artisan serve
```

---

## 🌐 Access the App

Open your browser and go to:

```
http://localhost:8000
```

---

## 🎯 Purpose

This project is built for educational purposes to demonstrate Laravel fundamentals and how CRUD operations work in a real-world application.

---

## ⚠️ Notes

* Do NOT upload your `.env` file
* Make sure MySQL server is running
* Database must be created before running migrations

---

## 👨‍💻 Author

**Naser Aldeen Rezeq**
