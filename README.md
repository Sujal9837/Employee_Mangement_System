# 👥 Employee Management System

<div align="center">

![Java](https://img.shields.io/badge/Java-17-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.2.x-6DB33F?style=for-the-badge&logo=spring-boot&logoColor=white)
![React](https://img.shields.io/badge/React-18.x-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![MySQL](https://img.shields.io/badge/MySQL-8.0-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

A full-stack **Employee Management System** built with **Spring Boot** (REST API) and **React** (Frontend), enabling seamless CRUD operations on employee data with a clean, responsive UI.

**[🚀 Live Demo](https://github.com/yourusername/employee-management-system)** &nbsp;|&nbsp; **[📂 Backend Repo](https://github.com/yourusername/ems-backend)** &nbsp;|&nbsp; **[📂 Frontend Repo](https://github.com/yourusername/ems-frontend)**

![App Screenshot](https://via.placeholder.com/900x450.png?text=Employee+Management+System+Screenshot)

</div>

---

## 📋 Table of Contents

- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [Getting Started](#-getting-started)
  - [Prerequisites](#prerequisites)
  - [Backend Setup](#backend-setup)
  - [Frontend Setup](#frontend-setup)
- [API Endpoints](#-api-endpoints)
- [Screenshots](#-screenshots)
- [Contributing](#-contributing)
- [License](#-license)

---

## ✨ Features

- 📋 **List all employees** with pagination and sorting
- ➕ **Add new employees** via a validated form
- ✏️ **Edit employee** details in real time
- 🗑️ **Delete employees** with confirmation dialog
- 🔍 **Search employees** by name, department, or email
- 📱 **Responsive UI** — works on desktop, tablet, and mobile
- 🔒 **Input validation** on both client and server side
- 🌐 **RESTful API** with proper HTTP status codes and error handling

---

## 🛠 Tech Stack

### Backend
| Technology | Version | Purpose |
|------------|---------|---------|
| Java | 17 | Core language |
| Spring Boot | 3.2.x | Application framework |
| Spring Data JPA | 3.2.x | ORM & database abstraction |
| Spring Web | 3.2.x | REST API |
| MySQL | 8.0 | Relational database |
| Lombok | Latest | Boilerplate reduction |
| Maven | 3.9+ | Dependency management |

### Frontend
| Technology | Version | Purpose |
|------------|---------|---------|
| React | 18.x | UI library |
| React Router DOM | 6.x | Client-side routing |
| Axios | 1.x | HTTP client |
| Bootstrap | 5.x | Styling & layout |
| React Hook Form | 7.x | Form management & validation |

---

## 📁 Project Structure

```
employee-management-system/
│
├── ems-backend/                    # Spring Boot Backend
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/ems/
│   │   │   │   ├── controller/
│   │   │   │   │   └── EmployeeController.java
│   │   │   │   ├── service/
│   │   │   │   │   ├── EmployeeService.java
│   │   │   │   │   └── impl/
│   │   │   │   │       └── EmployeeServiceImpl.java
│   │   │   │   ├── repository/
│   │   │   │   │   └── EmployeeRepository.java
│   │   │   │   ├── model/
│   │   │   │   │   └── Employee.java
│   │   │   │   ├── dto/
│   │   │   │   │   └── EmployeeDto.java
│   │   │   │   ├── exception/
│   │   │   │   │   ├── ResourceNotFoundException.java
│   │   │   │   │   └── GlobalExceptionHandler.java
│   │   │   │   └── EmsBackendApplication.java
│   │   │   └── resources/
│   │   │       └── application.properties
│   │   └── test/
│   └── pom.xml
│
└── ems-frontend/                   # React Frontend
    ├── public/
    ├── src/
    │   ├── components/
    │   │   ├── EmployeeList.jsx
    │   │   ├── EmployeeForm.jsx
    │   │   ├── EmployeeCard.jsx
    │   │   └── Navbar.jsx
    │   ├── services/
    │   │   └── EmployeeService.js
    │   ├── pages/
    │   │   ├── Home.jsx
    │   │   ├── AddEmployee.jsx
    │   │   └── EditEmployee.jsx
    │   ├── App.jsx
    │   └── main.jsx
    ├── package.json
    └── vite.config.js
```

---

## 🚀 Getting Started

### Prerequisites

Make sure you have the following installed:

- [Java 17+](https://adoptium.net/)
- [Maven 3.9+](https://maven.apache.org/)
- [Node.js 18+](https://nodejs.org/)
- [MySQL 8.0+](https://www.mysql.com/)
- [Git](https://git-scm.com/)

---

### Backend Setup

**1. Clone the repository**

```bash
git clone https://github.com/yourusername/employee-management-system.git
cd employee-management-system/ems-backend
```

**2. Create the MySQL database**

```sql
CREATE DATABASE employee_management_db;
```

**3. Configure `application.properties`**

```properties
# src/main/resources/application.properties

spring.datasource.url=jdbc:mysql://localhost:3306/employee_management_db
spring.datasource.username=your_mysql_username
spring.datasource.password=your_mysql_password
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.MySQLDialect

server.port=8080
```

**4. Build and run the backend**

```bash
mvn clean install
mvn spring-boot:run
```

The backend will start at: `http://localhost:8080`

---

### Frontend Setup

**1. Navigate to the frontend directory**

```bash
cd ../ems-frontend
```

**2. Install dependencies**

```bash
npm install
```

**3. Configure the API base URL**

In `src/services/EmployeeService.js`, update the base URL if needed:

```javascript
const BASE_URL = "http://localhost:8080/api/employees";
```

**4. Start the development server**

```bash
npm run dev
```

The frontend will start at: `http://localhost:5173`

---

## 📡 API Endpoints

Base URL: `http://localhost:8080/api`

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/employees` | Get all employees |
| `GET` | `/employees/{id}` | Get employee by ID |
| `POST` | `/employees` | Create a new employee |
| `PUT` | `/employees/{id}` | Update an employee |
| `DELETE` | `/employees/{id}` | Delete an employee |

### Sample Request — Create Employee

```http
POST /api/employees
Content-Type: application/json

{
  "firstName": "Jane",
  "lastName": "Doe",
  "email": "jane.doe@example.com",
  "department": "Engineering",
  "salary": 75000
}
```

### Sample Response

```json
{
  "id": 1,
  "firstName": "Jane",
  "lastName": "Doe",
  "email": "jane.doe@example.com",
  "department": "Engineering",
  "salary": 75000
}
```

---

## 🖼 Screenshots

| Page | Preview |
|------|---------|
| Employee List | ![List](https://via.placeholder.com/600x300.png?text=Employee+List+Page) |
| Add Employee | ![Add](https://via.placeholder.com/600x300.png?text=Add+Employee+Form) |
| Edit Employee | ![Edit](https://via.placeholder.com/600x300.png?text=Edit+Employee+Form) |

---

## 🤝 Contributing

Contributions are welcome! Here's how to get started:

1. **Fork** the repository
2. **Create** a feature branch: `git checkout -b feature/your-feature-name`
3. **Commit** your changes: `git commit -m 'Add some feature'`
4. **Push** to the branch: `git push origin feature/your-feature-name`
5. **Open** a Pull Request

Please make sure your code follows the existing style and includes appropriate tests.

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

---

<div align="center">

Made with ❤️ using Spring Boot & React

⭐ **Star this repo if you found it helpful!**

</div>
