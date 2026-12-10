# 👨‍💼 Employee Management System

A Full Stack Employee Management System developed using Java, Spring Boot, Spring Security, Spring Data JPA, Thymeleaf, MySQL, HTML, CSS, and JavaScript. The application provides secure authentication and complete employee management with CRUD functionality through a responsive web interface.

## 🚀 Features

- 🔐 Secure login and authentication using Spring Security
- 🔒 Role-based access control (Admin: add, edit and delete employees | User: view only)
- 👨‍💼 Employee CRUD operations (Create, Read, Update, Delete)
- 🔍 Search employees by name or department
- 📊 Dashboard with employee statistics
- 🏢 Department-wise employee management
- 📱 Responsive UI using Thymeleaf, HTML, CSS and JavaScript
- 🗄️ MySQL database integration with Spring Data JPA
- ✅ Form validation

## 🛠️ Tech Stack

**Backend**
- Java 21
- Spring Boot
- Spring Security
- Spring Data JPA
- Maven

**Frontend**
- Thymeleaf
- HTML5
- CSS3
- JavaScript

**Database**
- MySQL

**Tools**
- VS Code
- Git and GitHub
- Postman

## 📸 Screenshots

### Login Page
screenshots/Employee_list.png

### Dashboard
screenshots/Dashboard.png

### Employee List
screenshots/Analisis_report.png

### Add Employee
screenshots/Add_employee.png
## 📂 Project Structure

```
Employee-Management-System
│
├── src
│   ├── main
│   │   ├── java/com/empmanagement
│   │   │   ├── controller    → handles web requests
│   │   │   ├── service       → business logic
│   │   │   ├── repository    → database access (JPA)
│   │   │   ├── model         → entity classes
│   │   │   └── config        → security configuration
│   │   └── resources
│   │       ├── templates     → Thymeleaf pages
│   │       ├── static        → CSS, JS
│   │       └── application.properties
│
├── screenshots
├── pom.xml
├── README.md
└── .gitignore
```

## ⚙️ Installation

**Prerequisites:** Java 21, Maven, MySQL

**1. Clone the repository**

```
git clone https://github.com/adiid2395-ctrl/Employee-Management-System.git
cd Employee-Management-System
```

**2. Create the database in MySQL**

```
CREATE DATABASE employee_db;
```

**3. Configure `application.properties`**

```
spring.datasource.url=jdbc:mysql://localhost:3306/employee_db
spring.datasource.username=root
spring.datasource.password=your_password

spring.jpa.hibernate.ddl-auto=update
```

**4. Run the project**

```
mvn spring-boot:run
```

**5. Open in browser**

```
http://localhost:8080
```

**Demo login:** `admin` / `admin`

## 📌 Main Modules

- Authentication
- Dashboard
- Employee Management
- Department Management
- Search Employees
- Update and Delete Employee
- Profile Management

## 🔮 Future Enhancements

- REST API integration with JWT authentication
- Unit testing with JUnit and Mockito
- Docker support and cloud deployment
- Employee attendance and leave management
- Payroll management
- Email notifications

## 👨‍💻 Author

**Aditya Kumar Dwivedi**
Java Full Stack Developer

- 📧 Email: adiid2395@gmail.com
- 💼 LinkedIn: www.linkedin.com/in/aditya-kumar-dwivedi
