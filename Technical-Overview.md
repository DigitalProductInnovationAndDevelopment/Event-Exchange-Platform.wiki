<h2>Project Overview</h2>
<ul>
<li>
<p><strong>Project Name:</strong> <code>Itestra Event Exchange Platform</code></p>
</li>
<li>
<p><strong>Purpose:</strong></p>
<p>Build a modern, smart event platform that enhances internal networking and collaboration at itestra by intelligently matching participants across roles, departments, and locations.</p>
</li>
<li>
<p>Stakeholders:</p>
<ul>
<li>It. Event Manager – defines event structure, constraints, and seating goals</li>
<li>It. Engineers – implement, maintain, and improve the platform</li>
<li>It. Employees in P&amp;O – register and participate in events (users of the platform)</li>
</ul>
</li>
<li>
<p>Why This Stack:</p>
<p>The architecture leverages modern, community-backed tools with strong internal familiarity:</p>
<ul>
<li>⚛️ React + Tailwind + Ant Design for a fast, accessible, and consistent UI</li>
<li>☕ Spring Boot + PostgreSQL for a robust backend and scalable data model</li>
<li>🐳 Docker + GitHub Actions for streamlined local dev and automated CI/CD</li>
<li>🧠 Smart matching logic based on business constraints (implemented server-side)</li>
</ul>
</li>
<li>
<p>This Wiki Covers:</p>
<ul>
<li>System architecture and how components interact</li>
<li>Frontend, backend, and database stacks</li>
<li>Local development setup and workflows</li>
<li>CI/CD pipelines and deployment approach</li>
<li>Data modeling principles and authentication setup</li>
</ul>
</li>
</ul>
<p>✅ <em>This documentation is intended for developers, stakeholders, and collaborators contributing to the platform.</em></p>
<hr>
<h3>Architecture Overview</h3>
<p><img src="attachment:a3457cf4-485b-4d70-a1cc-db20f76eed92:image.png" alt="image.png"></p>

Component | Type | Role | Interacts With | Communication
-- | -- | -- | -- | --
React App | Frontend | Client-side UI rendered in browser | Spring Boot API (via Docker network) | HTTP (API Requests/Responses)
Spring Boot | Backend | Handles business logic, routes, and API endpoints | React (API calls), PostgreSQL (DB queries) | HTTP (REST) + JDBC (Hibernate)
PostgreSQL | Database | Stores persistent application data | Spring Boot backend | SQL (via JDBC/Hibernate)
Docker Compose | Container Orchestration | Launches and connects React, Spring Boot, and PostgreSQL containers | All containers within docker-compose.yml | Internal Docker networking
GitHub Actions | CI/CD Pipeline | Builds and pushes Docker images, triggers deployment | Docker Hub (or registry), triggers Docker Compose execution | GitHub API, Docker CLI
Docker Hub / Registry | Container Registry | Stores built images for backend/frontend services | GitHub Actions (push), Docker Compose (pull if remote) | Docker image transfer
User (Itestra) | External Client | Accesses the frontend via HTTPS | React frontend via browser | HTTPS


<p>✅ <em>Focus is on simplicity, team alignment, fast onboarding, and scalable practices.</em></p>
<!-- notionvc: 738652ce-d485-4b56-9dff-5881da43e3a7 -->