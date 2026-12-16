<h1 align="center">🏥 Hospital Management System</h1>

<p align="center"><b>Doctor appointment web app with admin, doctor and patient panels.</b></p>

<p align="center">
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![JSP/Servlet](https://img.shields.io/badge/JSP/Servlet-F89820?style=for-the-badge&logo=jakartaee&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white)
</p>

---

## 📌 Overview

A Java web application (Servlets, JSP, JDBC, MySQL) where patients book appointments, doctors manage them, and an admin manages doctors and specialists.

## ✨ Features

- **Admin:** login, add, edit and delete doctors, add specialists
- **Doctor:** login, view appointments, update status, edit profile, change password
- **Patient:** register, login, book appointment, view status, change password
- DAO pattern: `DoctorDao`, `UserDao`, `AppointmentDao`, `SpecialistDao`
- JSP views with shared navbar and footer

## 📁 Structure

```text
src/main/
├── java/
│   ├── com/entity/   # Doctor, User, Appointment, Specalist
│   ├── com/dao/      # database access
│   ├── com/db/       # DBConnect
│   └── com/servlet/  # request handling
└── webapp/           # JSP pages (admin, doctor, user)
```

## 🚀 Getting Started

1. Create a MySQL database and the tables used in `src/main/java/com/dao`.
2. Update the connection details in `DBConnect.java`.
3. Build and deploy:
```bash
mvn clean package
```
Deploy the WAR to Apache Tomcat and open `http://localhost:8080/<app-name>/`.

---

## 📝 Original notes and screenshots

![Home page](https://github.com/user-attachments/assets/f952f068-ea24-453b-8781-b7b05dfa110f)
![Home page 2](https://github.com/user-attachments/assets/c4452dac-138e-48bd-ba71-05dadcfd5641)
![Doctor Add](https://github.com/user-attachments/assets/b95b1fb2-80fd-4da3-8962-4a70697e572d)
![Database](https://github.com/user-attachments/assets/51e010dd-9815-4f22-ab53-0974e3499009)
![Admin DashBord](https://github.com/user-attachments/assets/be0494e1-3c49-4211-b52e-71e50c98259b)
![Add Specialist ](https://github.com/user-attachments/assets/2822efab-c187-4d2e-898f-2eca2f43e35a)
![View Doctor](https://github.com/user-attachments/assets/afa05e98-5c13-42b4-af23-e3c9b3456484)
![User view Appointment](https://github.com/user-attachments/assets/714f8eb6-646e-4a1a-80d2-37b704689216)
![User Page](https://github.com/user-attachments/assets/1a26f785-56ff-4c42-ac6e-b35b464cb513)
![user login](https://github.com/user-attachments/assets/b1987982-4684-40b1-8bc9-a8285ba07aa4)
![User Appointment Add](https://github.com/user-attachments/assets/d516133d-6b2d-47db-a332-d0a460528e20)
![Edit profile ](https://github.com/user-attachments/assets/612609b8-81c8-41f6-86bb-ede900cf3114)
![code](https://github.com/user-attachments/assets/c5e22dd5-25c7-408a-bad9-a4ac57cee8a1)

---

## 👨‍💻 Author

**Rishi Singh** · Full Stack Developer with AI
[GitHub](https://github.com/Rishisingh96) · [LinkedIn](https://www.linkedin.com/in/rishi-singh-in) · [Portfolio](https://rishi-singh-portfolio.vercel.app)
