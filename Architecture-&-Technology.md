<h1>Architecture &amp; Technology</h1>
<p>This page details the underlying architecture, key technology choices, and how the services within the <strong>HealthPal</strong> project are structured and communicate.</p>
<h2>1. System Architecture: Decoupled Monorepo</h2>
<p>HealthPal employs a <strong>Decoupled Architecture</strong>, where the client (Frontend) and server (Backend API) are distinct, communicating exclusively via RESTful HTTP requests. The project is organized in a basic monorepo structure (using sub-directories) for streamlined development.</p>
<h3>Conceptual Data Flow</h3>
<p>The architecture follows a standard client-server pattern:</p>
<ol>
<li>
<p>The <strong>Client (Next.js)</strong> sends requests (data fetch, login, updates) to the API.</p>
</li>
<li>
<p>The <strong>Backend (Express.js)</strong> validates the request, handles business logic, and interacts with the database via the <strong>Sequelize ORM</strong>.</p>
</li>
<li>
<p>The <strong>Database (MySQL)</strong> persists the data.</p>
</li>
<li>
<p>The API returns JSON data to the Client.</p>
</li>
</ol>
<hr>
<h2>2. Technology Stack Justification</h2>
<p>The following technologies were selected to balance rapid development, modern performance standards, and maintainability.</p>
<h3>2.1 Frontend (Client-Side)</h3>

Technology | Role | Justification
-- | -- | --
Next.js (React) | Server-Side Rendered (SSR) UI | Chosen over pure React for performance benefits (faster initial load, better user experience) and improved SEO for public-facing pages like /donations and /alerts.
Tailwind CSS | Styling and UI | Provides a utility-first approach for rapid and consistent component styling, ensuring a maintainable and flexible design system.


<hr>
<h2>3. Data Persistence Layer</h2>
<p>The data layer is managed by the <strong>Sequelize Object-Relational Mapper (ORM)</strong>, providing an abstraction layer over the database engine.</p>
<h3>Database Configuration</h3>
<ul>
<li>
<p><strong>Production Environment:</strong> Uses <strong>MySQL</strong> for robust, enterprise-grade data management, integrity, and scalability.</p>
</li>
<li>
<p><strong>Development/Testing Environment:</strong> Uses <strong>SQLite</strong> files, allowing developers to run the application locally without installing a full MySQL server, speeding up onboarding.</p>
</li>
</ul>
<h3>Model Structure</h3>
<p>Core entities are defined as Sequelize models, managing relationships between tables:</p>
<ul>
<li>
<p><strong>One-to-Many:</strong> <code inline="">Patient</code> ↔ <code inline="">Consultations</code> (One patient can have many consultations).</p>
</li>
<li>
<p><strong>One-to-One:</strong> <code inline="">User</code> ↔ <code inline="">PatientProfile</code> (A single user account links to one patient record).</p>
</li>
<li>
<p><strong>Many-to-Many (implied):</strong> Resources/Inventory (e.g., Medicines) could link to <code inline="">Consultations</code> via a through table.</p>
</li>
</ul>