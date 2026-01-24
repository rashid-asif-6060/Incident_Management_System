 Real-Time Incident Management System

A **Real-Time Incident Management System** built with **PHP, MySQL, HTML, CSS, and JavaScript**. This system allows users to report incidents, track their status in real time, and manage incidents based on user roles such as **Admin**, **Reporter**.

---

## Features

-  **Authentication & Authorization**
  - User registration and login
  - Role-based access (Admin, Reporter, Responder)

-  **Incident Reporting**
  - Report incidents with category, room/location, and description
  - Input validation on both client and server side

-  **Dashboards**
  - **Reporter Dashboard** – create and view reported issues
  - **Admin Dashboard** – manage all incidents and users
  - **Responder Dashboard** – view and respond to assigned incidents

-  **Incident Lifecycle**
  - Status tracking (e.g., reported, in-progress, resolved)
  - Incident status history

-  **Database Transactions**
  - Safe incident creation using MySQL transactions

-  **MVC Architecture**
  - Controllers, Models, and Views are clearly separated

---

##  Tech Stack

- **Backend:** PHP (Procedural + MVC-style structure)
- **Database:** MySQL
- **Frontend:** HTML, CSS, JavaScript
- **Server:** Apache (XAMPP / Docker supported)

---

##  Project Structure

```
Real_Time_Incident_Management_System/
│
├── src/
│   ├── controllers/
│   │   ├── auth/
│   │   ├── validation/
│   │   └── ReporterController.php
│   │
│   ├── models/
│   │   ├── Database.php
│   │   ├── UserModel.php
│   │   └── IncidentModel.php
│   │
│   ├── views/
│   │   ├── auth/
│   │   ├── dashboard/
│   │   └── assets/
│   │       ├── css/
│   │       └── js/
│   │
│   ├── index.php
│   └── photos/
│
├── docker-compose.yml (optional)
├── Dockerfile (optional)
└── README.md
```

---

###  Run the Project (Without Docker)

- Place the project inside `htdocs` (XAMPP)
- Start **Apache** and **MySQL**
- Open in browser:

```
http://localhost/Real_Time_Incident_Management_System/src
```

---

###  Run with Docker

```bash
docker-compose up --build
```

- PHP App: `http://localhost:8080`
- phpMyAdmin: `http://localhost:8081`

---

##  User Roles

- **Admin**
  - View and manage all incidents
  - Assign/respond to incidents

- **Reporter**
  - Report new incidents
  - View own reported incidents

- **Responder**
  - View assigned incidents
  - Update incident status

---

##  Security Notes

- Prepared statements used to prevent SQL Injection
- Server-side validation for authentication and incidents
- Sessions used for user login management

---

##  Future Improvements

- Real-time updates using WebSockets
- Email / notification system
- Advanced filtering and search
- Role management panel

---

##  Academic Context

This project was developed as part of an **academic course project** to demonstrate:

- Web application architecture
- Secure authentication
- Database-driven systems
- Real-world incident workflow management

---

##  Author

RASHID ASIF CHOWDHURY(22-49592-3)
SADIA SULTANA(22-48909-3)


---

##  License

This project is for educational purposes only.


