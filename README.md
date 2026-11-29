
<h1 align="center">Dental Appointment Management System</h1>

<p align="center">
  A web-based dental clinic management application built with Laravel and PHP.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/PHP-8.2+-777BB4?style=for-the-badge&logo=php&logoColor=white" alt="PHP">
  <img src="https://img.shields.io/badge/Laravel-12-FF2D20?style=for-the-badge&logo=laravel&logoColor=white" alt="Laravel">
  <img src="https://img.shields.io/badge/MySQL-Database-4479A1?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL">
  <img src="https://img.shields.io/badge/JavaScript-ES6-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/HTML5-Frontend-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/CSS3-Styling-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3">
</p>

<hr>

<h2>Project Overview</h2>

<p>
The <strong>Dental Appointment Management System</strong> is a web-based application developed to simplify and manage dental clinic operations. It provides a centralized platform for patients, dentists, and administrators to manage appointments, dentist availability, patient information, dental records, and billing.
</p>

<p>
The application supports three different user roles: <strong>Admin, Dentist, and Patient</strong>, each having separate login interfaces and functionalities.
</p>

<h2>User Roles & Functionalities</h2>

<h3>1. Administrator</h3>

<ul>
  <li>Admin registration and login.</li>
  <li>Dashboard displaying clinic information and activities.</li>
  <li>View registered patients.</li>
  <li>View dentist information.</li>
  <li>Add new dentists to the system.</li>
  <li>View dentist availability records.</li>
  <li>Create and manage appointment billing records.</li>
  <li>View, update, and delete billing records.</li>
</ul>

<h3>2. Dentist</h3>

<ul>
  <li>Dentist login.</li>
  <li>Set availability by specifying dates, days, and working hours.</li>
  <li>View weekly availability schedules.</li>
  <li>View appointment schedules.</li>
  <li>Access patient dental records.</li>
  <li>Create new dental records.</li>
  <li>Update and delete existing dental records.</li>
  <li>Maintain patient diagnosis, treatment details, prescriptions, and visit notes.</li>
</ul>

<h3>3. Patient</h3>

<ul>
  <li>New patient registration.</li>
  <li>Existing patient login.</li>
  <li>Book appointments by selecting a dentist, date, and time.</li>
  <li>View previously booked appointments.</li>
  <li>Edit and delete appointment records.</li>
  <li>Access personal dental records.</li>
</ul>

<h2>Key Features</h2>

<ul>
  <li><strong>Multi-Role Login System:</strong> Separate authentication interfaces for administrators, dentists, and patients.</li>
  <li><strong>Appointment Scheduling:</strong> Book and manage dental appointments.</li>
  <li><strong>Dentist Availability Management:</strong> Manage dentist working days and available time slots.</li>
  <li><strong>Patient Management:</strong> Store and access patient information.</li>
  <li><strong>Dental Record Management:</strong> Maintain diagnosis, prescriptions, treatments, and visit notes.</li>
  <li><strong>Billing Management:</strong> Record payment methods, amounts, and payment statuses.</li>
  <li><strong>Database Integration:</strong> Store and retrieve application data through relational database tables.</li>
</ul>

<h2>Technologies & Tools</h2>

<table>
  <thead>
    <tr>
      <th>Technology</th>
      <th>Purpose</th>
    </tr>
  </thead>
  <tbody>
    <tr><td>PHP 8.2+</td><td>Backend Programming</td></tr>
    <tr><td>Laravel 12</td><td>Web Application Framework</td></tr>
    <tr><td>MySQL / MariaDB</td><td>Relational Database Support</td></tr>
    <tr><td>HTML5</td><td>Web Page Structure</td></tr>
    <tr><td>CSS3</td><td>Styling</td></tr>
    <tr><td>JavaScript</td><td>Frontend Interactivity</td></tr>
    <tr><td>Bootstrap</td><td>UI Components and Styling</td></tr>
    <tr><td>Tailwind CSS</td><td>Utility-Based Styling</td></tr>
    <tr><td>Alpine.js</td><td>Frontend Interactions</td></tr>
    <tr><td>Blade</td><td>Laravel Templating Engine</td></tr>
    <tr><td>Vite</td><td>Frontend Asset Management</td></tr>
    <tr><td>Composer</td><td>PHP Dependency Management</td></tr>
    <tr><td>npm</td><td>JavaScript Dependency Management</td></tr>
  </tbody>
</table>

<h2>Database Structure</h2>

<p>The application uses the following main database tables:</p>

<table>
  <thead>
    <tr>
      <th>Table</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr><td><code>users</code></td><td>Administrator account information</td></tr>
    <tr><td><code>patient</code></td><td>Patient information and credentials</td></tr>
    <tr><td><code>dentists</code></td><td>Dentist profiles and credentials</td></tr>
    <tr><td><code>appointments</code></td><td>Appointment details and status</td></tr>
    <tr><td><code>availabilities</code></td><td>Dentist working days and time slots</td></tr>
    <tr><td><code>dental_record</code></td><td>Patient diagnosis, treatment, prescriptions, and notes</td></tr>
    <tr><td><code>billings</code></td><td>Appointment payment information</td></tr>
  </tbody>
</table>

<h2>📸 Application Screenshots</h2>

<p>Below are screenshots of the application's main interfaces.</p>

<h3>Home Page</h3>

<p align="center">
  <img src="Screenshots/HomePage.png"
       alt="Dental Appointment System Homepage"
       width="850">
</p>

<h3>Patient Module</h3>
<table>
  <tr>
    <td align="center">
      <img src="Screenshots/Patient_Module(1).PNG" width="350">
      <br><strong>New Patient Registration</strong>
    </td>
    <td align="center">
      <img src="Screenshots/Patient_Module(2).PNG" width="350">
      <br><strong>Patient Login</strong>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="Screenshots/Patient_Module(3).PNG" width="350">
      <br><strong>Patient Dashboard</strong>
    </td>
    <td align="center">
      <img src="Screenshots/Patient_Module(4).PNG" width="350">
      <br><strong>Appointment Booking</strong>
    </td>
  </tr>
</table>

</p>
<h3>Dentist Module</h3>
<table>
  <tr>
    <td align="center">
      <img src="Screenshots/Dentist_Module(1).PNG" width="250" alt="Patient Login">
      <br>
      <strong>Patient Login</strong>
    </td>
    <td align="center">
      <img src="Screenshots/Dentist_Module(2).PNG" width="250" alt="Patient Dashboard">
      <br>
      <strong>Patient Dashboard</strong>
    </td>
    <td align="center">
      <img src="Screenshots/Dentist_Module(3).PNG" width="250" alt="Appointment Booking">
      <br>
      <strong>Appointment Booking</strong>
    </td>
  </tr>
</table>


<h3>⚙️ Admin Module</h3>

<!-- Add admin dashboard and management screenshots here -->

<h3>💳 Billing & Dental Records</h3>

<!-- Add billing and dental record screenshots here -->

<h2>📂 Project Structure</h2>

<pre>
dentist_appointment_system/
│
├── app/
│   ├── Http/
│   │   └── Controllers/
│   ├── Models/
│   └── Providers/
│
├── bootstrap/
├── config/
├── database/
│   ├── migrations/
│   ├── seeders/
│   └── database.sqlite
│
├── public/
│   └── assets/
│
├── resources/
│   ├── css/
│   ├── js/
│   └── views/
│       ├── auth/
│       ├── dentist_system/
│       ├── layouts/
│       └── components/
│
├── routes/
│   ├── web.php
│   └── auth.php
│
├── storage/
├── tests/
│
├── .env.example
├── .gitignore
├── artisan
├── composer.json
├── package.json
├── phpunit.xml
├── vite.config.js
└── README.md
</pre>

<h2>⚙️ Installation & Setup</h2>

<p>Follow these steps to run the project locally.</p>

<h3>Prerequisites</h3>

<ul>
  <li>PHP 8.2 or higher</li>
  <li>Composer</li>
  <li>Node.js and npm</li>
  <li>SQLite or MySQL/MariaDB</li>
</ul>

<h3>Step 1: Clone the Repository</h3>

<pre><code>git clone YOUR_GITHUB_REPOSITORY_URL</code></pre>

<h3>Step 2: Navigate to the Project Directory</h3>

<pre><code>cd dentist_appointment_system</code></pre>

<h3>Step 3: Install PHP Dependencies</h3>

<pre><code>composer install</code></pre>

<h3>Step 4: Configure Environment Variables</h3>

<p>Create your environment configuration file:</p>

<pre><code>cp .env.example .env</code></pre>

<p>Generate the application key:</p>

<pre><code>php artisan key:generate</code></pre>

<h3>Step 5: Configure the Database</h3>

<p>The provided <code>.env.example</code> uses SQLite by default.</p>

<p>If the SQLite database file does not exist, create it:</p>

<pre><code>touch database/database.sqlite</code></pre>

<p>Run database migrations:</p>

<pre><code>php artisan migrate</code></pre>

<p><strong>Note:</strong> If you prefer MySQL or MariaDB, update the database configuration in your <code>.env</code> file before running migrations.</p>

<h3>Step 6: Install Frontend Dependencies</h3>

<pre><code>npm install
npm run build</code></pre>

<h3>Step 7: Start the Laravel Development Server</h3>

<pre><code>php artisan serve</code></pre>

<h3>Step 8: Open the Application</h3>

<p>Visit the following URL in your browser:</p>

<p><a href="http://127.0.0.1:8000">http://127.0.0.1:8000</a></p>

<h2>🚀 Future Enhancements</h2>

<ul>
  <li>Automated appointment notifications and reminders.</li>
  <li>Online payment gateway integration.</li>
  <li>Enhanced appointment conflict detection.</li>
  <li>Advanced reporting and analytics.</li>
  <li>Improved role-based access control.</li>
</ul>

<h2>👩‍💻 Author</h2>

<p><strong>Your Name</strong></p>

<ul>
  <li>GitHub: <a href="YOUR_GITHUB_PROFILE_URL">Your GitHub Profile</a></li>
</ul>

<hr>

<p align="center">
  <strong>Dental Appointment Management System</strong><br>
  Developed using Laravel and PHP.
</p>
