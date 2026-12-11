# School Lost & Found Portal

A web-based Lost and Found Management System designed to help students and staff report, search for, and recover lost belongings within a school environment.

##  Project Overview

The School Lost & Found Portal is a web application developed to provide a centralized platform for managing lost and found items within a school.

The system allows students and staff to report lost belongings, register found items, search through reported items, and submit claims to recover their properties.

It also provides administrators with tools to manage users, monitor reported items, oversee claims, and maintain the overall operation of the platform.

The main goal of this project is to reduce the difficulty of recovering lost belongings by making the reporting and recovery process easier, faster, and more organized.

## Key Features

### 1. User Authentication
- Separate login interfaces for students, staff, and administrators.
- Secure password authentication.
- Password reset through email-based OTP verification.
- Role-based access control.

### 2. Lost and Found Item Management
- Students and staff can report lost items.
- Users can register items they have found.
- Upload images of reported items.
- View available lost and found listings.
- Track the status of reported items.

### 3. Item Search and Discovery
- Browse reported lost and found items.
- Search and filter items to make identification easier.
- View item descriptions, categories, locations, and dates.

### 4. Claim Management
- Users can submit claims for items they believe belong to them.
- Item owners can review and respond to claims.
- Administrators can monitor claim activities.

### 5. Messaging System
- Enables communication between users concerning reported items.
- Supports communication during the item recovery process.

### 6. Administrative Dashboard
- Manage student and staff accounts.
- Import user records through Excel or CSV files.
- Manage item categories.
- Monitor reported items and claims.
- View system statistics and activities.

### 7. Email Notification
- Integrated with Mailjet for email delivery.
- Supports OTP-based password reset verification.

##  Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Web page structure |
| CSS3 | Styling and responsive design |
| JavaScript | Client-side interactivity |
| PHP | Backend development and server-side processing |
| MySQL | Database management |
| Bootstrap / CSS | User interface styling |
| PhpSpreadsheet | Excel and CSV data import |
| PHPMailer | Email handling |
| Mailjet | Email delivery service |
| Git & GitHub | Version control and collaboration |

## Project Structure

The project is organized into different directories according to their responsibilities.

```text
School-Lost-found-portal/
│
├── admin/
│   └── Administrative modules
│
├── student/
│   └── Student modules
│
├── staff/
│   └── Staff modules
│
├── user/
│   └── Shared user modules
│
├── assets/
│   ├── css/
│   ├── js/
│   └── images/
│
├── config/
│   └── Database configuration
│
├── uploads/
│   └── Uploaded item images
│
├── vendor/
│   └── Composer dependencies
│
├── index.php
├── student_login.php
├── staff_login.php
├── admin_login.php
├── composer.json
├── composer.lock
└── README.md
```

*Note: This is a general structural overview. Adjust the directory listing to match the actual files and folders in your repository.*

## Installation and Setup

Follow these steps to run the project locally.

### Prerequisites

Ensure you have the following installed:

- PHP 8.0 or later (depending on your hosting environment).
- MySQL or MariaDB.
- Apache server.
- XAMPP
