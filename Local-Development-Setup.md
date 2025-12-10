# Local Development Setup

This guide provides the necessary steps to clone the HealthPal repository, configure environment variables, and run both the Frontend and Backend services locally.

---

## 1. Prerequisites

Ensure you have the following software installed on your development machine:

- **Node.js (LTS Version):** Required runtime for both frontend and backend.
- **npm or yarn:** Package managers (instructions below default to `npm`).
- **Git:** For cloning the repository.

---

## 2. Repository Setup

1. **Clone the Repository:**

```bash
git clone https://github.com/MuathHassoun/HealthPal.git
```

2. **Navigate to the Root Directory:**

```bash
cd HealthPal
```

---

## 3. Backend Setup (`src/`)

The backend requires dependencies and environment configuration to connect to the database.

### Step 3.1: Dependencies and Database

1. **Navigate to the Backend Directory:**

```bash
cd src
```

2. **Install Dependencies:**

```bash
npm install
```

3. **Configure Environment Variables:**

Create a file named `.env` in the `src/` directory and add the following variables:

```dotenv
# Server Configuration
PORT=5000
NODE_ENV=development

# JWT Authentication Secret
JWT_SECRET=your_secure_development_secret

# SQLite Database Configuration
DB_DIALECT=sqlite
DB_STORAGE=./db/healthpal_dev.sqlite
```

> **Note:** The `DB_STORAGE` path will automatically create the required SQLite file in the `/db` folder upon the first run.

### Step 3.2: Run the Backend API

Start the server. Sequelize will automatically synchronize the database models upon startup.

```bash
npm start
```

The Backend API should now be running and accessible at: **`http://localhost:5000`**

---

## 4. Frontend Setup (`frontend/`)

The frontend is a Next.js application that consumes the local API.

### Step 4.1: Dependencies and API Connection

1. **Navigate to the Frontend Directory:**

```bash
cd ../frontend
```

2. **Install Dependencies:**

```bash
npm install
```

3. **Configure API URL:**

Create a file named `.env.local` in the `frontend/` directory and add the environment variable pointing to the local API:

```dotenv
# API Connection
NEXT_PUBLIC_API_URL=http://localhost:5000
```

### Step 4.2: Run the Frontend Application

Start the Next.js development server:

```bash
npm run dev
```

The application should now be running and accessible at: **`http://localhost:3000`**

---

## 5. Testing and Code Quality

To ensure code stability and adherence to standards:

| Action | Command | Purpose | Directory |
|--------|---------|---------|-----------|
| Run Tests | `npm test` | Executes all Jest test suites. | `src/` or `frontend/` |
| Lint Code | `npm run lint` | Runs ESLint to check code style and errors. | `src/` or `frontend/` |
| Fix Code Style | `npm run format` | Automatically formats code using Prettier/ESLint rules. | `src/` or `frontend/` |