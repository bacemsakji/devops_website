# DevOps Project Progress & Gap Analysis

**Project Name:** MyCart Java E-Commerce Platform  
**Target Platform:** Windows 11 Home, Docker Desktop, Minikube, Jenkins  
**Maintainer:** Autonomous Senior DevOps & DevSecOps Engineer  
**Date Initiated:** 2026-11-30  
**Current Branch:** chore/devops-baseline  

---

## 1. Executive Summary & Repository Discovery

The repository is an e-commerce web application (`mycart`) developed in Java (Servlet/JSP 4.0 / javax.servlet API) built with Apache Maven (`mycart.war`), backed by Hibernate ORM 5.4.2.Final and MySQL Connector/J 8.0.28. 

### Current State Findings:
- **Build Status:** `mvn clean package` succeeds cleanly with Maven 3.9.12 on Java 21 runtime targeting Java 8 bytecode.
- **Lines of Code Analysis:**
  - 12 Java source files total across `com.learn.mycart` packages.
  - Total backend code: ~758 lines.
  - Every single Java source file is independently **under 150 lines** (e.g. `User.java`: 118 lines, `Product.java`: 110 lines, `ProductOperationServlet.java`: 110 lines).
- **Existing Dockerfile:** Single-stage Tomcat 9-jdk17 image copying `target/*.war` to `ROOT.war`. Lacks healthcheck, environment variable injection for database, and runs as root.
- **Existing Jenkinsfile:** 4 stages (`Checkout`, `Build`, `Test`, `Docker Build`) using `agent { docker { image 'maven:3.9-eclipse-temurin-17' } }`. Fails on Docker build because Docker CLI / socket is unavailable inside the container agent.
- **Database Configuration:** Hardcoded to `localhost:3306`, username `root`, empty password in `src/main/resources/hibernate.cfg.xml`. Prevents running in Docker Compose and Kubernetes without code modification.
- **Testing:** 0 tests currently implemented. `src/test/java` directory does not exist despite `junit:junit:4.13.1` in `pom.xml`.
- **Kubernetes:** No Kubernetes manifests currently exist in repository. Minikube is installed on the host system.

---

## 2. Gap Analysis Matrix

| Requirement Area | Existing State | Gap / Risk | Planned Action |
|---|---|---|---|
| **A. Git & Branching** | `master` and `chore/devops-baseline` branches | Need structured feature branches per milestone and pull request plan | Create feature branches (`feature/app-config-tests`, `feature/docker-compose`, `feature/security-scanning`, `feature/observability`, `feature/ci-cd-pipeline`, `feature/kubernetes-deployment`), atomic commits, and genuine PR documentation. |
| **B. Backend & <150 Lines** | 12 classes (758 lines total), all individual classes <150 lines | Ambiguity in assignment whether "<150 lines" refers to individual classes or standalone microservice | Keep all existing classes intact; implement a lightweight, self-contained REST API servlet (`/api/catalog`, `/api/health`) under 150 lines. Document question for instructor. |
| **C. Configuration & DB** | Hardcoded `localhost:3306` in `hibernate.cfg.xml` | Containers and Pods cannot connect to `db` or `mysql-service` | Enhance `FactoryProvider.java` to dynamically read `DB_URL`, `DB_USER`, `DB_PASSWORD`, `DB_HOST`, `DB_PORT`, `DB_NAME` from environment variables, falling back cleanly to `hibernate.cfg.xml`. |
| **D. Testing** | 0 tests | 0% code coverage, no verification of business logic | Implement JUnit 4 test suites: `ProductTest`, `HelperTest`, `UserTest`, `CatalogApiTest`. Verify with `mvn test`. |
| **E. Docker & Compose** | Basic Dockerfile, no docker-compose | No automated multi-container local stack, no health check | Create multi-stage / production Dockerfile + `docker-compose.yml` with MySQL 8.0, persistent volume, health checks, and `.env.example`. |
| **F. Security (DevSecOps)** | No automated security checks | Vulnerable dependencies or code flaws undetected | Add OWASP Dependency-Check Maven plugin, SAST with SpotBugs/PMD/Semgrep, and container DAST with OWASP ZAP. Record findings and analyze false positives. |
| **G. Observability** | Raw `System.out` / printStackTrace, no metrics | Zero visibility into request count, latency, or errors | Implement `ObservabilityFilter` providing Prometheus/JSON `/metrics`, trace ID injection (`X-Trace-ID`), and structured logging. |
| **H. CI/CD** | Broken Docker-in-Docker in Jenkinsfile | Pipeline fails at Docker Build stage, lacks security & k8s stages | Refactor `Jenkinsfile` with robust stages: Checkout, Test, SAST, Package, Docker Build, Container Scan, K8s Deploy. Document required Jenkins plugins/credentials. |
| **I. Kubernetes (K8s)** | No k8s manifests | No container orchestration manifests | Create `k8s/` manifests: Namespace, ConfigMap, Secret template, MySQL StatefulSet/Deployment with PVC, App Deployment with probes, and Service. Deploy to Minikube. |
| **J. Deliverables** | Basic README | Incomplete documentation and reports | Update `README.md`, write 1-2 page executive report, 10-minute presentation outline, and verify all evidence. |

---

## 3. Phase-by-Phase Roadmap

1. **Phase 1: Discovery & Gap Analysis** (Completed)
2. **Phase 2: Application Configuration & Tests** (Completed)
   - Dynamic database resolution implemented in `FactoryProvider.java` (`DB_URL`, `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASSWORD`).
   - `.env.example` created with safe placeholders.
   - Self-contained REST API component `CatalogApiServlet.java` implemented (<150 lines: 75 lines) providing `/api/health` and `/api/products` endpoints.
   - Comprehensive JUnit 4 suite (16 tests) implemented across `ProductTest`, `HelperTest`, `UserTest`, `CatalogApiServletTest`, and `FactoryProviderTest`.
   - Verified clean execution: `mvn clean test` runs 16 tests with 0 failures; `mvn package` packages `target/mycart.war`.
   - Committed on branch `feature/app-config-tests` (`aca5db9`).
3. **Phase 3: Docker & Docker Compose** (Completed)
   - Fixed servlet mapping bug in `web.xml` (renamed unknown servlet name `Login` to `LoginServlet`).
   - Production Dockerfile optimized with resource limits, metadata labels, JVM flags (`-Xms128m -Xmx512m`), and HTTP health checks.
   - `docker-compose.yml` created with MySQL 8.0, custom bridge network, healthchecks, volume persistence (`mysql_data`), and memory constraints.
   - Verified local runtime: both containers (`mycart-mysql` and `mycart-web`) achieved `healthy` status.
   - Verified HTTP functionality: `GET /api/health` returned 200 OK (`{"status":"UP"...}`), `GET /` returned 200 OK with home page JSP rendering, `GET /api/products` returned 200 OK with JSON array.
   - Image publication instructions documented for Docker Hub (awaiting user credentials/approval before push).
   - Committed on branch `feature/docker-compose`.
4. **Phase 4: DevSecOps Scans (SAST, SCA, DAST)** (Next)
5. **Phase 5: Observability & Metrics**
6. **Phase 6: Jenkins CI/CD Pipeline**
7. **Phase 7: Kubernetes Minikube Deployment**
8. **Phase 8: Documentation, Deliverables & Final Review**

---
*Last updated: Phase 2 Completed.*
