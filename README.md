# DESIGN AND IMPLEMENTATION OF A COMPUTER TRAINING CENTER MANAGEMENT SYSTEM

## Capstone Project – Operating Systems (CSA0409)

A centralized, database-driven web application designed to automate and simplify the daily operations of a computer training center. The system manages student admissions, faculty details, courses, batches, attendance, fee payments, and examination results through a secure platform.

---

## Project Information

| Details | Information |
|---|---|
| Project Title | Computer Training Center Management System |
| Course Code | CSA0409 |
| Subject | Operating Systems |
| Degree | Bachelor of Technology |
| Department | Computer Science and Engineering |
| Institution | SIMATS Engineering |
| University | Saveetha Institute of Medical and Technical Sciences |
| Academic Year | 2026 |
| Supervisor | Dr. Sundar Rajan S |

## Team Members

| S.No | Student Name | Register Number |
|---|---|---|
| 1 | K. Nikhil | 192525307 |
| 2 | K. Jaya Venkata Sai | 192525182 |
| 3 | G. Koushik | 192524238 |

---

## 1. Introduction

Most computer training centers manage their daily activities using manual registers, spreadsheets, and paper-based records. These traditional methods make it difficult to maintain student information, monitor attendance, manage fees, and organize course schedules.

The Computer Training Center Management System provides a centralized digital platform that automates these activities. It connects administrators, faculty members, and students through a common database with secure, role-based access.

The main objective is to improve operational efficiency, reduce paperwork, minimize human errors, and provide reliable information management.

## 2. Project Objectives

- Automate student registration and admission.
- Maintain student and faculty information.
- Manage courses and training batches.
- Simplify faculty assignment and class scheduling.
- Record and monitor student attendance.
- Manage fee payments and outstanding balances.
- Maintain examination marks and results.
- Provide secure login and role-based access.
- Apply Operating System concepts to a real-world application.

## 3. System Modules

### Admin Module
- Add, update, and delete student records.
- Manage faculty information.
- Create and manage training courses.
- Allocate faculty to courses and batches.
- Manage classroom and batch schedules.
- Monitor fees, attendance, and institute activities.

### Student Module
- Register and update personal details.
- View available training courses.
- Enrol in courses.
- Check class schedules and faculty details.
- View attendance and course progress.
- Check fee status and examination results.

### Faculty Module
- View assigned courses and batches.
- Record and update student attendance.
- Enter examination marks.
- Upload study materials.
- View classroom schedules.
- Monitor student performance and progress.

## 4. System Architecture

The application follows a three-tier architecture:

1. **Presentation Layer:** HTML, CSS, and JavaScript provide the user interface.
2. **Application Layer:** Java/Python handles business logic, authentication, and request processing.
3. **Database Layer:** MySQL stores and manages student, faculty, course, attendance, fee, and examination records.

All three modules communicate through a centralized authentication and application layer.

## 5. Technologies Used

| Technology | Purpose |
|---|---|
| Java / Python | Backend application logic |
| HTML5 | Web page structure |
| CSS3 | Styling and layout |
| JavaScript | Frontend functionality |
| MySQL | Database management |
| JSP / Servlets or Flask / Django | Backend framework |
| VS Code / IntelliJ IDEA / Eclipse | Development environment |

*The final implementation should use one selected backend language and framework.*

## 6. Operating System Concepts Applied

- **Process Management:** Handles multiple user requests simultaneously.
- **File Management:** Organizes and maintains persistent application data.
- **User Authentication:** Verifies user identity before granting access.
- **Resource Management:** Manages shared resources and database connections.
- **Concurrency Control:** Helps maintain data consistency during simultaneous operations.
- **Access Control:** Restricts operations based on administrator, faculty, and student roles.

## 7. Database Design

The system uses a centralized MySQL database containing the following major tables:

- Students
- Faculty
- Courses
- Batches
- Attendance
- Fees
- Examinations
- Users

Foreign-key relationships maintain consistency between related records and reduce unnecessary data duplication.

## 8. Key Features

- Centralized data management.
- Secure user authentication.
- Role-based dashboards.
- Student admission and registration.
- Course and batch management.
- Attendance tracking.
- Fee management.
- Examination and result management.
- Faculty and student record management.
- Centralized reporting.

## 9. Project Folder Structure

```text
Computer-Training-Center-Management-System/
│
├── README.md
│
├── frontend/
│   ├── index.html
│   ├── login.html
│   ├── admin.html
│   ├── student.html
│   ├── faculty.html
│   ├── css/
│   │   └── style.css
│   └── js/
│       └── script.js
│
├── backend/
│   ├── authentication/
│   ├── admin/
│   ├── student/
│   ├── faculty/
│   └── database/
│
├── database/
│   └── schema.sql
│
├── screenshots/
│   ├── admin-dashboard.png
│   ├── student-dashboard.png
│   └── faculty-dashboard.png
│
├── documentation/
│   └── project-report.pdf
│
└── tests/
    └── test-cases.md
```

*This is the suggested repository structure. Update it to match the actual project files.*

## 10. Installation and Execution

### Prerequisites

- Java JDK or Python
- MySQL Server
- Visual Studio Code / IntelliJ IDEA / Eclipse
- Required backend framework
- Web browser

### Steps to Run

1. Clone or download the project repository.
2. Open the project folder in Visual Studio Code.
3. Install the required programming language and dependencies.
4. Start the MySQL server.
5. Create a database for the project.
6. Import the `schema.sql` file.
7. Configure the database connection in the backend.
8. Start the backend application.
9. Open the application in a web browser.
10. Log in using the appropriate user account.

*Database credentials and sample login details should be configured locally and should not be uploaded to GitHub.*

## 11. Testing and Verification

The following test cases are considered for evaluating the system:

| Test Case | Expected Result |
|---|---|
| Admin login | Admin dashboard opens |
| Student registration | Student details are saved |
| Course management | Course records are updated |
| Faculty assignment | Faculty is assigned to a batch |
| Attendance recording | Attendance is stored correctly |
| Fee management | Payment and balance are displayed |
| Result management | Examination results are accessible |
| Role-based authentication | Unauthorized access is denied |
| Concurrent updates | Data consistency is maintained |

## 12. Advantages

- Reduces manual paperwork.
- Saves administrative time.
- Improves record accuracy.
- Provides centralized information.
- Makes student progress monitoring easier.
- Improves communication between students and faculty.
- Protects information through role-based access.

## 13. Future Enhancements

- Android and iOS mobile application.
- Online fee payments through UPI and banking services.
- Biometric or facial recognition attendance.
- SMS and email notifications.
- AI-based student performance analysis.
- Online examinations and certificate generation.
- Cloud-based storage and backup.
- Multi-branch training center management.

## 14. Project Outcomes

The proposed system demonstrates how a centralized software application can improve the management of a computer training center. It combines database management, authentication, process handling, and concurrency control to provide a more organized and reliable alternative to manual record-keeping.

## 15. References

1. Silberschatz, A., Galvin, P. B., and Gagne, G. *Operating System Concepts*, 10th Edition, Wiley, 2018.
2. Tanenbaum, A. S., and Bos, H. *Modern Operating Systems*, 4th Edition, Pearson, 2014.
3. Elmasri, R., and Navathe, S. B. *Fundamentals of Database Systems*, 7th Edition, Pearson, 2015.
4. Connolly, T., and Begg, C. *Database Systems: A Practical Approach to Design, Implementation, and Management*, 6th Edition, Pearson, 2014.

---

## Developed By

**K. Nikhil (192525307)**  
**K. Jaya Venkata Sai (192525182)**  
**G. Koushik (192524238)**

Department of Computer Science and Engineering  
SIMATS Engineering  
Saveetha Institute of Medical and Technical Sciences  
Chennai – 602105

**Academic Year: 2026**

