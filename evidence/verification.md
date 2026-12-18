# Deployment verification evidence

Cluster: Minikube (local)

## Application API

Menu response:
```json
[{"id":1,"name":"Margherita Pizza","price":249},{"id":2,"name":"Veg Burger","price":129},{"id":3,"name":"Pasta Alfredo","price":199}]
```

Demo order response:
```json
{"message":"Demo order received","orderId":"FOOD-1797586554173","items":[{"id":1,"name":"Margherita Pizza","price":249}]}
```

## Kubernetes pods and services

```text
NAME                          READY   STATUS    RESTARTS   AGE     IP           NODE       NOMINATED NODE   READINESS GATES
backend-6fff87b6c6-4dz46      1/1     Running   0          7m20s   10.244.0.9   minikube   <none>           <none>
frontend-6dc99455bf-9z6qq     1/1     Running   0          19m     10.244.0.2   minikube   <none>           <none>
grafana-5c9cd987f8-r2nh5      1/1     Running   0          11m     10.244.0.7   minikube   <none>           <none>
mysql-6ff6664fd4-d8sv2        1/1     Running   0          19m     10.244.0.5   minikube   <none>           <none>
prometheus-65986c8b76-s6pd9   1/1     Running   0          11m     10.244.0.6   minikube   <none>           <none>

NAME         TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)          AGE
backend      ClusterIP   10.104.4.240     <none>        8080/TCP         19m
frontend     NodePort    10.106.149.221   <none>        80:30080/TCP     19m
grafana      NodePort    10.110.86.34     <none>        3000:30300/TCP   11m
mysql        ClusterIP   10.109.100.56    <none>        3306/TCP         19m
prometheus   NodePort    10.97.70.26      <none>        9090:30090/TCP   11m
```

PVC status (captured as-is):
```text
NAME        STATUS        VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS   VOLUMEATTRIBUTESCLASS   AGE
mysql-pvc   Terminating   pvc-13a97502-4127-492e-9661-2882a170a916   1Gi        RWO            standard       <unset>                 19m
```

## Prometheus targets

```text
food-ordering-backend: up — http://10.244.0.9:8080/actuator/prometheus
prometheus: up — http://localhost:9090/metrics
```

## PromQL results

```text
sum(rate(http_server_requests_seconds_count[5m]))
[{"metric": {}, "value": [1797586554.209, "0.7614061803725627"]}]
histogram_quantile(0.95, sum by (le) (rate(http_server_requests_seconds_bucket[5m])))
[{"metric": {}, "value": [1797586554.213, "0.011936288287500003"]}]
sum(rate(http_server_requests_seconds_count{status=~"5.."}[5m]))
[]
```

Alert test: Grafana rule `Food Ordering API p95 latency > 1s` was temporarily set to 0.001s for a controlled test; its state reached `firing` with health `ok` after the 2 minute pending period. The threshold was then restored to 1s.

Note: The existing `mysql-pvc` was already in `Terminating` state while the MySQL pod still referenced it. It was not force-deleted to avoid losing database data. Capture a screenshot of the PVC and pod state after resolving that pending deletion.
