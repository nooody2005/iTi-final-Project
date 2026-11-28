
# 🎓 Online Courses Platform

A **Full Stack Online Courses Platform** developed using **PHP and Laravel** as the final team project of the **ITI PHP Full Stack Web Development Training Program**.

The platform provides an online learning environment where students can register, explore available courses, enroll in courses, and access their learning materials.

Administrators can manage users, create and manage courses, upload educational content and videos, and control the platform through a dedicated admin dashboard.

The project was developed collaboratively as a team, covering both frontend and backend development.

---

## ✨ Features

### 🔐 Authentication & User Management

- User registration and login.
- User logout and session management.
- Secure password hashing.
- Password reset functionality.
- Email verification.
- Role-based access for Admin and User.
- Protected routes using authentication and role middleware.

### 👨‍💼 Admin Dashboard

- Dedicated admin dashboard.
- View registered users.
- Manage available courses.
- Add new courses.
- Edit course information.
- Delete courses.
- Upload course images.
- Manage course content and educational materials.
- Upload and manage course videos.

### 📚 Course Management

- Display available courses.
- View course details.
- Create and update courses.
- Upload course images.
- Organize educational content within courses.
- Associate course materials with their corresponding courses.

### 🎬 Course Content & Video Management

- Upload educational videos and other course materials.
- Store uploaded files on the server.
- Save file paths and related information in the database.
- Associate uploaded content with specific courses.
- Organize videos using video order.
- Display course content dynamically on course pages.
- Allow enrolled students to access their course materials.

### 👨‍🎓 Student Features

- Create a personal account.
- Browse available courses.
- Enroll in courses.
- View enrolled courses through the **My Learning** page.
- Access course details and learning materials.
- Watch course videos.
- Manage personal profile information.
- Update account settings.

---

## 🛠️ Technologies & Tools

| Technology | Description |
|---|---|
| 🐘 **PHP** | Backend Programming Language |
| ⚙️ **Laravel** | PHP Web Framework |
| 🗄️ **SQL Database** | Relational Database |
| 🌐 **HTML5** | Web Page Structure |
| 🎨 **CSS3** | Styling |
| ⚡ **JavaScript** | Frontend Interactions |
| 💨 **Tailwind CSS** | CSS Framework |
| 📦 **Composer** | PHP Dependency Management |
| 🚀 **Vite** | Frontend Asset Build Tool |
| 🔑 **Laravel Breeze** | Authentication Scaffolding |

---

## 🏗️ Backend Concepts

- **MVC Architecture** – Model-View-Controller.
- **Routing & Controllers** – Handling application requests.
- **Eloquent ORM** – Managing database records.
- **Database Migrations** – Managing database structure.
- **Database Relationships** – One-to-Many and Many-to-Many relationships.
- **Authentication** – User authentication using Laravel Breeze.
- **Authorization** – Role-based access control.
- **Custom Middleware** – Protecting routes based on user roles.
- **Form Validation** – Validating user input.
- **CRUD Operations** – Managing courses and their information.
- **File Upload & Storage** – Uploading and storing course materials and videos on the server.
- **Dynamic Content Display** – Displaying course materials and videos dynamically.
- **Session Management** – Managing authenticated user sessions.

---

## 📂 Main Project Components

| Component | Responsibility |
|---|---|
| `AdminController` | Admin dashboard and user-related operations |
| `CourseController` | Course management and course content |
| `EnrollmentController` | Handling student course enrollment |
| `MyLearningController` | Displaying courses enrolled by students |
| `HomeController` | Homepage and user dashboard |
| `ProfileController` | Managing user profile information |
| `SettingsController` | Managing account settings |
| `Course` Model | Course data and relationships |
| `Enrollment` Model | Connecting users with enrolled courses |
| `User` Model | User information, roles, and relationships |
| `Video` Model | Course video information and relationships |
| `RoleMiddleware` | Controlling access based on user roles |
| `PreventBackHistory` Middleware | Handling browser back-history behavior |

---

## 🔗 Database Relationships

The platform uses Eloquent ORM to manage relationships between its main entities:

- **Course → Videos:** One-to-Many relationship.
- **User → Enrollments:** One-to-Many relationship.
- **Course → Enrollments:** One-to-Many relationship.
- **User ↔ Courses:** Many-to-Many relationship through the `enrollments` pivot table.

These relationships allow students to enroll in courses and access the learning content associated with each course.

---

## 🎯 What I Learned

- Developing a complete Full Stack web application using Laravel.
- Working collaboratively as part of a development team.
- Implementing authentication using Laravel Breeze.
- Applying role-based authorization using custom middleware.
- Building admin dashboards and management features.
- Implementing course management and student enrollment.
- Designing and managing database relationships.
- Working with Eloquent ORM and CRUD operations.
- Handling video and other file uploads.
- Managing server-side file storage.
- Displaying dynamic course content.
- Integrating frontend functionality with backend logic.

---

## 📌 Project Information

- 🏫 **Training:** ITI - PHP Full Stack Web Development.
- 👥 **Development:** Team Project.
- 💻 **Backend:** PHP & Laravel.
- 🎨 **Frontend:** HTML, CSS, JavaScript & Tailwind CSS.
- 🔑 **Authentication:** Laravel Breeze.
- 🌐 **Project Type:** Full Stack Online Learning Platform.
- 🏆 **Project Stage:** Final Training Project.

---

<p align="center">
  ⭐ Developed collaboratively as our ITI Final Project.
</p>
