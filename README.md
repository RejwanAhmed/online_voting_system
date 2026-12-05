# JKKNIU Online Voting System

A secure, web-based e-voting system developed for **Jatiya Kabi Kazi Nazrul Islam University (JKKNIU)** to conduct transparent and efficient faculty elections online.

---

## 🗳️ Overview

The JKKNIU Online Voting System is a full-stack PHP/MySQL web application that digitizes the university's teacher election process — from candidate registration and voter ID distribution to live voting and result generation. The system supports multiple simultaneous election panels, role-based access, and automated voter credential delivery via email.

---

## ✨ Features

### Admin Panel
- Secure admin login with MD5-hashed credentials
- **Department Management** — add, edit, delete departments
- **Teacher Management** — register teachers with full profile information
- **Election Management** — create elections, define designation panels, set up candidates
- **Voter ID Generation** — auto-generate unique voter IDs and send them to eligible voters via email (Gmail SMTP)
- **Candidate (Opponent) Management** — registration and login for election candidates
- **Ballot Management** — view ballot lists and download ballots as PDF
- **Election Control** — start and finish elections; view live election details
- **Admin Account Settings** — change username and password
- **Email Configuration** — manage SMTP sender accounts for voter ID distribution

### Voter Panel
- Secure voter login using a system-generated voter ID
- Cast votes across multiple election designations
- Vote confirmation flow with final submission

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Backend | PHP 7.3+ |
| Database | MySQL |
| Frontend | HTML, CSS, Bootstrap 4 |
| JavaScript | jQuery, Popper.js |
| Email | PHPMailer (Gmail SMTP) |
| PDF | html2pdf.js |
| Icons | Font Awesome 5 |

---

## 📸 Screenshots

> *Screenshots will be added here.*

<!-- Add your screenshots below -->
<!-- ![Admin Login](screenshots/admin_login.png) -->
<!-- ![Admin Dashboard](screenshots/admin_dashboard.png) -->
<!-- ![Voter Panel](screenshots/voter_panel.png) -->

---

## 📁 Project Structure

```
online_voting_system/
├── index.php                   # Entry point
├── online_voting_system.sql    # Full database dump
├── admin/                      # Admin panel
│   ├── index.php               # Admin login
│   ├── home.php                # Admin dashboard
│   ├── database_connection.php # DB config
│   ├── css/                    # Stylesheets
│   ├── js/                     # JavaScript libraries
│   ├── images/                 # Static assets
│   ├── phpmailer/              # PHPMailer library
│   └── ...                     # Feature pages
└── vote_panel/                 # Voter panel
    ├── index.php               # Voter login
    ├── vote_panel.php          # Voting interface
    ├── database_connection.php # DB config
    └── ...
```

---

## ⚙️ Local Setup

### Prerequisites
- PHP 7.4+ (tested on PHP 8.3)
- MySQL
- A web server (Apache) or PHP's built-in server

### Steps

**1. Clone the repository**
```bash
git clone https://github.com/RejwanAhmed/online_voting_system.git
cd online_voting_system
```

**2. Set up the database**

Import `online_voting_system.sql` into your MySQL server and create the database.

**3. Configure database connection**

Update both `admin/database_connection.php` and `vote_panel/database_connection.php`:
```php
<?php
    $conn = mysqli_connect("localhost", "your_db_user", "your_db_password", "online_voting_system");
?>
```

**4. Run the project**
```bash
php -S localhost:8080
```

**5. Open in browser**

| Panel | URL |
|---|---|
| Admin | http://localhost:8080/admin/ |
| Voter | http://localhost:8080/vote_panel/ |

**Default Admin Credentials**
| Field | Value |
|---|---|
| Username | `jkkniu` |
| Password | `12345` |

---

## 📰 Real-World Usage

> This project has been used in **two official JKKNIU teachers' elections in 2021** and was covered by multiple online news portals.

- 📰 [Kaler Kantho — Online News Coverage](https://www.kalerkantho.com/online/miscellaneous/2021/05/04/1030355)

---

## 👨‍💻 Developer

**Rejwan Ahmed**
- GitHub: [@RejwanAhmed](https://github.com/RejwanAhmed)

---

## 📄 License

This project is intended for academic and institutional use. All rights reserved.
