# Architecture & Technology

This page details the underlying architecture, key technology choices, and how the services within the **HealthPal** project are structured and communicate.

---

## 1. System Architecture: Decoupled Monorepo

HealthPal employs a **Decoupled Architecture**, where the client (Frontend) and server (Backend API) are distinct, communicating exclusively via RESTful HTTP requests. The project is organized in a basic monorepo structure (using sub-directories) for streamlined development.

### Conceptual Data Flow

The architecture follows a standard client-server pattern:

1. The **Client (Next.js)** sends requests (data fetch, login, updates) to the API.

2. The **Backend (Express.js)** validates the request, handles business logic, and interacts with the database via the **Sequelize ORM**.

3. The **Database (MySQL)** persists the data.

4. The API returns JSON data to the Client.

---

## 2. Technology Stack Justification

The following technologies were selected to balance rapid development, modern performance standards, and maintainability.

### 2.1 Frontend (Client-Side)

| Technology | Role | Justification |
|------------|------|---------------|
| Next.js (React) | Server-Side Rendered (SSR) UI | Chosen over pure React for performance benefits (faster initial load, better user experience) and improved SEO for public-facing pages like `/donations` and `/alerts`. |
| Tailwind CSS | Styling and UI | Provides a utility-first approach for rapid and consistent component styling, ensuring a maintainable and flexible design system. |

### 2.2 Backend (Server-Side)

| Technology | Role | Justification |
|------------|------|---------------|
| Express.js | RESTful API Server | Lightweight, flexible framework for building scalable Node.js APIs with robust middleware support. |
| Sequelize ORM | Database Abstraction | Provides an object-relational mapping layer that simplifies database queries and supports multiple database engines. |
| JWT (JSON Web Tokens) | Authentication | Stateless authentication mechanism that enables secure, scalable user session management. |

---

## 3. Data Persistence Layer

The data layer is managed by the **Sequelize Object-Relational Mapper (ORM)**, providing an abstraction layer over the database engine.

### Database Configuration

- **Production Environment:** Uses **MySQL** for robust, enterprise-grade data management, integrity, and scalability.

- **Development/Testing Environment:** Uses **SQLite** files, allowing developers to run the application locally without installing a full MySQL server, speeding up onboarding.

### Model Structure

Core entities are defined as Sequelize models, managing relationships between tables:

- **One-to-Many:** `Patient` ↔ `Consultations` (One patient can have many consultations).

- **One-to-One:** `User` ↔ `PatientProfile` (A single user account links to one patient record).

- **Many-to-Many (implied):** Resources/Inventory (e.g., Medicines) could link to `Consultations` via a through table.

---

## 4. Deployment and Hosting

### Frontend Deployment

The Next.js application is optimized for deployment on platforms like:
- **Vercel** (recommended for Next.js projects)
- **Netlify**
- **AWS Amplify**

### Backend Deployment

The Express.js API can be deployed on:
- **Heroku**
- **AWS EC2/ECS**
- **DigitalOcean**
- **Railway**

### Database Hosting

Production MySQL database is hosted on **AlwaysData** at `mysql-healthpal.alwaysdata.net`.

---

## 5. Security Architecture

### Authentication Flow

1. User submits credentials to `/api/auth/login`
2. Backend validates credentials against hashed passwords in database
3. Server generates JWT token with user role and ID
4. Client stores token and includes it in `Authorization` header for protected requests
5. Backend middleware validates token on each protected route

### Data Protection

- **Password Hashing:** Uses bcrypt with salt rounds for secure password storage
- **Token Expiration:** JWT tokens include expiration timestamps
- **CORS Configuration:** Restricts API access to authorized frontend domains
- **SQL Injection Prevention:** Sequelize ORM parameterizes all queries