## Student Details
- **Name:** Aditya Sharma
- **University Roll No:** 202501200400001

## Deployment Details
- **Cluster:** Minikube
- **Namespace:** `food-ordering`
- **Backend image:** `docker.io/adityeah19/food-ordering-backend:1.0.0` — digest `sha256:15b740d91ad1b5ec47e528e4199bf57d67f814f3dcb2348434d33701ca4f3c03`
- **Frontend image:** `docker.io/adityeah19/food-ordering-frontend:1.0.0` — digest `sha256:596feb7afea09f4e184a29526993b0a2b66dc32df4071d5683f282f74ab7cc42`
- **Registry:** [Backend image](https://hub.docker.com/r/adityeah19/food-ordering-backend) · [Frontend image](https://hub.docker.com/r/adityeah19/food-ordering-frontend)
- **Application:** `kubectl port-forward -n food-ordering svc/frontend 8081:80` → http://localhost:8081

## Completed tasks
- Built and pushed multi-stage Angular and Spring Boot images.
- Deployed MySQL, backend, and frontend with Kubernetes Services, ConfigMap, Secret, PVC, probes, resource requests/limits, NodePort and optional Ingress.
- Verified menu retrieval and demo order submission; application and monitoring Pods are Running/Ready.
- Enabled Spring Boot Actuator/Micrometer histograms. Prometheus scrapes the backend Service; target is UP. Three PromQL queries return request rate, p95 latency, and 5xx rate.
- Deployed Grafana, imported **Food Ordering Application Performance** dashboard, and created the p95 latency alert (>1s for 2m; 1m interval; >0.01 req/s minimum traffic). Controlled test reached Firing; production threshold restored to 1s and rule returned to Normal.
- Command/API/query evidence: `evidence/verification.md`.

## Storage note
The MySQL PVC volume was provisioned, but `mysql-pvc` currently shows `Terminating` while the MySQL Pod still references it. It was left untouched to protect data. Resolve this pending deletion and capture final screenshots before Moodle submission.
