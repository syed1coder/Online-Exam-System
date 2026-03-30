# Online-Exam-System
# Online Exam System

A responsive, web-based application designed to bridge the connection between teachers and students through interactive online quizzes and exams. It allows users to register, take tests, and view their scores, while administrators can manage questions, track student history, and post notifications or meeting links.

## 🚀 Features
* **User Authentication:** Secure student registration and login system.
* **Admin Dashboard:** Dedicated admin login to manage quizzes, users, and notifications.
* **Quiz Engine:** Dynamic question delivery with multiple-choice options.
* **Result Tracking:** Automated grading, score history, and user ranking system.
* **Communication Tools:** Built-in feedback form, notification alerts, and virtual meeting link sharing.
* **Responsive UI:** Mobile-friendly interface built with Bootstrap.

## 🛠️ Tech Stack
* **Frontend:** HTML5, CSS3, JavaScript (jQuery), Bootstrap
* **Backend:** PHP
* **Database:** MySQL

## 💻 How to Run This Project Locally

Because this project uses PHP and MySQL, it requires a local server environment (like XAMPP, WAMP, or MAMP) to run. It cannot be hosted directly on static hosts like GitHub Pages.

### Prerequisites
1. Download and install [XAMPP](https://www.apachefriends.org/index.html) (or an equivalent local server).

### Setup Instructions
1. **Clone the repository:**
   Download this project and extract it into your local server's root directory:
   * For XAMPP: Place the folder inside `C:\xampp\htdocs\`
   * For WAMP: Place the folder inside `C:\wamp\www\`
2. **Start your server:**
   Open the XAMPP Control Panel and start both **Apache** and **MySQL**.
3. **Set up the Database:**
   * Open your web browser and go to `http://localhost/phpmyadmin`
   * Click on "New" to create a new database. Name it **`exam`** (must match the database name in `dbcon.php`).
   * Select the `exam` database you just created.
   * Click on the **Import** tab at the top.
   * Choose the `exam.sql` file included in this repository and click **Go** to import all the tables and default data.
4. **Launch the Application:**
   * Open your web browser and navigate to `http://localhost/YourFolderName/index.php` (replace `YourFolderName` with the name of the folder you put in `htdocs`).

### Default Admin Credentials
* **Email:** admin@gmail.com
* **Password:** admin123

## ⚠️ Important Note for Live Deployment
If you decide to deploy this to a live web host (e.g., cPanel, Hostinger, InfinityFree), you must update the database credentials inside `dbcon.php` to match your live server's database configuration:
```php
// dbcon.php
$conn = new mysqli("your_live_host", "your_live_db_user", "your_live_password", "your_live_db_name");
