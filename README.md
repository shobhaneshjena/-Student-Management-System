# 📚 Student Management System

A **Java Swing-based desktop application** for managing student records with full CRUD operations using **JDBC** for database connectivity.

---

## 🚀 Features

* 🔐 **Login System**

  * Secure entry point via `LoginPage`

* ➕ **Add Student**

  * Insert new student records into the database

* 🗑️ **Delete Student**

  * Remove student records using identifiers

* ✏️ **Update Student**

  * Modify existing student details

* 📋 **View All Students**

  * Display all student records in a structured format

* 🏠 **Home Dashboard**

  * Central navigation hub for all operations

---

## 🛠️ Tech Stack

* **Language:** Java
* **UI Framework:** Swing (Java GUI)
* **Database Connectivity:** JDBC
* **IDE Support:** Eclipse (based on `.project` and `.classpath`)

---

## 📁 Project Structure

```
Student-Management-System/
│
├── src/
│   ├── pages/
│   │   ├── LoginPage.java
│   │   ├── HomePage.java
│   │   ├── AddStudentPage.java
│   │   ├── DeleteStudentPage.java
│   │   ├── UpdateStudentPage.java
│   │   ├── ViewAllStudents.java
│   │   └── Main.java
│   │
│   ├── runnable/
│   │   └── Main.java   <-- Entry point
│   │
│   └── module-info.java
│
├── bin/                <-- Compiled class files
├── .settings/          <-- IDE configurations
├── info.txt            <-- Tech stack info
└── .git/               <-- Version control
```

---

## ▶️ How to Run

### 1. Clone the Repository

```bash
git clone <your-repo-url>
```

### 2. Open in IDE

* Import project into **Eclipse** (recommended)

### 3. Configure Database

* Ensure your database is running
* Update JDBC connection details in the code (if required)

### 4. Run the Application

Run the main file:

```java
src/runnable/Main.java
```

This launches the **Login Page**:

```java
LoginPage login = new LoginPage();
login.setVisible(true);
```

---

## 🧩 Modules Overview

| Module            | Description               |
| ----------------- | ------------------------- |
| LoginPage         | Handles authentication UI |
| HomePage          | Main navigation dashboard |
| AddStudentPage    | Add new student records   |
| DeleteStudentPage | Delete student entries    |
| UpdateStudentPage | Edit student details      |
| ViewAllStudents   | Display all students      |

---

## ⚙️ Requirements

* Java JDK 8+
* JDBC Driver (MySQL / PostgreSQL depending on setup)
* Eclipse IDE (or any Java IDE)

---

## 📌 Future Improvements

* Add authentication with roles (Admin/User)
* Improve UI design (JavaFX or modern UI)
* Add search & filtering
* Export data (CSV/PDF)
* Integrate REST API backend

