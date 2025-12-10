# API Reference (Backend)

The HealthPal backend exposes a **RESTful API** built on Express.js. All resources are accessed via standard HTTP methods (GET, POST, PUT, DELETE).

- **Base URL (Development):** `http://localhost:5000`
- **Data Format:** All requests and responses use **JSON**.

---

## 1. Authentication and Authorization

All endpoints marked as **(🔐 Protected)** require a **JSON Web Token (JWT)** to be passed in the request header.

- **Header Format:** `Authorization: Bearer [your_jwt_token]`

| Method | Endpoint | Description | Status |
|:-------|:---------|:------------|:-------|
| **POST** | `/users/signup` | Registers a new user account (returns a JWT). | Public |
| **POST** | `/users/login` | Authenticates a user and returns a new JWT. | Public |

### Example: Successful Login

**Request Body (`POST /users/login`):**

```json
{
  "email": "user@healthpal.com",
  "password": "securepassword123"
}
```

**Response (200 OK):**

```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": {
    "id": 1,
    "email": "user@healthpal.com",
    "role": "admin"
  }
}
```

---

## 2. Patients Module

Used for retrieving and managing patient records. Accessible only by authorized personnel (e.g., system administrators or doctors).

| Method | Endpoint | Description | Access |
|:-------|:---------|:------------|:-------|
| **GET** | `/users/patients` | Retrieves a list of all patient profiles. Supports optional query params for search/pagination. | 🔐 Protected |
| **GET** | `/users/patients/:id` | Retrieves a single patient record by ID. | 🔐 Protected |
| **POST** | `/users/patients` | Creates a new patient record. | 🔐 Protected |

### Example: Patient List

**Request (`GET /users/patients`):**

```http
GET http://localhost:5000/users/patients
```

**Response (200 OK):**

```json
[
  {
    "patientId": 101,
    "name": "Alex Johnson",
    "dateOfBirth": "1990-05-15",
    "contact": "555-1234",
    "lastConsultation": "2025-11-20"
  }
]
```

---

## 3. Consultations Module

Handles the scheduling, updating, and viewing of patient appointments.

| Method | Endpoint | Description | Access |
|:-------|:---------|:------------|:-------|
| **GET** | `/consultations` | Retrieves all scheduled consultations. Can filter by date or patient ID. | 🔐 Protected |
| **POST** | `/consultations` | Schedules a new consultation. Requires `patientId` and `scheduledDate`. | 🔐 Protected |
| **PUT** | `/consultations/:id` | Updates details of an existing consultation (e.g., status or notes). | 🔐 Protected |

### Example: Schedule Consultation

**Request Body (`POST /consultations`):**

```json
{
  "patientId": 105,
  "doctorId": 2,
  "scheduledDate": "2025-12-25T14:00:00Z",
  "reason": "Routine check-up"
}
```

---

## 4. Donations & Alerts Module (Public Access)

These endpoints are designed for the public-facing areas of the site and do not require authentication.

| Method | Endpoint | Description | Access |
|:-------|:---------|:------------|:-------|
| **GET** | `/donations` | Retrieves all active fundraising campaigns and their progress. | Public |
| **GET** | `/alerts` | Retrieves a list of urgent health alerts and announcements. | Public |
| **GET** | `/education` | Retrieves public educational and mental support content. | Public |

---

## 5. Error Handling Standards

The API adheres to standard HTTP status codes for error reporting. Responses will always include a clear `message` field.

| Status Code | Meaning | Common Usage |
|:------------|:--------|:-------------|
| **400 Bad Request** | The request body or parameters are invalid. | Missing required fields during `POST` or incorrect data type. |
| **401 Unauthorized** | Missing or invalid JWT token in the `Authorization` header. | Attempting to access a protected endpoint without being logged in. |
| **403 Forbidden** | The user is authenticated but lacks permission (role) to access the resource. | A standard user trying to access admin-only patient lists. |
| **404 Not Found** | The requested resource (endpoint or ID) does not exist. | `GET /users/patients/999` where patient 999 is missing. |
| **500 Internal Server Error** | A critical server error, often related to the database or unhandled exception. | Sequelize connection failure or unhandled logic bug. |