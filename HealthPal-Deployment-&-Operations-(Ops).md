<html><head></head><body>
<h1>HealthPal Deployment &amp; Operations (Ops)</h1>
<p>This page outlines the <strong>standards, procedures, and infrastructure components</strong> required to deploy, monitor, and maintain the HealthPal application in production.</p>
<hr>
<h2>1. Deployment Workflow (CI/CD)</h2>
<p>The project follows a <strong>standard Continuous Integration/Continuous Deployment (CI/CD)</strong> workflow tied to the main repository:</p>
<ol>
<li>
<p><strong>Code Commit:</strong><br>
Developers push features or fixes to feature branches.</p>
</li>
<li>
<p><strong>Pull Request (PR):</strong></p>
<ul>
<li>
<p>A PR is opened against the <code inline="">develop</code> branch.</p>
</li>
<li>
<p>Automated tests (<code inline="">npm test</code>) and linting (<code inline="">npm run lint</code>) are executed by the CI server.</p>
</li>
</ul>
</li>
<li>
<p><strong>Staging Merge:</strong></p>
<ul>
<li>
<p>Once approved, the PR is merged into the <code inline="">develop</code> branch.</p>
</li>
<li>
<p>This triggers a build and deployment to the <strong>Staging Environment</strong> for integration testing.</p>
</li>
</ul>
</li>
<li>
<p><strong>Production Release:</strong></p>
<ul>
<li>
<p>Approved features are merged from <code inline="">develop</code> into the <code inline="">main</code> branch.</p>
</li>
</ul>
</li>
<li>
<p><strong>Production Deployment:</strong></p>
<ul>
<li>
<p>Merging to <code inline="">main</code> triggers the final CI/CD pipeline:</p>
<ul>
<li>
<p><strong>Dockerization:</strong> Frontend (<code inline="">Next.js</code>) and Backend (<code inline="">Express.js</code>) services are built into separate Docker images.</p>
</li>
<li>
<p><strong>Orchestration:</strong> Images are deployed using a container orchestration service (e.g., Kubernetes or ECS).</p>
</li>
<li>
<p><strong>Zero-Downtime:</strong> Deployment uses rolling updates to ensure no service interruptions.</p>
</li>
</ul>
</li>
</ul>
</li>
</ol>
<hr>
<h2>2. Infrastructure Environment</h2>
<p>HealthPal is <strong>cloud-agnostic</strong>, but deployment is primarily designed for container services.</p>

Component | Port | Purpose | Key Requirement
-- | -- | -- | --
Frontend Service | 3000 | Serves the Next.js UI (SSR pages) | Requires environment variable NEXT_PUBLIC_API_URL
Backend API Service | 5000 | Handles all REST endpoints and business logic | Needs access to Database and secure JWT Secret
Database | 3306 | MySQL server for persistent data | Must be isolated and accessible only by the Backend API
Reverse Proxy / Load Balancer | 80/443 | Terminates SSL (HTTPS) and distributes traffic | Mandatory for production security and load balancing


<hr>
<h2>3. Logging and Monitoring</h2>
<p>Effective operations require <strong>real-time visibility</strong> into service health and performance.</p>
<h3>Logging</h3>
<ul>
<li>
<p>All application logs (errors, warnings, info) from Frontend and Backend output to <code inline="">stdout</code>/<code inline="">stderr</code>.</p>
</li>
<li>
<p>Logs are collected by the container service and forwarded to a centralized logging solution (e.g., ELK Stack or CloudWatch Logs).</p>
</li>
</ul>
<h3>Health Checks</h3>
<ul>
<li>
<p>The API exposes a public endpoint:</p>
<pre><code class="language-http">GET /status
</code></pre>
<ul>
<li>
<p>Returns <code inline="">200 OK</code> if the service is running and connected to the database.</p>
</li>
</ul>
</li>
<li>
<p>The load balancer constantly queries this health check endpoint.</p>
</li>
</ul>
<h3>Alerting</h3>
<ul>
<li>
<p>Critical metrics trigger automated alerts (via PagerDuty or Slack), for example:</p>
<ul>
<li>
<p>API latency &gt; 500ms</p>
</li>
<li>
<p>CPU utilization &gt; 80%</p>
</li>
<li>
<p>Error rate &gt; 1%</p>
</li>
</ul>
</li>
</ul>
<hr>
<h2>4. Security Operations</h2>
<p>Security is enforced at both the <strong>application</strong> and <strong>infrastructure</strong> level.</p>
<ul>
<li>
<p><strong>Vulnerability Scanning:</strong> Container images are scanned for known vulnerabilities (CVEs) before deployment.</p>
</li>
<li>
<p><strong>Secret Management:</strong></p>
<ul>
<li>
<p>Database credentials (<code inline="">nlLs0fpY2d</code>) and the JWT secret are <strong>not hardcoded</strong>.</p>
</li>
<li>
<p>They are injected via a secret manager (e.g., HashiCorp Vault, Kubernetes Secrets).</p>
</li>
</ul>
</li>
<li>
<p><strong>Dependency Audits:</strong> Automated tools (e.g., <code inline="">npm audit</code>) check for outdated dependencies with security vulnerabilities weekly.</p>
</li>
</ul>
</body></html>