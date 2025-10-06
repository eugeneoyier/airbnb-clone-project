# Airbnb Clone Project

## 🏠 About the Project

The **Airbnb Clone Project** is a comprehensive full-stack application that replicates the core functionalities of Airbnb — a global booking and property rental platform.
This project focuses on **backend architecture, API development, database design, and security**, simulating a real-world collaborative development environment.
It enables learners to understand **complex system design, scalable architecture**, and **team-based workflows** while applying modern software development best practices.

### 🎯 Project Goals

* Build a scalable, secure, and maintainable backend system.
* Apply real-world team collaboration using GitHub.
* Learn integration of technologies like **Django**, **MySQL**, and **GraphQL**.
* Implement **CI/CD pipelines** for efficient and automated deployment.
* Practice end-to-end project documentation and planning.

---

## 👥 Team Roles

Each role in the project contributes uniquely to ensure smooth collaboration and delivery.

| Role                               | Responsibilities                                                                                                                         |
| ---------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| **Backend Developer**              | Designs and implements RESTful/GraphQL APIs, manages authentication, and integrates database models with the backend framework (Django). |
| **Frontend Developer**             | Builds responsive UI interfaces for users, consumes backend APIs, and ensures smooth user experience and interaction.                    |
| **Database Administrator (DBA)**   | Designs, optimizes, and maintains the relational database schema, ensuring data integrity, indexing, and performance tuning.             |
| **DevOps Engineer**                | Sets up and manages CI/CD pipelines, automates deployments, and maintains Docker containers and production environments.                 |
| **Project Manager / Scrum Master** | Coordinates tasks, manages timelines, and ensures effective communication and alignment across the team.                                 |
| **QA Engineer**                    | Develops and executes test plans, performs integration and API testing, and ensures product quality before release.                      |

---

## 🧰 Technology Stack

| Technology                | Purpose in Project                                                                           |
| ------------------------- | -------------------------------------------------------------------------------------------- |
| **Django**                | Backend web framework for building secure and scalable APIs.                                 |
| **MySQL**                 | Relational database used for storing user, property, booking, and payment data.              |
| **GraphQL**               | API query language enabling efficient and flexible data fetching for the frontend.           |
| **Docker**                | Used to containerize the application for consistent development and deployment environments. |
| **GitHub Actions**        | Automates CI/CD workflows for testing, building, and deploying the application.              |
| **NGINX / Gunicorn**      | Serves as the web server and application server for deployment.                              |
| **JWT (JSON Web Tokens)** | Provides secure user authentication and session management.                                  |

---

## 🗃️ Database Design

The Airbnb Clone relies on a relational database structure with well-defined entities and relationships.

| Entity       | Key Fields                                                         | Relationships                                                                         |
| ------------ | ------------------------------------------------------------------ | ------------------------------------------------------------------------------------- |
| **User**     | `id`, `username`, `email`, `password_hash`, `role`                 | A user can own multiple properties and make multiple bookings.                        |
| **Property** | `id`, `title`, `description`, `price_per_night`, `owner_id`        | Each property belongs to one user (owner) and can have multiple bookings and reviews. |
| **Booking**  | `id`, `user_id`, `property_id`, `check_in`, `check_out`, `status`  | A booking belongs to a user and a property.                                           |
| **Review**   | `id`, `user_id`, `property_id`, `rating`, `comment`, `created_at`  | Each review is linked to a user and a property.                                       |
| **Payment**  | `id`, `booking_id`, `amount`, `payment_status`, `transaction_date` | Each payment is tied to one booking.                                                  |

**Entity Relationships**

* One **User** → Many **Properties**
* One **Property** → Many **Bookings**
* One **Booking** → One **Payment**
* One **Property** → Many **Reviews**

---

## ⚙️ Feature Breakdown

| Feature                 | Description                                                                                             |
| ----------------------- | ------------------------------------------------------------------------------------------------------- |
| **User Management**     | Enables user registration, login, authentication, and profile management.                               |
| **Property Management** | Allows hosts to add, edit, and delete property listings with detailed descriptions, prices, and images. |
| **Booking System**      | Users can search, view availability, and make bookings for listed properties.                           |
| **Review System**       | Users can leave reviews and ratings for properties they’ve booked, improving credibility and feedback.  |
| **Payment Integration** | Secure payment processing for property bookings, ensuring seamless transactions.                        |
| **Search & Filter**     | Enables users to filter listings by location, price range, and amenities.                               |
| **Admin Dashboard**     | Provides administrative control for monitoring users, properties, and transactions.                     |

---

## 🔒 API Security

Security is critical for protecting user data, financial information, and platform integrity.

| Security Measure                    | Purpose                                                               |
| ----------------------------------- | --------------------------------------------------------------------- |
| **Authentication (JWT)**            | Ensures only registered users can access restricted endpoints.        |
| **Authorization**                   | Enforces role-based access control (e.g., host vs. guest privileges). |
| **Input Validation & Sanitization** | Prevents injection attacks (SQL injection, XSS).                      |
| **HTTPS / SSL Encryption**          | Secures all data in transit between client and server.                |
| **Rate Limiting**                   | Prevents brute-force or denial-of-service attacks.                    |
| **Data Encryption**                 | Protects sensitive information such as passwords and payment data.    |

**Why Security Matters**

* Protects **user privacy and trust**.
* Prevents **unauthorized data access**.
* Secures **financial transactions** and sensitive credentials.
* Ensures **regulatory compliance** and system integrity.

---

## 🚀 CI/CD Pipeline

**Continuous Integration (CI)** and **Continuous Deployment (CD)** ensure that changes are tested and deployed automatically, reducing manual errors and improving development speed.

### 📦 What It Is

* **CI (Continuous Integration):** Automatically builds and tests code whenever changes are pushed to GitHub.
* **CD (Continuous Deployment):** Automatically deploys tested code to production or staging environments.

### 🧩 Tools Used

* **GitHub Actions**: Automates testing, linting, and deployment pipelines.
* **Docker**: Standardizes environments for developers and servers.
* **NGINX / Gunicorn**: Handles serving of the application and load balancing.

### ⚙️ Workflow Example

1. Developer pushes code to GitHub.
2. GitHub Actions runs unit tests and static analysis.
3. Docker builds containers for the backend and database.
4. If all checks pass, the app is deployed automatically to the staging or production environment.

---

### 📘 Author

**Eugene Oyier**
Full-stack Developer | Android Engineer | MLSA
📍 [Daystar University](https://www.daystar.ac.ke)
💼 [GitHub Profile](https://github.com/eugeneoyier)
