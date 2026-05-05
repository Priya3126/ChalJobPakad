# Smart Job Portal - Improved Version
### 2CSVS315 Web Programming | Priya Hakke

---

## What's New in This Version

- **Complete UI Redesign** — Modern, professional look with custom CSS (no Bootstrap dependency)
- **Fixed all bugs** from the original (duplicate `<head>` tags, broken register logic, SQL injection risks)
- **Prepared Statements** — Used MySQLi prepared statements for security
- **Better UX** — Stats dashboard, empty states, loading badges, search filters
- **Role-based security** — All pages properly check session role
- **Application status reset** — Recruiters can reset status back to Pending
- **File upload security** — Extension check + size limit on resume uploads
- **Responsive design** — Works on mobile and desktop

---

## Setup Instructions

### 1. Import Database
Use the **same database** — no changes needed. Make sure your MySQL has:

```sql
CREATE DATABASE job_portal;
USE job_portal;

CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    password VARCHAR(255) NOT NULL,
    role ENUM('seeker','recruiter','admin') DEFAULT 'seeker',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE jobs (
    id INT AUTO_INCREMENT PRIMARY KEY,
    title VARCHAR(200) NOT NULL,
    description TEXT,
    company VARCHAR(150),
    location VARCHAR(150),
    salary VARCHAR(100),
    recruiter_id INT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (recruiter_id) REFERENCES users(id) ON DELETE CASCADE
);

CREATE TABLE applications (
    id INT AUTO_INCREMENT PRIMARY KEY,
    job_id INT,
    seeker_id INT,
    resume VARCHAR(255),
    status ENUM('Pending','Selected','Rejected') DEFAULT 'Pending',
    FOREIGN KEY (job_id) REFERENCES jobs(id) ON DELETE CASCADE,
    FOREIGN KEY (seeker_id) REFERENCES users(id) ON DELETE CASCADE
);

-- Optional: Create admin user
INSERT INTO users(name,email,password,role) VALUES('Admin','admin@portal.com','$2y$10$92IXUNpkjO0rOQ5byMi.Ye4oKoEa3Ro9llC/.og/at2.uheWG/igi','admin');
-- Password for admin: password
```

### 2. Configure Database
Edit `config/db.php` and update:
```php
$conn = new mysqli("localhost", "root", "Root@123", "job_portal");
```

### 3. Place in XAMPP/WAMP
Copy the folder to: `htdocs/smart-job-portal/`

### 4. Open in browser
`http://localhost/smart-job-portal/`

---

## File Structure

```
smart-job-portal/
├── index.php              → Redirects to login
├── config/
│   └── db.php             → Database connection
├── auth/
│   ├── auth.php           → Login + Register (combined)
│   └── logout.php         → Session destroy
├── includes/
│   ├── navbar.php         → Top navigation bar
│   └── footer.php         → Footer
├── assets/
│   └── css/
│       └── style.css      → All custom styles
├── seeker/
│   ├── dashboard.php      → Seeker home with stats
│   ├── view_jobs.php      → Browse & search jobs
│   └── apply.php          → Apply for a job
├── recruiter/
│   ├── dashboard.php      → Recruiter home with stats
│   ├── post_job.php       → Post new job
│   ├── edit_job.php       → Edit existing job
│   ├── delete_job.php     → Delete job
│   ├── view_applications.php → See all applicants
│   └── update_status.php  → Select/Reject applicants
├── admin/
│   └── dashboard.php      → Admin overview panel
├── uploads/               → Resume files stored here
└── test_db.php            → DB connection test
```

---

Developed by **Priya Hakke** | Course: 2CSVS315 Web Programming
