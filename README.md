<p align="center">
  <img src="https://raw.githubusercontent.com/hopeful-swimmers/.github/main/profile/branding/logo-horizontal.svg" alt="Hopeful Swimmers" width="400" />
</p>

# Task Management SaaS

   A microservices-based task management application: users sign up, create projects, manage tasks with priorities and deadlines, and receive notifications on changes.

   ## Architecture

   Four services communicating over HTTP and async events:

   - **Auth Service** (TypeScript) — signup, login, JWT issuance, password reset
   - **Tasks Service** (TypeScript) — projects and tasks CRUD, business rules
   - **Notifications Service** (Go) — async event subscriber with Circuit Breaker
   - **API Gateway** (TypeScript) — routing, auth verification, rate limiting

   Backed by PostgreSQL, Redis (cache and pub/sub), Prometheus, and Grafana.
   Deployed to Kubernetes (k3s).

   Architecture diagrams and ADRs in [`docs/`](docs/).

   ## Stack

   TypeScript · Go · PostgreSQL · Redis · Docker · Kubernetes · GitHub Actions · Prometheus · Grafana

   ## Running locally

   ```bash
   docker compose up
   ```

   See [`docs/running.md`](docs/running.md) for environment variables and prerequisites.

   ## What I built

   *Filled in toward the end of the Wave — a short personal note on what was shipped, what's worth pointing at, what would be done differently next time.*

   ---

   <sub>Built as part of [Hopeful Swimmers](https://github.com/hopeful-swimmers), Wave N — a peer-led engineering community at 42 Berlin.</sub>