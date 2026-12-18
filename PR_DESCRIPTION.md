## Student Details
- **Name:** Aditya Sharma
- **University Roll No:** 202501200400001

## Deployment Details
- **Cluster:** Minikube (or Kind) — Kubernetes
- **Namespace:** `food-ordering`
- **Backend image:** `docker.io/adityeah19/food-ordering-backend:1.0.0`
- **Frontend image:** `docker.io/adityeah19/food-ordering-frontend:1.0.0`
- **Backend image digest:** `sha256:3b92b833c62a37ab35da7d433e63d7d969edd54dab92e4efbed847f884f8a35b`
- **Frontend image digest:** `sha256:3e9d2edba356020a9d128fba14c8bf1f76f83fb35a424579911f58f4263c3c6e`
- **Docker Hub:** https://hub.docker.com/r/adityeah19/food-ordering-backend , https://hub.docker.com/r/adityeah19/food-ordering-frontend
- **Frontend Service:** NodePort (`80:30080`) + Ingress (`food-ordering.local`)
- **Backend Service:** ClusterIP (`8080`)
- **Database:** MySQL 8.0 (ClusterIP `3306`) with PVC `mysql-pvc` (1Gi)

## Application URL
- Port-forward: `kubectl port-forward -n food-ordering svc/frontend 8081:80` → `http://localhost:8081`
- NodePort (Minikube): `minikube service frontend -n food-ordering --url` (or `http://<NODE_IP>:30080`)
- Ingress (if enabled): `http://food-ordering.local`

## Summary of Completed Tasks

### Q1 — Containerization and Kubernetes Deployment
- Created multi-stage Dockerfiles for both services:
  - `backend/Dockerfile`: Maven build stage + Temurin 17 JRE runtime (non-root user).
  - `frontend/Dockerfile`: Node 20 build stage + Nginx Alpine runtime.
- Built/tagged/pushed images to Docker Hub (`adityeah19/food-ordering-*`).
- Created Kubernetes manifests in `k8s/`:
  - Namespace: `food-ordering`
  - Deployments: `frontend`, `backend`, `mysql`
  - Services: `backend` (ClusterIP), `mysql` (ClusterIP), `frontend` (NodePort)
  - ConfigMap: DB host/name/port, datasource URL (K8s DNS: `mysql.food-ordering.svc.cluster.local`), app port
  - Secret: MySQL credentials / datasource credentials
  - PVC: `mysql-pvc` for MySQL data persistence
  - Ingress: routes `/` to frontend and `/api`, `/actuator` to backend
- Configured resource requests/limits for frontend and backend.
- Configured liveness/readiness probes for backend using `/health`.
- Verified pods/services/PVC and tested menu retrieval + demo order submission.

### Q2 — Monitoring, Dashboarding and Alerting
- Verified Spring Boot Actuator + Micrometer Prometheus metrics at `/actuator/prometheus`.
- Added Prometheus scrape configuration (`prometheus/prometheus.yml`) and in-cluster Prometheus manifest (`k8s/monitoring/prometheus.yaml`) to scrape backend Service in `food-ordering` namespace; target verified `UP`.
- Executed/ documented PromQL queries:
  - Request rate: `sum(rate(http_server_requests_seconds_count[5m]))`
  - P95 latency: `histogram_quantile(0.95, sum by (le) (rate(http_server_requests_seconds_bucket[5m])))`
  - 5xx rate: `sum(rate(http_server_requests_seconds_count{status=~"5.."}[5m]))`
- Created Grafana datasource + deployment (`k8s/monitoring/grafana.yaml`) and dashboard export (`grafana/food-ordering-dashboard.json`) named **Food Ordering Application Performance** with required panels.
- Created Grafana alert rule (`grafana/latency-alert-rule.json`): **Food Ordering API p95 latency > 1s** for 2 minutes (1m evaluation interval) with minimum-traffic guard (`request rate > 0.01 req/s`) to avoid false alerts during no-traffic periods.

## Evidence (attach screenshots/output)
- [ ] `kubectl get pods,svc,pvc -n food-ordering`
- [ ] Docker images / Docker Hub links
- [ ] Frontend menu + demo order success
- [ ] Prometheus target UP
- [ ] 3 PromQL query outputs
- [ ] Grafana dashboard panels
- [ ] Alert rule configuration + state
