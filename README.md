# 🔍 VioTrack System
### University Lost & Found Management System

A complete, modern, and secure web application for managing lost and found items within a university environment.

---

## 📋 Table of Contents
1. [Features](#features)
2. [Tech Stack](#tech-stack)
3. [File Structure](#file-structure)
4. [Setup on XAMPP](#setup-on-xampp)
5. [Demo Credentials](#demo-credentials)
6. [Usage Guide](#usage-guide)
7. [Security Features](#security-features)
8. [Customization](#customization)

---

## ✨ Features

### 🔐 Authentication
- Secure registration for Students, Staff, and Admins
- Password hashing with bcrypt (cost: 12)
- Role-based access control (RBAC)
- CSRF protection on all forms
- Session management with regeneration on login

### 📊 Dashboard
- Personal stats: my reports, claims, resolutions
- System-wide statistics overview
- Recent items feed
- Notification center

### 📦 Lost & Found Module
- Report lost or found items with title, description, category, location, date, image
- Image upload (JPG, PNG, GIF — max 5MB)
- Search and filter by keyword, category, date range
- Paginated item listings
- Detailed item view with all metadata

### 🔗 Matching System
- Automatic keyword-based matching
- Category-first matching with scoring
- Match confidence percentage display
- Instant notifications when matches are found

### ✋ Claim System
- One-click claim submission with description
- Admin review workflow (Approve / Reject with notes)
- Status tracking: Pending → Approved / Rejected
- Notifications to both claimant and item owner on decision

### 🛡️ Admin Panel
- **Items**: Approve pending items, edit, delete, resolve
- **Claims**: Review with modals, add admin notes
- **Users**: Activate/deactivate, promote/demote admin, delete
- **Reports**: Date-range analytics with charts
- **Logs**: Complete activity audit trail

### 🔔 Notifications
- In-app notification bell with unread count badge
- Typed notifications (info, success, warning, danger)
- Mark-all-read functionality
- Full notifications history page

---

## 🛠 Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | HTML5, CSS3, Bootstrap 5.3, JavaScript ES6 |
| Icons | Font Awesome 6.5 |
| Fonts | Syne (headings) + DM Sans (body) |
| Charts | Chart.js 4.4 |
| Backend | PHP 8.x (procedural + helper functions) |
| Database | MySQL 5.7+ / MariaDB |
| ORM/DB | PDO with prepared statements |

---

## 📁 File Structure

```
viotrack/
├── index.php                    # Entry point (redirects based on auth)
├── viotrack.sql                 # Database schema + sample data
├── README.md                    # This file
│
├── config/
│   └── database.php             # DB credentials + PDO connection
│
├── includes/
│   ├── functions.php            # All helper functions
│   ├── header.php               # HTML head + navbar + sidebar
│   └── footer.php               # Footer + JS includes
│
├── assets/
│   ├── css/style.css            # Main stylesheet
│   ├── js/app.js                # Main JavaScript
│   └── img/no-image.png         # Placeholder image
│
├── auth/
│   ├── login.php                # Login page
│   ├── register.php             # Registration page
│   └── logout.php               # Logout handler
│
├── user/
│   ├── dashboard.php            # User home dashboard
│   ├── lost-items.php           # Browse lost items
│   ├── found-items.php          # Browse found items
│   ├── report-item.php          # Report lost/found item
│   ├── item-detail.php          # Item detail + claim
│   ├── edit-item.php            # Edit own item
│   ├── my-items.php             # My reported items
│   ├── claims.php               # My claim history
│   ├── matches.php              # Matched items
│   ├── notifications.php        # All notifications
│   ├── profile.php              # Edit profile + password
│   ├── submit-claim.php         # Claim submission handler
│   └── ajax/
│       └── mark_notification.php
│
├── admin/
│   ├── dashboard.php            # Admin home with charts
│   ├── items.php                # Manage all items
│   ├── claims.php               # Review claims
│   ├── users.php                # Manage users
│   ├── reports.php              # Analytics & reports
│   └── logs.php                 # Activity audit logs
│
└── uploads/                     # Uploaded item images (auto-created)
```

---

## 🚀 Setup on XAMPP

### Step 1 — Install XAMPP
Download from https://www.apachefriends.org and install.
Ensure **Apache** and **MySQL** modules are running.

### Step 2 — Copy Project Files
```
Copy the entire `viotrack/` folder to:
  Windows: C:\xampp\htdocs\viotrack\
  Mac/Linux: /opt/lampp/htdocs/viotrack/
```

### Step 3 — Import Database
1. Open **phpMyAdmin** at http://localhost/phpmyadmin
2. Click **"New"** to create a database (or it'll auto-create)
3. Click **"Import"** → Choose file → select `viotrack.sql`
4. Click **"Go"**

### Step 4 — Configure Database
Edit `config/database.php`:
```php
define('DB_HOST', 'localhost');
define('DB_NAME', 'viotrack_db');
define('DB_USER', 'root');      // Your MySQL username
define('DB_PASS', '');          // Your MySQL password (blank for XAMPP default)
```

### Step 5 — Configure APP_URL
In `config/database.php`:
```php
define('APP_URL', 'http://localhost/viotrack');
```

### Step 6 — Set Uploads Folder Permissions
The `uploads/` folder must be writable. On Linux/Mac:
```bash
chmod 755 /path/to/viotrack/uploads/
```
On Windows XAMPP: Right-click → Properties → Security → Allow write.

### Step 7 — Launch!
Open your browser: **http://localhost/viotrack**

---

## 🔑 Demo Credentials

| Role | Email | Password |
|------|-------|----------|
| Admin | admin@viotrack.edu | Admin@123 |
| Student | alice@student.edu | Student@123 |
| Student | bob@student.edu | Student@123 |
| Staff | carol@staff.edu | Student@123 |

---

## 📖 Usage Guide

### For Students/Staff
1. **Register** at `/auth/register.php` with your university email
2. **Login** at `/auth/login.php`
3. **Report a Lost Item**: Dashboard → Report Item → Select "I Lost Something"
4. **Report a Found Item**: Dashboard → Report Item → Select "I Found Something"
5. **Browse & Claim**: Go to Found Items → find your item → click "It's Mine" → describe proof
6. **Track Claims**: My Claims section shows approval status
7. **Check Matches**: VioTrack auto-suggests matches for your reports

### For Admins
1. Login with admin credentials
2. **Review pending items** in Items → filter by "Pending" status
3. **Process claims** in Claims section — read descriptions, approve or reject with notes
4. **Monitor users** in Users section
5. **View analytics** in Reports section with date range filtering
6. **Audit activity** in Logs section

---

## 🔒 Security Features

| Feature | Implementation |
|---------|---------------|
| SQL Injection | PDO prepared statements throughout |
| XSS | `htmlspecialchars()` on all output via `sanitize()` |
| CSRF | Token generation and validation on all POST forms |
| Password Storage | bcrypt with cost=12 via `password_hash()` |
| Session Fixation | `session_regenerate_id(true)` on login |
| File Upload | MIME type check, size limit, extension validation |
| Access Control | `requireLogin()` and `requireAdmin()` guards |
| Input Validation | Server-side validation on all inputs |

---

## 🎨 Customization

### Change Colors
Edit CSS variables in `assets/css/style.css`:
```css
:root {
    --primary: #1a56db;     /* Main brand color */
    --accent: #f59e0b;      /* Accent/highlight color */
}
```

### Add Locations
In `user/report-item.php` and `user/edit-item.php`, add to the `$locations` array:
```php
$locations = ['Main Library', 'Your New Location', ...];
```

### Add Categories
In `includes/functions.php`, extend `categoryIcon()` and in item forms extend `$categories`:
```php
$categories = ['electronics', 'your-category', ...];
```

### Email Notifications
To add real email notifications, add a call to PHP's `mail()` or an SMTP library (PHPMailer) inside `createNotification()` in `functions.php`.

---

## 📞 Support

VioTrack System — Built for university environments.
For questions, refer to system admin or check the Activity Logs for debugging.

---

*VioTrack System © 2025 — University Lost & Found Management*
