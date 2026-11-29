OBEDS: Online Book Exchange and Donation
System
A web platform where students can exchange or donate books they no longer need,
and request books listed by other students. Built for the Software Engineering semester
project (Iteration 1 / MVP).
Version: v1.0.0
Instructor: Dr. Syed Muhammad Junaid Hassan
Team: Ismaeel, Sumaiya, Shireen, Asma, Israr
Features
Register and login with email and password (passwords are stored as hashes)
List a book as Exchange or Donate, with title, category, condition and cover image
Browse and search available books by title, category and type
Request a book; the owner can accept or reject the request
Track requests (Pending / Accepted / Rejected) on the My Requests page
Admin panel: view, edit and remove listings; view users and suspend accounts
Light and dark mode on the interface
Tech stack
Layer Technology
Frontend HTML, CSS, JavaScript
Backend PHP (PDO)
Database MySQL
Local server XAMPP (Apache + MySQL)
Version control Git and GitHub
Project structure
OBEDS/
├── index.php Home page
├── assets/
│ ├── css/style.css Site styles
│ └── uploads/books/ Uploaded book covers
├── backend/ Login, register, requests, admin pages
│ └── admin/ Dashboard, books, users, edit book
├── books/ Add, list, search, details, delete book
├── frontend/ login.html, register.html
├── includes/ db.php, header.php, footer.php
├── database/ SQL files (schema and data)
└── docs/ SRS, test cases, demo script, checklists
Run it locally
1. Install XAMPP and start Apache and MySQL.
2. Copy the project folder to C:\xampp\htdocs\OBEDS.
3. Open http://localhost/phpmyadmin and create a database named obeds-db.
4. Select obeds-db , open Import and import database/schema.sql.
5. Check includes/db.php . The XAMPP defaults are:
$host = 'localhost';
$db = 'obeds-db';
$user = 'root';
$pass = '';
6. Make sure assets/uploads/books/ exists and is writable.
7. Open http://localhost/OBEDS/.
Do not commit real database passwords. If you deploy online, change the values
only in the server's copy of includes/db.php.
Demo flow
1. Register two accounts (a book owner and a student), or log in with the test accounts.
2. As the owner: List a book.
3. As the student: Browse books, then Request the book.
4. As the owner: open My Requests and Accept (or Reject) the request.
5. As the student: open My Requests and see the updated status.
6. As an admin: open Admin Dashboard to manage listings and users.
Test accounts: ask the team for the demo credentials (they are not stored in this
repository).
Testing
Test cases (functional, validation, security-oriented, usability and compatibility) are in
docs/testing/ . Each case is traced to an SRS requirement (FR / NFR) and a user story
(US). Failed tests are recorded as defect reports.
Security notes
Passwords are hashed, not stored as plain text.
Database access uses PDO.
Admin pages are restricted to the admin role.
Output is escaped before it is displayed.
Known limitations
Email notifications are not implemented.
The mobile layout can be improved further.
No automated test pipeline or Docker setup yet (planned for a later iteration).
The prototype is demonstrated locally or through a temporary public tunnel.
Team
Ismaeel · Sumaiya · Shireen · Asma · Israr
