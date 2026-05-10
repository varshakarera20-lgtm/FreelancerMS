# Freelancer Management System

> A Java OOP desktop application to manage freelancers and their assigned projects.
> Built using Java Swing GUI, MySQL database, and JDBC connectivity.

---

Group Members

| Name | Student ID |
| Kishor Kumar | 023-25-0055 |
| Varsha Karera | 023-25-0116 |

- **Course:** Database Management System
- **Section:** D
- **Instructor:** sir saif hassan
- **Submission Date:** May 10, 2026

---

Project Purpose

The Freelancer Management System is a desktop application that helps an admin
manage freelancer records and project assignments in a structured and organized
way. It demonstrates core OOP concepts (encapsulation, classes), relational
database design (primary keys, foreign keys), JDBC connectivity, and Java Swing
graphical user interface development.

---

Features

- Admin login with database verification
- Add new freelancer (Name, Email, Skill)
- View all freelancers in a table
- Add project and assign to a freelancer
- View all projects with freelancer names
- Delete a freelancer with confirmation dialog

---

Project Structure

 Requirements

- Java JDK 8 or higher
- MySQL Server 8.0 (via XAMPP or MySQL Workbench)
- MySQL Connector JAR: `mysql-connector-j-8.0.33.jar`
- IDE: IntelliJ IDEA / Eclipse / NetBeans

---

 Database Setup (Do This First!)

1. Open **MySQL Workbench** or **phpMyAdmin**
2. Open the file `database.sql` from this project
3. Run the entire script
4. It will create:
   - Database: `freelancer_db`
   - Tables: `admin`, `freelancers`, `projects`
   - Default admin login: `admin` / `admin123`

---

 How to Run

### Step 1 — Set up the database
Run `database.sql` in MySQL Workbench as described above.

### Step 2 — Open project in IntelliJ IDEA
- Create a new Java project
- Copy all `.java` files into a package named `MyApp` under `src/`

### Step 3 — Add MySQL Connector JAR
- Download from: https://dev.mysql.com/downloads/connector/j/
- IntelliJ: `File → Project Structure → Libraries → + → Add JAR`

### Step 4 — Update DB password
Open `src/MyApp/DBConnection.java` and set your MySQL password:
```java
private static final String PASSWORD = "your_password_here";
```

### Step 5 — Run the project
- Right-click `Main.java` → **Run 'Main.main()'**
- Login with: `admin` / `admin123`

---

Login Credentials

| Username | Password  |
| admin    | admin123  |
---
 OOP Concepts Used
| Concept | Where Applied |
| Classes | `Freelancer`, `Project`, `Admin` model classes |
| Encapsulation | All private fields + public getters/setters |
| Objects | Instances created in DAO and GUI classes |
| Methods | `addFreelancer()`, `getAllFreelancers()`, `deleteFreelancer()` |
| Separation of Concerns | Model / DAO / GUI layers |

---

 Database Design

| Table | Primary Key | Foreign Key |
| admin | username | — |
| freelancers | id (AUTO_INCREMENT) | — |
| projects | id (AUTO_INCREMENT) | freelancer_id → freelancers(id) |


github readme file link
|repo:varshakarera20-lgtm/FreelancerMS |

youtube video link
|https://youtu.be/APT2sJTb8Hg|
