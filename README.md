A Hotel Management System built using Spring Boot (Java) for the backend and React.js for the frontend.
This project automates hotel operations like room booking, billing, customer management, and reporting — providing a complete digital solution for hotel administration.
Features
-> User authentication (Admin & Staff login).
-> Add, update, and manage rooms.
-> Handle bookings, check-ins, and check-outs.
-> Manage customer and staff details.
-> Automated billing and report generation.
-> Responsive web interface using React.js.
-> RESTful API integration between frontend and backend.

Technologies Used
Backend (Java)
Language: Java (JDK 17 or above)
Framework: Spring Boot
Database: MySQL
ORM: Spring Data JPA / Hibernate
Security: Spring Security (JWT-based login optional)
Build Tool: Maven or Gradle

Frontend (React.js)
Framework: React 18+
UI Library: Material-UI / Bootstrap
HTTP Client: Axios (for API calls)
State Management: React Hooks / Context API

Database Setup

1)Install and run MySQL.

2)Create a database named hoteldb.

3)Add your MySQL credentials in application.properties:
code - 
spring.datasource.url=jdbc:mysql://localhost:3306/hoteldb
spring.datasource.username=root
spring.datasource.password=your_password
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true

Backend Setup (Spring Boot)
Clone the repository:
git clone https://github.com/your-username/hotel-management-fullstack.git
Navigate to the backend folder:
cd backend
Run the application:
mvn spring-boot:run
The backend will start on http://localhost:8080.

Project Modules
1) Login & Authentication Module
2) Room Management Module
3) Customer Management Module
4) Booking & Reservation Module
5) Billing and Payment Module
6) Report Generation Module
7) Admin Dashboard.

Author

Harini S.
Java Full Stack Developer | Learner
harini.triumph@gmail.com
