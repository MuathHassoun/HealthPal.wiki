# HealthPal Deployment & Operations (Ops)

This page outlines the **standards, procedures, and infrastructure components** required to deploy, monitor, and maintain the HealthPal application in production.

---

## 1. Deployment Workflow (CI/CD)

The project follows a **standard Continuous Integration/Continuous Deployment (CI/CD)** workflow tied to the main repository:

1. **Code Commit:**  
   Developers push features or fixes to feature branches.

2. **Pull Request (PR):**
   - A PR is opened against the `develop` branch.
   - Automated tests (`npm test`) and linting (`npm run lint`) are executed by the CI server.

3. **Staging Merge:**
   - Once approved, the PR is merged into the `develop` branch.
   - This triggers a build and deployment to the **Staging Environment** for integration testing.

4. **Production Release:**
   - Approved features are merged from `develop` into the `main` branch.

5. **Production Deployment:**
   - Merging to `main` triggers the final CI/CD pipeline:
     - **Dockerization:** Frontend (`Next.js`) and Backend (`Express.js`) services are built into separate Docker images.
     - **Orchestration:** Images are deployed using a container orchestration service (e.g., Kubernetes or ECS).
     - **Zero-Downtime:** Deployment uses rolling updates to ensure no service interruptions.

---

## 2. Infrastructure Environment

HealthPal is **cloud-agnostic**, but deployment is primarily designed for container services.

| Component | Port | Purpose | Key Requirement |
|-----------|------|---------|-----------------|
| Frontend Service | 3000 | Serves the Next.js UI (SSR pages) | Requires environment variable `NEXT_PUBLIC_API_URL` |
| Backend API Service | 5000 | Handles all REST endpoints and business logic | Needs access to Database and secure JWT Secret |
| Database | 3306 | MySQL server for persistent data | Must be isolated and accessible only by the Backend API |
| Reverse Proxy / Load Balancer | 80/443 | Terminates SSL (HTTPS) and distributes traffic | Mandatory for production security and load balancing |

### Environment Variables

**Frontend (Next.js):**
```bash
NEXT_PUBLIC_API_URL=https://api.healthpal.com
```

**Backend (Express.js):**
```bash
DATABASE_HOST=mysql-healthpal.alwaysdata.net
DATABASE_NAME=healthpal_db
DATABASE_USER=healthpal
DATABASE_PASSWORD=<managed_by_secrets>
JWT_SECRET=<managed_by_secrets>
NODE_ENV=production
PORT=5000
```

---

## 3. Logging and Monitoring

Effective operations require **real-time visibility** into service health and performance.

### Logging

- All application logs (errors, warnings, info) from Frontend and Backend output to `stdout`/`stderr`.
- Logs are collected by the container service and forwarded to a centralized logging solution (e.g., ELK Stack or CloudWatch Logs).

### Health Checks

The API exposes a public endpoint:

```http
GET /status
```

- Returns `200 OK` if the service is running and connected to the database.
- The load balancer constantly queries this health check endpoint.

### Monitoring Metrics

Key performance indicators tracked in production:

- **API Response Time:** Average latency per endpoint
- **Error Rate:** Percentage of failed requests (5xx responses)
- **Database Connection Pool:** Active/idle connections
- **Memory Usage:** Heap size and utilization
- **Request Throughput:** Requests per second

### Alerting

Critical metrics trigger automated alerts (via PagerDuty or Slack), for example:

- API latency > 500ms
- CPU utilization > 80%
- Error rate > 1%
- Database connection failures
- Memory usage > 90%
