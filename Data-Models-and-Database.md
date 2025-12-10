# HealthPal Data Models and Database

This section describes the **persistence layer** of the HealthPal application, detailing the database schema, entity relationships, and connection configuration managed by the Sequelize ORM.

---

## 1. Data Persistence Layer

### Database Technology

HealthPal uses a **dual-database strategy**:

- **Production:**  
  MySQL is used as the primary database for live deployment, providing enterprise-grade stability and scalability.  
  **Host:** `mysql-healthpal.alwaysdata.net`

- **Development / Testing:**  
  SQLite is used for testing and local development:
  - **In-memory cache** for performance and isolation during tests.
  - **File-based database**: `healthpal_dev.sqlite` for local development.

---

### Connection Details (Production)

| Attribute | Value |
|-----------|-------|
| Host | mysql-healthpal.alwaysdata.net |
| Database Name | healthpal_db |
| Username | healthpal |
| Password | nlLs0fpY2d |
| Dialect | mysql |

---

## 2. Core Entity Models

The schema contains eleven tables. Key functional tables are detailed below, reflecting the production SQL structure.

### users

Handles application access, authentication, and role-based permissions.

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| id | INT(11) | Primary Key, Not Null | Unique identifier for all users |
| full_name | VARCHAR(100) | Not Null | User's full name |
| email | VARCHAR(100) | Not Null, Unique | User's login identifier |
| password_hash | VARCHAR(255) | Not Null | Hashed password |
| role | ENUM | Not Null, Default: 'patient' | Defines permissions (patient, doctor, donor, ngo, admin) |

### patients

Stores core demographic and medical data for users identified as patients.

| Field | Type | Constraints | Links To |
|-------|------|-------------|----------|
| id | INT(11) | Primary Key | Patient record ID |
| user_id | INT(11) | Foreign Key, Not Null | Links to users table |
| date_of_birth | DATE | Nullable | Patient's date of birth |
| gender | ENUM | Nullable | Male, female, or other |
| medical_history | TEXT | Nullable | Summary of past conditions |

### doctors

Contains professional details for users identified as doctors.

| Field | Type | Constraints | Links To |
|-------|------|-------------|----------|
| id | INT(11) | Primary Key | Doctor record ID |
| user_id | INT(11) | Foreign Key, Not Null | Links to users table |
| specialty | VARCHAR(100) | Nullable | Doctor's primary field of practice |
| license_no | VARCHAR(100) | Nullable | Professional license number |

### consultations

Tracks scheduled appointments between patients and doctors.

| Field | Type | Constraints | Links To |
|-------|------|-------------|----------|
| id | INT(11) | Primary Key | Consultation record ID |
| doctor_id | INT(11) | Foreign Key, Not Null | Links to doctors table |
| patient_id | INT(11) | Foreign Key, Not Null | Links to patients table |
| type | ENUM | Not Null | Format of session (video, audio, chat) |
| date | DATETIME | Not Null | Scheduled date and time |
| status | ENUM | Default: 'pending' | Current status (pending, completed, cancelled) |

### inventory

Manages the stock and status of medical resources.

| Field | Type | Constraints | Links To |
|-------|------|-------------|----------|
| id | INT(11) | Primary Key | Inventory item ID |
| type | ENUM | Not Null | Resource category (medicine, equipment) |
| name | VARCHAR(100) | Not Null | Name of the item (e.g., 'Paracetamol') |
| quantity | INT(11) | Default: 0 | Current stock quantity |
| status | ENUM | Default: 'available' | Item status (available, reserved, delivered) |
| added_by | INT(11) | Foreign Key, Nullable | Links to users (NGO or admin who added it) |

---

## 3. Entity Relationships

The data layer uses Sequelize associations to manage relationships between tables.

| Source Model | Target Model | Relationship Type | Foreign Key (Model.field) | Description |
|--------------|--------------|-------------------|---------------------------|-------------|
| User | Patient | One-to-One | Patient.user_id | Links a user account to their patient profile |
| User | Doctor | One-to-One | Doctor.user_id | Links a user account to their doctor profile |
| Patient | Consultation | One-to-Many | Consultation.patient_id | A patient can have multiple consultations |
| Doctor | Consultation | One-to-Many | Consultation.doctor_id | A doctor can oversee multiple consultations |
| Patient | Sponsorship | One-to-Many | Sponsorship.patient_id | A patient can be the target of multiple sponsorship campaigns |
| Sponsorship | Donation | One-to-Many | Donation.sponsorship_id | A campaign can receive many individual donations |
| User | Donation | One-to-Many | Donation.donor_id | A user (donor role) can make multiple donations |
| User | HealthGuide | One-to-Many | HealthGuide.author_id | A user (admin or NGO role) can author multiple health guides |
| User | Inventory | One-to-Many | Inventory.added_by | Tracks which user added or updated the inventory item |
| Doctor | SupportSession | One-to-Many | SupportSession.counselor_id | Doctors/counselors handle multiple support sessions |