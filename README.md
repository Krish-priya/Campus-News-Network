# Campus News Network

A web-based Campus News Portal developed using **HTML, CSS, PHP, and MySQL**. The application provides a centralized platform for publishing campus news, announcements, and events, allowing students to stay updated with the latest information.

---

## Features

- Admin Login
- Student Login
- News Management (Add, Edit, Delete)
- Category-wise News
- Search News
- Responsive User Interface
- MySQL Database Integration

---

## Technologies Used

- HTML5
- CSS3
- PHP
- MySQL
- Bootstrap
- JavaScript
- XAMPP Server

---

## Software Requirements

- XAMPP
- PHP 8.x or above
- MySQL
- Web Browser (Chrome/Edge/Firefox)

---

## Installation

### 1. Clone the Repository

```bash
git clone https://github.com/Krish-priya/Campus-News-Network.git
```

### 2. Copy the Project

Move the project folder into:

```
C:\xampp\htdocs\
```

### 3. Start XAMPP

Start the following services:

- Apache
- MySQL

### 4. Import Database

1. Open phpMyAdmin

```
http://localhost/phpmyadmin
```

2. Create a database named:

```
college_newsportaldb
```

3. Import the SQL file:

```
sql file/college_newsportaldb.sql
```

### 5. Configure Database

Open the database connection file and verify:

```php
$host = "localhost";
$user = "root";
$password = "";
$database = "college_newsportaldb";
```

### 6. Run the Project

Open your browser and visit:

```
http://localhost/College_news_portal/
```

---

## Project Structure

```
College_news_portal/
│
├── admin/
├── css/
├── images/
├── js/
├── sql file/
├── vendor/
├── database/
├── index.php
├── login.php
├── register.php
└── README.md
```

---

## Modules

### Admin

- Login
- Manage News
- Manage Categories
- Publish Announcements

### Student

- Register/Login
- View News
- Search News
- Read News Details

---

## Author

**Krishna Priya**

GitHub:
https://github.com/Krish-priya

---

## License

This project is developed for educational purposes.
