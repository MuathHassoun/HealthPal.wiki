<h1>Local Development Setup</h1>
<p>This guide provides the necessary steps to clone the HealthPal repository, configure environment variables, and run both the Frontend and Backend services locally.</p>
<h2>1. Prerequisites</h2>
<p>Ensure you have the following software installed on your development machine:</p>
<ul>
<li>
<p><strong>Node.js (LTS Version):</strong> Required runtime for both frontend and backend.</p>
</li>
<li>
<p><strong>npm or yarn:</strong> Package managers (instructions below default to <code inline="">npm</code>).</p>
</li>
<li>
<p><strong>Git:</strong> For cloning the repository.</p>
</li>
</ul>
<h2>2. Repository Setup</h2>
<ol>
<li>
<p><strong>Clone the Repository:</strong></p>
</li>
</ol>
<pre><code class="language-bash">git clone https://github.com/MuathHassoun/HealthPal.git
</code></pre>
<ol start="2">
<li>
<p><strong>Navigate to the Root Directory:</strong></p>
</li>
</ol>
<pre><code class="language-bash">cd HealthPal
</code></pre>
<h2>3. Backend Setup (<code inline="">src/</code>)</h2>
<p>The backend requires dependencies and environment configuration to connect to the database.</p>
<h3>Step 3.1: Dependencies and Database</h3>
<ol>
<li>
<p><strong>Navigate to the Backend Directory:</strong></p>
</li>
</ol>
<pre><code class="language-bash">cd src
</code></pre>
<ol start="2">
<li>
<p><strong>Install Dependencies:</strong></p>
</li>
</ol>
<pre><code class="language-bash">npm install
</code></pre>
<ol start="3">
<li>
<p><strong>Configure Environment Variables:</strong></p>
</li>
</ol>
<p>Create a file named <code inline="">.env</code> in the <code inline="">src/</code> directory and add the following variables:</p>
<pre><code class="language-dotenv"># Server Configuration
PORT=5000
NODE_ENV=development

# JWT Authentication Secret
JWT_SECRET=your_secure_development_secret

# SQLite Database Configuration
DB_DIALECT=sqlite
DB_STORAGE=./db/healthpal_dev.sqlite
</code></pre>
<blockquote>
<p><strong>Note:</strong> The <code inline="">DB_STORAGE</code> path will automatically create the required SQLite file in the <code inline="">/db</code> folder upon the first run.</p>
</blockquote>
<h3>Step 3.2: Run the Backend API</h3>
<p>Start the server. Sequelize will automatically synchronize the database models upon startup.</p>
<pre><code class="language-bash">npm start
</code></pre>
<p>The Backend API should now be running and accessible at: <strong><code inline="">http://localhost:5000</code></strong></p>
<h2>4. Frontend Setup (<code inline="">frontend/</code>)</h2>
<p>The frontend is a Next.js application that consumes the local API.</p>
<h3>Step 4.1: Dependencies and API Connection</h3>
<ol>
<li>
<p><strong>Navigate to the Frontend Directory:</strong></p>
</li>
</ol>
<pre><code class="language-bash">cd ../frontend
</code></pre>
<ol start="2">
<li>
<p><strong>Install Dependencies:</strong></p>
</li>
</ol>
<pre><code class="language-bash">npm install
</code></pre>
<ol start="3">
<li>
<p><strong>Configure API URL:</strong></p>
</li>
</ol>
<p>Create a file named <code inline="">.env.local</code> in the <code inline="">frontend/</code> directory and add the environment variable pointing to the local API:</p>
<pre><code class="language-dotenv"># API Connection
NEXT_PUBLIC_API_URL=http://localhost:5000
</code></pre>
<h3>Step 4.2: Run the Frontend Application</h3>
<p>Start the Next.js development server:</p>
<pre><code class="language-bash">npm run dev
</code></pre>
<p>The application should now be running and accessible at: <strong><code inline="">http://localhost:3000</code></strong></p>
<h2>5. Testing and Code Quality</h2>
<p>To ensure code stability and adherence to standards:</p>

Action | Command | Purpose | Directory
-- | -- | -- | --
Run Tests | npm test | Executes all Jest test suites. | src/ or frontend/
Lint Code | npm run lint | Runs ESLint to check code style and errors. | src/ or frontend/
Fix Code Style | npm run format | Automatically formats code using Prettier/ESLint rules. | src/ or frontend/