# 💼 CareerConnect — Full Stack Job Portal

> A modern Job Portal application built with ☕ Java, Spring Boot, PostgreSQL, and REST APIs to connect job seekers with employers through a secure and scalable platform.

Hi! 👩‍💻 I'm **Deepika Rai**, an aspiring **Java Full Stack Developer** passionate about building scalable and user-centric applications.

**CareerConnect** is a full-stack job portal designed to streamline the recruitment process by allowing employers to post jobs and candidates to search and apply for opportunities. The project follows a layered architecture, RESTful API design, and clean coding practices using Spring Boot.

---

# ✨ Project Overview

CareerConnect provides a centralized platform where recruiters can manage job postings and applicants, while candidates can explore opportunities, submit applications, and track their job status.

The project demonstrates enterprise-level backend development using Spring Boot with secure authentication, database management, and scalable REST APIs.

---

# 🚀 Features

### 👤 Candidate
- Register & Login
- View Available Jobs
- Search Jobs
- Apply for Jobs
- View Applied Jobs
- Manage Profile

### 🏢 Recruiter
- Register & Login
- Post New Jobs
- Edit Job Listings
- Delete Jobs
- View Applicants

### 👨‍💼 Admin
- Manage Users
- Manage Job Posts
- Monitor Platform Activities

---

# 🛠 Tech Stack

| Layer | Technologies |
|--------|--------------|
| Language | Java 17 |
| Backend | Spring Boot |
| Security | Spring Security, JWT Authentication |
| Database | PostgreSQL |
| ORM | Spring Data JPA, Hibernate |
| Build Tool | Maven |
| API Testing | Postman |
| Version Control | Git & GitHub |

---

# 📂 Project Structure

```
CareerConnect/
│
├── controller/
├── service/
├── repository/
├── entity/
├── dto/
├── security/
├── config/
├── exception/
├── resources/
│   ├── application.properties
│   └── data.sql
│
└── pom.xml
```

---

# ⚙️ Getting Started

## Clone Repository

```bash
git clone https://github.com/your-username/CareerConnect.git
```

---

## Configure Database

Create a PostgreSQL database.

```sql
CREATE DATABASE careerconnect;
```

Update your `application.properties`

```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/careerconnect
spring.datasource.username=postgres
spring.datasource.password=your_password

spring.jpa.hibernate.ddl-auto=update
```

---

## Run Application

```bash
mvn spring-boot:run
```

Server starts at

```
http://localhost:8080
```

---

# 📡 REST APIs

### Authentication

- POST `/api/auth/register`
- POST `/api/auth/login`

### Jobs

- GET `/api/jobs`
- GET `/api/jobs/{id}`
- POST `/api/jobs`
- PUT `/api/jobs/{id}`
- DELETE `/api/jobs/{id}`

### Applications

- POST `/api/applications`
- GET `/api/applications`
- GET `/api/applications/{id}`

---

# 🗄 Database

Main Entities

- User
- Recruiter
- Candidate
- Job
- Job Application

---

# 🔐 Security

- JWT Authentication
- Role-Based Authorization
- Password Encryption
- Secure REST APIs

---

# 🌟 Highlights

- Clean Layered Architecture
- RESTful API Design
- Spring Security Integration
- PostgreSQL Database
- Exception Handling
- Scalable Backend Structure
- Maven Build Management

---

# 🚀 Future Enhancements

- 📄 Resume Upload
- 📧 Email Notifications
- ⭐ Saved Jobs
- 🔍 Advanced Job Filters
- 📍 Location-Based Search
- 📊 Recruiter Dashboard
- ❤️ Wishlist
- 📝 Interview Scheduling
- ☁️ Docker Deployment
- 🚀 CI/CD Pipeline

---

# 👩‍💻 About Me

## Deepika Rai

💜 Aspiring Java Full Stack Developer

I enjoy building scalable backend systems using Java and Spring Boot while continuously exploring modern software development practices. I'm passionate about learning new technologies and solving real-world problems through software.

---


⭐ If you found this project useful, feel free to give it a **Star**!