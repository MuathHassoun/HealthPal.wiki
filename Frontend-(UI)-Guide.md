# Frontend (UI) Guide

This page details the implementation, structure, and design principles of the client-side application built with Next.js and Tailwind CSS.

---

## 1. Project Structure (`frontend/`)

The frontend leverages Next.js conventions for routing and API consumption.

| Directory | Purpose | Key Content |
|-----------|---------|-------------|
| `pages/` | Application routing and core page components | `index.js` (Home), `patients/index.js`, `consultations/index.js` |
| `components/` | Reusable UI components | `Header`, `Footer`, `Card`, `Table`, `PatientForm` |
| `styles/` | Global styles and Tailwind configuration | `globals.css` (Tailwind imports) |
| `hooks/` | Custom React hooks for state and lifecycle logic | `useAuth`, `useFetchData` |
| `utils/` | Shared helper functions (e.g., date formatting, validation) | `apiClient.js` (Wrapper around fetch or Axios) |

---

## 2. Design and Styling

The UI is built using a utility-first approach to ensure a consistent, responsive, and maintainable design system.

- **Tailwind CSS:** Utilized exclusively for styling. This speeds up development by applying styling via utility classes (e.g., `flex`, `p-4`, `text-lg`, `bg-blue-600`) directly within JSX components.

- **Responsiveness:** The design is optimized for all screen sizes using Tailwind's responsive prefixes (e.g., `sm:`, `md:`, `lg:`). The application targets a mobile-first development approach.

- **Component Library:** Common elements like buttons, input fields, navigation bars, and data display tables are encapsulated within the `components/` directory to promote reusability across pages.

---

## 3. Data Fetching Strategy

The application uses a combination of client-side and server-side data fetching tailored to the content type:

### Server-Side Rendering (SSR)

Used for pages with frequently updated or critical SEO content, such as `/alerts` and `/donations`. Data is fetched on the server before the page is sent to the client, ensuring fast initial load times.

- **Implementation:** Uses `getServerSideProps` in Next.js pages.

### Client-Side Fetching

Used for protected, interactive pages like `/patients` and `/consultations`. Data is fetched after the component mounts, relying on the user's JWT token.

- **Implementation:** Uses the custom `useFetchData` hook or a library like SWR/React Query for caching and revalidation (if implemented).

---

## 4. State and Authentication

### Global State

The application state (user authentication status, patient filtering, etc.) is managed via React's Context API (or Redux/Zustand if the project expands). The `useAuth` hook consumes the authentication context to manage user login and token persistence.

### API Client

All requests to the backend API (`http://localhost:5000` / production URL) are routed through an `apiClient.js` utility. This utility automatically attaches the stored JWT Bearer Token to the `Authorization` header for protected endpoints.

- If an API call returns a 401 Unauthorized error, the `apiClient` automatically redirects the user to the `/login` page and clears the local token.

---

## 5. Key UI Routes

The following are the primary user-facing routes, demonstrating integration with the Backend API:

| Route | Content Focus | Data Strategy | Access Requirement |
|-------|---------------|---------------|-------------------|
| `/` | Marketing/General Information | SSR | Public |
| `/login` | User Authentication | Client-Side | Public |
| `/patients` | Patient Profile List | Client-Side (Protected) | Authenticated |
| `/consultations` | Appointment Scheduling Interface | Client-Side (Protected) | Authenticated |
| `/donations` | Fundraising Campaigns | SSR | Public |